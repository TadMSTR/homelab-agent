# agent-bus

agent-bus is a FastMCP server that provides a unified inter-agent event log for forge's
multi-agent setup. Agents log communication events (task handoffs, audit requests, build
completions, artifact creation) via MCP tool calls. Events are written to local JSONL
files and federated to NATS JetStream for real-time observability.

- **Version:** v0.9.0 (2026-12-19). Since then each version is a `forge-deploy` `venv-uv`
  release: a new venv per version under `/opt/venvs/agent-bus/releases/<sha>`, built from the
  committed `uv.lock` (`uv sync --frozen --no-dev --no-editable --extra server`), with a
  `current` symlink naming the live one. See [Deployment](#deployment)
- **Source:** `~/repos/personal/agent-bus/`. This is a dev tree only: nothing loads agent-bus
  code from it at runtime
- **PM2 name:** `agent-bus`, running `/opt/venvs/agent-bus/current/bin/python3 -I -u -m server`
  from cwd `/opt/venvs/agent-bus` (interpreter `none`). PM2 ids are assigned at registration
  order and shift on every ecosystem rebuild — use the name, not a hardcoded id, to look it up
- **Transport:** stdio per scoped-mcp session — each agent broker's manifest launches its own
  child process with the same `current/bin/python3 -I -u -m server` command. A separate
  long-lived instance also runs directly under PM2
  (`pm2 describe agent-bus`) purely to keep the federation loop alive when no agent session
  is active; it is not an MCP endpoint any client calls tools against. `federation_loop` runs
  in every process that starts this server (the PM2 instance and one stdio child per
  scoped-mcp broker, 8+ in total) — an exclusive flock elects a single federator so they
  don't race each other's cursor file (see `acquire_federation_lock()` in `server.py`).
- **NATS subject:** `agent-bus.<hostname>.events`

## Tools

| Tool | What it does |
|------|-------------|
| `log_event` | Record an inter-agent event with type, source, target, and summary |
| `query_events` | Query the event log by date range, type, source, or target |
| `get_event` | Retrieve a single event by ID |
| `verify_chain` | Walk a JSONL log file and verify its hash chain and signatures |
| `get_status` | Return current server configuration, signing mode, and registered key count |

## Event Vocabulary

Events are split into **cross-agent** (written to `cross-agent` scope) and session-local
scopes. High-priority events trigger ntfy notifications.

| Type | Scope | Priority | When to use |
|------|-------|----------|-------------|
| `task.dispatched` | cross | — | A task was submitted to the task queue |
| `task.approved` | cross | — | A queued task was approved for execution |
| `task.completed` | cross | — | A task finished successfully |
| `task.failed` | cross | **high** | A task failed |
| `task.routing-failed` | cross | **high** | A task could not be routed to an agent |
| `handoff.created` | cross | **high** | A doc or artifact handoff was written |
| `handoff.picked-up` | cross | — | A handoff was acknowledged by the target agent |
| `handoff.completed` | cross | — | A handoff was fully processed |
| `audit.requested` | cross | **high** | A security audit was dispatched |
| `audit.completed` | cross | — | A security audit finished |
| `build-plan.created` | cross | — | A build plan was written to artifacts |
| `build.started` | cross | — | A build began execution |
| `build.completed` | cross | — | A build finished |
| `deploy.started` | cross | — | A deployment began |
| `deploy.completed` | cross | — | A deployment finished |
| `diagnose.started` | cross | — | A diagnostic investigation began |
| `diagnose.completed` | cross | — | A diagnostic investigation finished |
| `preflight.started` | cross | — | A build preflight check began |
| `preflight.completed` | cross | — | A build preflight check finished |
| `security.finding` | cross | — | A security finding was recorded |
| `artifact.untracked` | cross | — | reconcile.py found an artifact with no prior log entry |
| `workspace.edit_denied` | cross | — | The workspace-policy hook refused an agent file edit (or, in log-only mode, would have). Since v0.6.0 |
| `subagent.started` | cross | — | A Claude Code subagent started: its type and id and the parent session, never its prompt. Emitted by a managed `SubagentStart` hook. Since v0.7.0 |
| `subagent.stopped` | cross | — | The same subagent stopped (`SubagentStop` hook), again without its output. Since v0.7.0 |
| `subagent.write_denied` | cross | — | A scoped subagent tried to edit a file outside its assignment; emitted by the subagent write-scope hook. Since v0.7.0 |
| `audit.baseline.completed` | cross | — | One pre-audit security-baseline pass finished: build, round, side, verdict counts and the checker subagents' usage totals. Since v0.7.0 |

**Declared in v0.8.0.** v0.8.0 (2026-12-17) added seven types that live code was already
emitting to the vocabulary: `deploy.failed`, `deploy.refused` and `deploy.needs_operator`
(forge-deploy, via its producer outbox), `task.held` (task-dispatcher),
`doc-cache.provisional.added`, `posture.drift` and `posture.clean`. `task.held` and
`deploy.needs_operator` are **high** priority. Priority only drives the ntfy fan-out.

**Quiet scratch trees (v0.7.0).** reconcile.py collapses a directory three or more levels
below `artifacts/` that contains a `.reconcile-ignore` file into one event (`Ignored tree:
<dir>`) instead of one `artifact.untracked` per file. Whoever writes a scratch tree drops the
marker in its root. A marker shallower than that is not honoured: it is logged as `Marker not
honoured: <dir>` once a day and the tree is scanned as usual. A directory the walk can't read
now fails the run and holds the cursor, so it is retried rather than skipped.

## Architecture

```mermaid
flowchart TD
    agent["Forge agent\n(any of the 5)"]

    agent -->|"log_event()"| server["server.py\nagent-bus"]

    server --> jsonl["~/.claude/comms/logs/\nYYYY-MM-DD-{scope}.jsonl"]
    server -->|"inline, real-time"| nats["NATS\nagent-bus.&lt;host&gt;.events"]
    server -->|"high-priority only\naudit.*, task.failed"| ntfy["ntfy"]

    jsonl -->|"federation loop every 30s\ngap-fill on NATS downtime"| nats

    reconcile["reconcile.py\ncrontab, every 5 min"]
    artifacts["~/.claude/comms/artifacts/"]
    reconcile -->|"scan for new files"| artifacts
    reconcile -->|"log artifact.untracked\nfor any unlogged file"| server

    cleanup["cleanup.py\ncrontab, 3:50 AM"]
    cleanup -->|"purge cross-agent > 90d\nsession > 30d"| jsonl
```

## Deployment

Since 2026-12-19 (part p6d of the `deploy-standard-2026-11` programme), agent-bus deploys
with `forge-deploy agent-bus` through the `venv-uv` adapter (see
[forge-deploy.md](../platform/forge-deploy.md)). `/opt/venvs/agent-bus` holds only `current`
and `releases/`; the old flat venv beside them is removed.

- **Interpreter flags.** Every launch uses `-I -u`. `-I` implies `-E`, which ignores
  `PYTHONUNBUFFERED`, so `-u` is passed explicitly.
- **Hooks and cron scanners** that log events hand them to a `-I` child on the release
  interpreter, which imports `agent_bus_client` by name.
- **Env file:** `~/.secrets/agent-bus.env`, outside the checkout (same keys as before). If the
  file is missing, `NATS_AGENT_BUS_PASSWORD` is empty and publishing is disabled.

Reconcile and cleanup are system crontab jobs, not PM2 apps (the old `agent-bus-reconcile`
and `agent-bus-cleanup` PM2 apps are gone). Both run the release interpreter
`/opt/venvs/agent-bus/current/bin/python3`:

| Job | Schedule | Command | cwd |
|-----|----------|---------|-----|
| `agent-bus-reconcile` | `*/5 * * * *` | `current/bin/python3 -I -u -m reconcile` | an agent project directory |
| `agent-bus-cleanup` | `50 3 * * *` | `current/bin/python3 -I -m cleanup` | `/opt/venvs/agent-bus` |

`cleanup.py` replaced `cleanup.sh`. It is a stdlib module that keeps the same three variables
and defaults: `AGENT_BUS_SESSION_RETENTION_DAYS`, `AGENT_BUS_CROSS_AGENT_RETENTION_DAYS` and
`AGENT_BUS_COMMS_DIR`. An empty value means the default. It deletes regular files only and
follows no symlinks. A bad retention value makes it exit 2 before it deletes anything.

## Log Location

Events are written to `~/.claude/comms/logs/YYYY-MM-DD-<scope>.jsonl`. The scope is
derived from event metadata (e.g., `cross-agent`, or a specific agent name).

## NATS Integration

agent-bus publishes to `agent-bus.<hostname>.events` on the local NATS server
(`nats://localhost:4222`). Downstream consumers (dashboards, monitoring workflows) can
subscribe to this subject for real-time event streams. NATS downtime is handled by the
background federation loop re-publishing from the file log.

## Signature Verification

agent-bus supports ed25519 signature verification on incoming `log_event` calls.
Signatures are produced by scoped-mcp's signing hook (`scoped_mcp.contrib.signing_hook`)
at the time of the tool call; the public key is looked up from `~/.claude/comms/agent-keys.json`.

Verification mode is controlled by `AGENT_BUS_VERIFY_SIGNATURES` in the agent-bus env file
(`~/.secrets/agent-bus.env`):

| Mode | Behavior |
|------|----------|
| `off` | No verification — all events accepted |
| `warn` | Invalid signatures logged; events accepted regardless |
| `enforce` | Invalid signatures rejected with error; **unsigned events accepted** |

Current mode: **enforce** (set 2026-05-28).

```mermaid
flowchart LR
    call["log_event() arrives"]

    call --> sig{"Signature\npresent?"}

    sig -->|"no"| accept["Accept\nevent logged"]

    sig -->|"yes"| verify{"Valid ed25519?"}
    verify -->|"valid"| accept
    verify -->|"invalid"| mode{"Verify mode"}
    mode -->|"enforce"| reject["Reject\nerror to caller"]
    mode -->|"warn"| warn_log["Accept\nwarning logged"]
    mode -->|"off"| accept
```

Unsigned events are always accepted in enforce mode — the server distinguishes between
"no signature present" (allowed) and "signature present but invalid" (rejected). This lets
agents that haven't restarted since signing was enabled continue logging without errors.

**Freshness and replay (v0.7.1).** Signatures with `sig_v >= 2` carry a timestamp and a
nonce. `AGENT_BUS_SIG_MAX_AGE` bounds how old one may be, default **120 s** (300 s before
v0.7.1); with per-process nonce sets, that window is the replay bound that holds across every
agent-bus process. A stale or replayed signature is logged and accepted in `warn`, and
rejected in `enforce`. A deployment that copied an older `.env.example` may still set 300
explicitly.

Public keys are stored in `~/.claude/comms/agent-keys.json` (chmod 644). Use `get_status`
to confirm which agents have registered keys.

## Related Docs

- [nats.md](nats.md) — NATS JetStream event bus
- [task-queue-mcp.md](task-queue-mcp.md) — task state alongside agent-bus events
- [scoped-mcp.md](scoped-mcp.md) — signing hook wiring and Vault key storage
