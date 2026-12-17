# task-dispatcher

task-dispatcher is a Python package that processes the forge agent task queue every 2 minutes.
It routes tasks between agents, auto-approves low-risk submissions, launches headless agent
sessions, records every launch as a run record, caps concurrent sessions, sweeps tasks whose
session died, and archives completed work. It is the single path by which any agent starts.

- **Source:** TadMSTR/task-dispatcher
- **Version:** v1.8.0
- **Install:** pip venv at `/opt/venvs/task-dispatcher`, entry point
  `/opt/venvs/task-dispatcher/bin/task-dispatcher` (deployed with `forge-deploy task-dispatcher`,
  which stamps the deployed commit in `.forge-deploy.json`)
- **Schedule:** system crontab, every 2 minutes (`*/2 * * * *`), wrapped in a healthcheck
  ping script; not a PM2 process, so there is nothing to restart between ticks
- **Log:** `~/.pm2/logs/task-dispatcher-out.log` (stderr: `task-dispatcher-error.log`)
- **No listening port** — runs as a batch job, not a server

Because each tick runs the installed entry point afresh, a deploy needs no restart: the next
tick runs the new install.

## How It Works

Each run:

1. **Processes submitted tasks** — scans `~/.claude/task-queue/*.yml` for `status: submitted`,
   validating each against the queue vocabulary (statuses, task types, workflow modes) shared
   with task-queue-mcp. Applies the approval rules for the task's `workflow_mode` (`auto`,
   `semi-auto`, `manual-then-auto`) and risk level. Auto-approved tasks trigger a headless
   launch of the target agent; others are set to `pending-approval` and a Matrix notification
   is sent to Ted.
2. **Reaps the previous tick's launches** — a run whose process is gone is stamped ended in
   its [run record](#run-records). If its task is still `in-progress`, the task is swept to
   `failed` through task-queue-mcp's operator route (`POST /tasks/{id}/update` with
   `on_behalf_of`), never by writing the queue file directly.
3. **Retries** tasks whose routing failed, with backoff, and dead-letters them when retries
   run out.
4. **Archives expired tasks** — moves `completed` or `failed` tasks past their `ttl_days`
   into `~/.claude/task-queue/archive/`.

Three task types launch whatever their `workflow_mode`: an `audit` for the security agent, a
`pre_audit` fixer task (since v1.6.0), and a `fixcheck` task once its verdict reads READY
(since v1.7.0, see [Fixcheck Launches](#fixcheck-launches)).

Per-task stale-approval alerting (a Matrix notification to the `alerts` room for any task
`approved` >24h) was removed — it was a notification firehose. Status visibility for
non-terminal tasks then came from matrix-task-queue-bot's per-agent pinned board (see
[matrix-task-queue-bot.md](matrix-task-queue-bot.md)) instead of per-task dispatcher alerts.
That bot was retired 2026-10-29, and its boards no longer update.

## Headless Agent Launch

When a task is auto-approved, the dispatcher launches the target agent headlessly:

```bash
claude -p --dangerously-skip-permissions \
  "You have a pending task (id=<task_id>). Check your task queue and proceed."
```

Since v1.8.0 that command does not run directly: it runs as the child of the run wrapper
(see [Real exit codes](#real-exit-codes-the-run-wrapper-v180)).

The launch runs in the agent's project directory, taken from the agent roster
(`~/scripts/agent-launch.yml`, shared with the CloudCLI task-queue plugin). Typical entries:

| Agent | Project dir |
|-------|-------------|
| sysadmin | `~/.claude/projects/sysadmin` |
| developer | `~/.claude/projects/developer` |
| research | `~/.claude/projects/research` |
| writer | `~/.claude/projects/writer` |
| security | `~/.claude/projects/security` |

A missing or malformed roster is a hard error for the tick, never an empty mapping. An agent
with `run_as_user` set in the roster is launched only through its own `launcher` via `sudo`;
the dispatcher never reads that agent's environment file itself.

Launch logs go to `~/.claude/comms/artifacts/task-launches/<agent>-<task8>.log`, a location
shared with the CloudCLI task-queue plugin (they used to go to
`~/.pm2/logs/agent-launch-<agent>-<task8>.log`).

Headless launches authenticate from the target agent's environment, trying
`ANTHROPIC_API_KEY`, then `ANTHROPIC_AUTH_TOKEN`, then `CLAUDE_CODE_OAUTH_TOKEN`
(any one is sufficient), and falling back to `~/.claude/.credentials.json` as a last
resort. If none yields a usable credential, the dispatcher refuses the launch and routes
the task to failure rather than starting a session that would immediately error on an
expired or missing token.

### What a launched session's environment holds

A direct (non-run-as) launch — headless, security-audit, fixcheck or fixer — gets the
dispatcher's own environment with the agent's whole `.env` layered over it. Inherited
per-agent credentials (`SCOPED_MCP_BEARER_TOKEN`, `TASK_QUEUE_TOKEN`,
`GITHOST_MCP_AUTH_TOKEN`) are dropped before the agent's `.env` is applied (v1.6.1), so a
session gets its own agent's credentials or none.

Since v1.6.2 every key starting with `SCOPED_MCP_ALERT_` is also stripped, from both sources,
after the merge and before the bearer-token check. Every agent `.env` holds scoped-mcp's
ops-alert sink config, and a session never needs it; passed through, a test suite run inside a
session posted real ntfy/Matrix alerts. The match is by prefix, so a new alert-sink variable
is dropped without a code change. The CloudCLI task-queue plugin's Start applies the same
list. The run-as path is not covered by this scrub: that belongs in the run-as launcher.

The session also receives `FORGE_WORKFLOW_MODE`, `FORGE_RUN_ID` and `FORGE_TASK_ID` (the last
two join a Langfuse trace back to its task). For a run-as agent, whose environment `sudo`
resets, the ids travel as `--run-id`/`--task-id` flags instead, and only if the deployed
launcher accepts them.

## Run Records

Since v1.3.0 every launch writes a run record beside its log:
`~/.claude/comms/artifacts/task-launches/<agent>-<task8>.json`. It is a sibling of the log,
never a replacement — the `.log` name is parsed by the CloudCLI plugin and matched by the
launch-log retention job.

```json
{
  "run_id": "…", "task_id": "…", "agent": "developer",
  "launched_by": "dispatcher", "run_as_user": null, "launcher": null,
  "workflow_mode": "auto", "started": "…", "pid": 12345,
  "pid_start_ticks": 990312, "ended": "…", "exit_code": 0,
  "log_path": "…/developer-8fb669e5.log",
  "child_pid": 12350, "child_pid_start_ticks": 990313,
  "reaped": "exited", "run_ended_emitted": true
}
```

`launched_by` is `dispatcher` for a generic headless launch, `dispatcher-audit` for a
security audit, `dispatcher-fixer` for a fixer session and `dispatcher-fixcheck` for a
fixcheck. `pid_start_ticks` (field 22 of `/proc/<pid>/stat`) stops a recycled pid from
keeping a finished run counted as live.

Writing a record emits `run.started` to agent-bus; closing one emits `run.ended` once
(`run_ended_emitted` marks it), carrying `exit_code` when one was observed. Consumers that
want "live runs" should use those two events rather than reading the files.

### Real exit codes: the run wrapper (v1.8.0)

A cron tick spawns a session and exits, so nothing is left to wait on it. Before v1.8.0 every
dispatcher-launched record therefore ended with `exit_code: null` and `reaped: "pid-gone"`.

Since v1.8.0 every dispatcher-launched session — headless, fixcheck, audit and fixer — starts
under the run wrapper:

```
python -I -m task_dispatcher.run_wrap --record <record> --run-id <uuid> -- <session argv>
```

The wrapper is the record's `pid`. It starts the session as its child, passing the argv
through unchanged (no shell), adds `child_pid` and `child_pid_start_ticks` to the record,
waits, and writes the real outcome:

| `reaped` | `exit_code` | Meaning |
|---|---|---|
| `exited` | the session's code (int) | the session exited and the wrapper saw it |
| `signal:<NAME>` | null | a signal killed the session, e.g. `signal:SIGKILL` |
| `pid-gone` | null | the wrapper itself was killed, or the record predates v1.8.0 |
| `max-runtime` | null, then the code | the slot was released at `DISPATCHER_MAX_RUN_SECONDS`; when the session does end, the wrapper fills `exit_code` and adds `exited` and `outcome` |

A null code is never filled in with an invented zero.

**A run is live while either the wrapper or the session is alive.** If only the wrapper is
killed (SIGKILL, OOM), the session keeps working, still counts against the concurrency caps,
and its task is not swept. Once the session also dies, the reaper closes the record
`pid-gone`.

The wrapper exits with the session's code (128+N for a signal) and forwards SIGTERM, SIGINT
and SIGHUP to the session. For a run-as agent the whole `sudo` argv is wrapped, so the
recorded code is the launcher's.

When a run ends with its task still `in-progress`, the sweep note says what is known:
`exit N`, `exited 0 without closing its task`, `killed by SIGx`, or `exit code unknown (its
wrapper was killed, or the run predates task-dispatcher 1.8.0)`.

### Backpressure

| Variable | Default | Purpose |
|---|---|---|
| `DISPATCHER_MAX_CONCURRENT_RUNS` | `4` | Live sessions across all agents |
| `DISPATCHER_MAX_RUNS_PER_AGENT` | `1` | Live sessions for one agent |
| `DISPATCHER_MAX_RUN_SECONDS` | `21600` | After this, a live run's slot is released |

Non-positive means unlimited. A task that cannot get a slot stays `submitted` and is re-read
next tick; there is deliberately no "queued" status. `DISPATCHER_MAX_RUN_SECONDS` only frees
the slot — it does not end the session or touch the task.

## Fixcheck Launches

Since v1.7.0. The nightly code-review sweep keeps one `fixcheck` task per repo for the
developer agent, submitted by `code-review-sweep` with `dedupe_key` `fixcheck:<repo>`. Each
morning the sweep writes the repo's verdict file under
`~/.claude/comms/artifacts/code-review/fixcheck/results/`.

The dispatcher holds a fixcheck task in `submitted` until it reads READY, then approves it and
launches developer headlessly with the usual fixed prompt, whatever the task's
`workflow_mode` — a named exception to manual start, like security audits. READY requires
both:

- a `FIXCHECK-VERDICT 1 ready <ref> <digest>` line in the task's newest record from
  `code-review-sweep` (task-queue-mcp binds that actor to the caller's token, so an agent
  writing `~/.claude/comms` cannot forge it), and
- a result file that matches the task's wait file and reads `ready`: no gaps, no pending
  units, every fingerprint `absent`, every registered fingerprint present, evaluated after the
  newest registration.

The task is re-checked first (`code-review-sweep` to `developer`, low risk, no approval,
`workflow_mode` `semi-auto`); a task that fails goes to `routing-failed`. Anything short of
READY — no result yet, PENDING, PRESENT, GAP, an unreadable file — leaves the task
`submitted` and launches nothing. The last hold reason per task is kept in
`~/.claude/comms/artifacts/task-launches/fixcheck-holds/<task id>.txt`. A READY fixcheck still
waits for a concurrency slot and for usable credentials like any launch, and its run record
says `launched_by: dispatcher-fixcheck`. An operator can still start a held fixcheck by
approving it with `set_task_status`.

## Logging

Logs go to `~/.pm2/logs/task-dispatcher-out.log` (stderr to `task-dispatcher-error.log`) —
cron's own stdout/stderr redirect is the only sink. A prior duplicate `FileHandler` also
writing `~/.claude/task-queue/dispatcher.log` was removed in v1.1.0; that file is not
deleted automatically and stops growing once the change is deployed.

Each tick emits one INFO line, not three — the run-start banner and the manifest-load
detail dropped to DEBUG. `=== task-dispatcher run complete ===` stays at INFO with that
exact wording: a Loki `absent_over_time` cron-liveness alert may key on the string, so
treat it as a contract, not incidental log text.

Per-session output goes to the launch log next to each run record (see
[Run Records](#run-records)), not to the dispatcher log.

## Configuration

| Setting | Value |
|---------|-------|
| Task queue dir | `~/.claude/task-queue/` |
| Manifest dir | `~/.claude/manifests/` |
| Agent roster | `~/scripts/agent-launch.yml` (override: `AGENT_LAUNCH_POLICY`) |
| Run records and launch logs | `~/.claude/comms/artifacts/task-launches/` |
| Matrix MCP URL | `http://127.0.0.1:8487/mcp` |
| task-queue-mcp control API | `http://127.0.0.1:8485` (`TASK_QUEUE_API`) |
| Retry backoff | 3 retries: 5m, 10m, 20m |
| Dead letter dir | `~/.claude/task-queue/dead-letters/` |

Concurrency limits are set by the three variables under [Backpressure](#backpressure).
`SCOPED_MCP_BEARER_TOKEN` is resolved per agent at launch from that agent's `.env` and never
stored by the dispatcher.

## Dependencies

- **task-queue-mcp** (port 8485) — provides the task YAML files on disk and the operator
  control API the stuck-run sweep uses
- **matrix-mcp** (port 8487) — sends notifications to Matrix
- **agent-bus** — task and run events (`task.*`, `run.started`, `run.ended`) via
  `agent_bus_client`
- **Agent manifests** — `~/.claude/manifests/*.yaml` for routing validation
- **Agent roster** — `~/scripts/agent-launch.yml`, shared with the CloudCLI task-queue plugin

## Scoped-MCP Integration

task-dispatcher is not an MCP server and is not registered in any agent manifest. Its link to
scoped-mcp is at launch time: a direct launch requires the agent's `.env` to supply
`SCOPED_MCP_BEARER_TOKEN` (the session reaches its scoped-mcp servers over HTTP with it), and
strips `SCOPED_MCP_ALERT_*` from the session environment, since the scoped-mcp servers source
their own alert config (see
[What a launched session's environment holds](#what-a-launched-sessions-environment-holds)).

## Operations

```bash
# Check the schedule
crontab -l | grep task-dispatcher

# Installed version (works without a roster; use as a deploy drift check)
/opt/venvs/task-dispatcher/bin/task-dispatcher --version

# View recent logs
tail -50 ~/.pm2/logs/task-dispatcher-out.log

# Force a run (one tick, same environment as the cron line)
AGENT_LAUNCH_POLICY=~/scripts/agent-launch.yml /opt/venvs/task-dispatcher/bin/task-dispatcher

# Recent run records and their outcomes
ls -t ~/.claude/comms/artifacts/task-launches/*.json | head
jq '{agent, launched_by, pid, child_pid, exit_code, reaped}' \
  ~/.claude/comms/artifacts/task-launches/<agent>-<task8>.json

# Why a fixcheck task is held
cat ~/.claude/comms/artifacts/task-launches/fixcheck-holds/<task id>.txt

# Check for dead-lettered tasks
ls ~/.claude/task-queue/dead-letters/

# Check for stale approved tasks
grep -l "status: approved" ~/.claude/task-queue/*.yml
```

## Related Docs

- [task-queue-mcp.md](task-queue-mcp.md) — the MCP server that manages task state
- [agent-bus.md](agent-bus.md) — event bus for agent coordination
- [scoped-mcp.md](scoped-mcp.md) — per-agent MCP proxy whose bearer token each launch requires
- system-agents — agents dispatched by this service
- [task-dispatcher README](https://github.com/TadMSTR/task-dispatcher) — full detail on the
  fixer launcher, fixcheck checks, and test gates
