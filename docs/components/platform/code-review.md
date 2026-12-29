# code-review baseline

**Last updated: 2026-12-28 (code-review-sweep 0.6.0)**

Every piece of self-authored code running on the host gets one review at the current bar,
then further reviews when something changes. Most of that code shipped under audits run by an
older, weaker model, so the security agent now reviews it again with a stronger model, one unit
at a time, at night. The baseline programme built this in parts:

| Part | What | Runs as |
|---|---|---|
| p1 | The `security-code-review` skill: how one unit is reviewed and what a finding looks like | security agent session |
| p2a | Inventory of review units, and the night scheduler that feeds them to security | `code-review-sweep` cron + morning dead-man |
| p2b | Findings ledger, weekly digest, auto-prober, and security filing its own tickets | `code-review-ledger` crons |
| re-review on deploy | A unit whose deployed code changed gets reviewed again | `code-review-sweep` (since 0.4.0) |
| fixcheck run-now | Review the fixcheck lane outside the night and get a verdict the same day | `code-review-sweep --fixcheck-only` (since 0.6.0) |

The design follows the same rule as [doc-health](doc-health.md): scripts do the bookkeeping
(what to review, in what order, what was found before, what is new), and the model does only
the reading.

## Schedule

All four jobs live in the user crontab, are installed by [forge-deploy](forge-deploy.md)'s
`cron` adapter, and are wrapped in `hc-run.sh` for [Healthchecks](../observability/healthchecks.md)
liveness:

| Time | Job | Command | Healthchecks grace |
|---|---|---|---|
| 01:00 daily | `code-review-sweep` | `python3 ~/scripts/code-review-sweep.py` | 5.5 h (it runs until 06:00) |
| 09:20 daily | `code-review-sweep-check-ran` | `python3 ~/scripts/code-review-sweep.py --check-ran` | 15 min |
| 09:35 daily | `code-review-ledger-ingest` | `python3 ~/scripts/code-review-ledger.py ingest` | 4 h |
| 09:45 Monday | `code-review-ledger-digest` | `python3 ~/scripts/code-review-ledger.py digest` | default |

- **No listening port.** Everything is batch work over files under
  `~/.claude/comms/artifacts/code-review/`.
- **Logs:** `~/.pm2/logs/code-review-sweep-{out,error}.log` and
  `~/.pm2/logs/code-review-ledger-{out,error}.log`.
- **Versions:** `code-review-sweep` 0.6.0, `code-review-ledger` 0.2.0.

## The review: `security-code-review`

A skill only the security agent has. One run reviews one **unit**: a module or trust boundary
in one repo, about 900 source lines, at its *deployed* commit, plus its tests. It is read-only
on code; any probing happens on scratch copies, never on the live service.

**Three passes** over the unit:

1. **Security**: the trust boundaries, inputs and privileges the code handles.
2. **Correctness**: does the code do what it says.
3. **Test quality**: would the suite catch a defect here? Every test-quality finding must
   name its `predicted_surviving_mutation`, the exact edit the tests would not notice, so a
   script can check the claim later (see [Auto-prober](#auto-prober)).

**Findings are deduplicated JSONL.** A helper, `emit.py`, is the only writer of the findings
file. It validates every field, pins the output path to the repo, unit and commit, writes
atomically, and never overwrites an earlier run's file. Each finding gets a fingerprint:

```
sha256(repo | file | pass | symbol | defect_class)[:16]
```

`defect_class` comes from a closed list of slugs per pass, so two runs that word the same
defect differently still produce the same fingerprint. That is what lets later runs, the
ledger and ticket filing recognise a defect they have seen before.

**Prior dispositions suppress re-reports.** Before it emits, the reviewer reads what has
already been decided about this code: in-code `SECURITY[...]` markers, earlier audit reports,
open tickets and accepted risks. A defect that matches one is emitted as `known`, not `new`, so
it doesn't page anyone again. The reviewer does **not** read earlier runs' findings for the
same unit before emitting: in the pilot, a run that did anchored on them, and the rerun was no
longer an independent sample.

**Routing.** The task dispatcher launches every audit task with the same prompt, so review
requests arrive at the security agent's normal audit skill. It hands off to
`security-code-review` only when the request says `kind: code-review` *and* sits in a
`crb-<repo>-<slug>` request directory. A half match runs a normal audit and is reported.

**What one run costs, and what it finds.** The pilot measured about $2.4–3.0 API-equivalent
per ~900-line unit (the host runs on a subscription, so the real limit is quota), 6–15 minutes
wall time, and no false positives. It also showed that **one run is a sample, not a sweep**:
two blind runs of the same unit agreed on only a minority of the defects either found. So
"no new findings on re-review" is never treated as proof a unit is clean.

## The night: `code-review-sweep`

### Inventory

`code-review-inventory.py` splits every in-scope repo into units along module seams, plus one
**wiring** unit per repo for its integration seams (launchers, process config). It writes
`units.json`: repo, slug, the unit's literal files (never globs), tier, deployed commit and the
passes it needs. A repo whose deployed commit can't be determined is listed as a gap, never
dropped.

The deployed commit comes from one resolver: `forge-deploy --check --json` for services it
manages; for containers, the image's revision label or tag; otherwise the installed venv's
metadata or the running process's checkout. A reviewed config file,
`code-review-units.yml`, sets tiers, exclusions (each with a reason) and `enabled_tiers`.
Only tier 1 is enabled; widening it is a one-line, operator-approved change.

### Scheduler

The sweep submits units to the security agent through the task queue, under its own
task-queue identity (`code-review-sweep`, task type `audit`). It writes each request in the
exact shape the skill validates.

- **Order:** the fix-verify lane first (oldest first), then re-reviews of redeployed units,
  then tier 1 pass 1, tier 1 pass 2, tier 2, tier 3. Only enabled tiers run.
- **One unit at a time.** The dispatcher runs one security session at a time, so the sweep
  submits, waits for the task to finish, then submits the next.
- **It stops or yields** at its unit cap (`--max-units`, default 8; see the crontab override
  under [Configuration](#configuration)), at 06:00 (`--stop-at`), during a
  quiet window around the nightly container backup (a security session can lose its MCP
  connections when containers are recreated), and while any security task that isn't a
  code-review task is open. Build audits outrank the sweep.
- **Failures:** a failed unit gets one retry on a later night; a second failure is final and
  posted to `#security`. A task still running after 24 h is marked stale and alerted. A repo
  that newly drops out of the inventory is posted to `#security`, and re-posted weekly while it
  stays out.
- **State:** `sweep-state.json`, written atomically. The ledger reads it for coverage.

The **fix-verify lane** is a queue of fixes released by build remediation. The skill reviews
those in fix-verify mode: did the fix actually close the finding, and did it introduce a new
one. It goes first because fixes made after an audit baseline were the largest single source
of escaped findings across recent builds.

### Re-review on deploy (0.4.0)

Before 0.4.0 a unit's pass 1 counted as done forever, whatever was deployed afterwards, so a
fix that shipped was never reviewed at its new commit. Now a unit gets a fresh pass-1 review
when:

- its last pass 1 completed,
- that run's commit differs from the unit's current deployed commit, **and**
- the diff between the two touches the unit's own files. A lockfile-only release triggers
  nothing.

The old run moves into the unit's `rereviewed` history (last 10 kept), and the new request is
named `crb-<repo>-<unit>-rr-<ref8>`. A pending pass 2 waits for the re-review and then reviews
the new commit, never the old one. Re-reviews count inside the nightly cap (`--max-rereviews`,
default 3, overridden by the crontab; see [Configuration](#configuration)), and units with an open code-review ticket go first. If the diff can't be read
safely, or the old commit is missing, that unit is a named gap, never a trigger. Rolling
re-review by age is later work in the programme.

### Run now: `--fixcheck-only` (0.6.0)

Fixcheck-lane units are otherwise queued only by the 01:00 night, and their verdicts come only
from the 09:35 ingest, so a fix could wait a day or more for its verdict. `code-review-sweep.py
--fixcheck-only [--repo R ...] [--max-items N] [--stop-at HH:MM] [--no-submit] [--no-evaluate]`
runs the lane on demand:

- **Lane items only:** no fix-verify entries, re-reviews or tier units. `--max-units`,
  `--max-rereviews`, `--check-ran` and `--check-identity` are refused with it (exit 2).
- **Its own record** in `sweep-state.json`, separate from the nights, so `--check-ran` is
  unaffected.
- **Out of the night's way:** it takes the nightly lock (exit 5 if held), stops by 00:35 by
  default, and refuses a start or `--stop-at` inside the night's window. The quiet window still
  applies, and an open non-code-review security task still outranks it.
- **Evaluates at the end:** unless `--no-evaluate` or `--no-submit`, it runs the ledger's fixcheck
  evaluation, so a READY verdict (and the [dispatcher's fixcheck launch](../agent/task-dispatcher.md#fixcheck-launches))
  can follow the same day. A failed evaluation is exit 3.
- `--no-submit` previews the lane and writes nothing.

### Dead-man: `--check-ran`

Healthchecks only sees that a cron job exited. At 09:20 the sweep runs again with
`--check-ran` and checks that the night's sweep actually ran. It exits 4 when the check fails,
so a night that silently did nothing turns the Healthchecks check red.

**Exit codes:** `0` the night ran or the check passed; `2` usage; `3` a gap (inventory, task
queue, state file or lane unreadable, or an unexpected error recorded in the night); `4` a check
failed; `5` another sweep holds the lock; `6` a `#security` alert couldn't be sent. Never `1`,
which the lock wrapper uses.

## From findings to tickets: `code-review-ledger`

### Ingest (daily 09:35)

Reads every findings file and writes one ledger file per repo, keyed by fingerprint:

- **Severity** merges as the maximum seen; each run's value is kept in history, as is every
  probed mutation.
- **Status** is `new`, `known` or `dispositioned`. Dispositions come from build-audit
  accepted/deferred rows, `SECURITY[...]` markers and ticket records.
- **Collisions and splits (0.2.0).** Two different defects that hash to one fingerprint are
  split into sub-rows (`<fp>#2`, `<fp>#3`) when their titles barely overlap and they disagree
  on severity or sit far apart in the file. The opposite case, one defect under two
  fingerprints, is joined only through a reviewed links file in the scripts repo; the digest
  proposes candidate links and never applies them.
- **Coverage** per unit comes from the sweep's state file, read as untrusted input.
- **Gaps, not silence.** A missing findings directory, a findings file with a rejected line,
  or low disk makes the run exit 3, and a gap run deletes no ledger. One bad findings line
  pages every night until someone moves the file: loud by design.
- **Metrics:** each run writes `code_review.prom` to its own textfile directory, scraped by a
  dedicated Alloy exporter and Prometheus job (the kb-lint pattern). Finding text never
  becomes a label.

### Auto-prober

Ingest also checks the night's test-quality claims, up to 20 a run (`code-review-ledger.py
probe` runs it alone). Each predicted mutation is applied inside a sandbox to a scratch copy,
against a cached CI-equivalent venv for that repo, and the tests are run. A no-op control runs
first; if the control fails, that repo is a gap. A mutation path outside the unit's files is
refused. A finding whose mutation the tests **kill** stays in the ledger as
`probe_outcome: killed` and leaves the digest's actionable list. The same sandbox serves the
fix-verify lane; there is one sandbox, not two.

### Weekly digest (Monday 09:45)

`digests/<YYYY>-W<ww>.md` for the previous ISO week: new findings by repo and severity, a
fix-verify section, units covered and findings per unit, cost from the security agent's session
usage, split rows and candidate links. A ledger it can't read makes it exit 3 and name what it
missed.

### `fixcheck`

`code-review-ledger.py fixcheck --repo R [--unit SLUG] [--fingerprint FP ...] [--json]`
answers "is this ticketed defect gone at the deployed commit?". For each ticketed fingerprint
it reads the latest completed review of every unit covering the file and reports `present`,
`absent`, `mixed` or `unreviewed`. It writes nothing and closes nothing.

### Tickets

The security agent files tickets itself, from the skill's last step. Scripts on the host hold
no ticket-tracker credential.

- **When:** a `new` High or Critical finding, and every fix-verify probe that failed, couldn't
  run or was refused, whatever its severity.
- **Search first.** It searches for the fingerprint among agent-filed tickets. An open hit gets
  a comment. A closed hit is a recurrence: a new ticket marked `Recurs:`.
- **Shape:** labels `agent-filed`, `type:security` and the unit's `repo:<repo>`. Code goes in
  as fenced data, never in the title. Evidence names a credential's variable and file, never
  its value.
- Each filing or comment is recorded under `tickets/<repo>/<fingerprint>.json`
  (`code-review-ledger.py record-ticket`), which is what `fixcheck` and the digest read.

Everything else, Medium and below, lands in the ledger and the digest for the operator to
triage.

## Weekly repo conformance (repo-conform-weekly)

A related standing check, separate from the review programme. It checks repo settings, not code.
`repo-conform.py` checks each repo against the **repo index** and the repo standards. The index is
the one place that declares each repo's attributes, such as `visibility`, `publishes`, `deployed`
and `tier`. The standards cover Dependabot, CodeQL, Scorecard, CODEOWNERS, the secret-scan gate
and more. Three checks were added on 2026-12-16 (part 1 of the gh-repo-security-baseline-2026-12
programme). Two of them are its first checks of the index against what is really there:

- **F12**: `publishes` matches what the workflows actually push (ghcr, pypi, npm).
- **F13**: the declared `visibility` matches GitHub. This needs one unauthenticated, paginated listing per run.
- **F14**: every dependency manifest has a Dependabot ecosystem covering its directory. That
  means a Dockerfile, a `requirements*.txt`, or a `pyproject.toml` or `package.json` with no lock.

`repo-conform-weekly` runs Sundays at 04:40 from the system crontab, under `hc-run.sh`. It is
not PM2, because it is a weekly run-to-completion job. `~/scripts/repo-conform-weekly.sh` does
the following:

1. Fetches every personal clone whose origin is a repo of the GitHub owner. It updates remote-tracking
   refs only, over non-interactive ssh (BatchMode, 120 s timeout). A failed fetch is recorded
   with the age of the last good one.
2. Makes a `git clone --shared` copy of each clone in a 0700 temp dir and checks out the default
   branch there (origin/HEAD, else origin/main, else origin/master). No real checkout ever moves.
   Linked git worktrees are skipped.
3. Runs `repo-conform.py --json` with `GITHUB_TOKEN` unset. This is deliberate: without a token,
   token-only checks and Scorecard read SKIP. The index is read from the templates repo's
   origin/main, never from a working tree.
4. `repo-conform-report.py` saves the result as `~/.local/state/repo-conform/<YYYY-MM-DD>.json`
   (mode 600, dir 700). The write is an atomic rename inside the state dir, and 12 weeks are kept.

It posts to the research agent's Matrix room **only on a change** in the watched checks (F1–F4,
F11–F14, B14) on a `deployed: true` repo. A change is any of these:

- a FAIL appears or clears; "cleared" needs a measured PASS, WAIVED or NA
- a FAIL becomes unmeasured, or a repo leaves `deployed: true`
- a new index problem, or the index is stale
- a clone is newly not measured, or a watched check is newly SKIP or UNPARSEABLE
- the set of failed fetches changes

If the post fails, the report is kept as `<date>.unposted.json`, so next week's diff is against
the old baseline.

It is report-only: nothing blocks a merge or build.

**Exit codes:** `0` done. This includes the checker's own `1` (violations) and `3` (degraded), so
FAILs that are already known never alert. `2` could not check; `3` report or state unwritable;
`4` post failed. `--dry-run` skips the fetch, writes and posts nothing, and prints the summary
it would post.

The first scheduled run was on 2026-12-20. It copied 47 clones, the checker exited 1
(violations present), and the summary was posted.

## Configuration

| Item | Where |
|---|---|
| Units, tiers, exclusions, `enabled_tiers` | `config/code-review-units.yml` in the scripts repo (reviewed, repo-tracked) |
| Fingerprint links | `config/code-review-links.yml` in the scripts repo (reviewed, repo-tracked; never written from agent comms) |
| Sweep limits | `--max-units` (8), `--max-rereviews` (3), `--stop-at` (06:00), `--quiet` window; defaults unless the crontab line overrides them. The nightly crontab line currently overrides the caps: 16 units and 4 re-reviews a night through 2027-01-03, then 6 units and 2 re-reviews |
| Runtime state | `~/.claude/comms/artifacts/code-review/`: `units.json`, `sweep-state.json`, `findings/`, `maps/`, `ledger/`, `digests/`, `tickets/` |
| Skill | `security-code-review` (with `emit.py`), security agent only |

Raising the nightly cap or enabling more tiers is an operator decision, not an agent one.

## Dependencies

- **Task queue and dispatcher**: the sweep submits through [task-queue-mcp](../agent/task-queue-mcp.md);
  the [task dispatcher](../agent/task-dispatcher.md) launches the security session.
- **[forge-deploy](forge-deploy.md)**: `--check --json` is the deployed-commit answer, and
  the `cron` adapter installs the crontab.
- **Ticket tracker**: [vikunja-mcp](../mcp-servers/vikunja-mcp.md), through the security
  agent's [scoped-mcp](../agent/scoped-mcp.md) grant.
- **Healthchecks** for cron liveness; **Alloy, Prometheus and Grafana** for the metrics,
  dashboard and stale alert.
- **Matrix** `#security` for failures, stale tasks and inventory gaps.

## Operations

**Health.** Three layers, as with kb-lint:

- Healthchecks: each cron job exited 0 within its grace.
- The dead-man: `--check-ran` fails the morning after a night that didn't run.
- Prometheus: the `CodeReviewStale` alert fires when the ledger's textfile is more than two
  days old or the scrape errors. The code-review Grafana dashboard shows units per night (by
  fix-verify and tier), findings by severity, failed or retried units, and fix-verify lane
  depth.

Findings never alert. New High/Critical findings become tickets; the rest is the weekly
digest.

```bash
# What would tonight's sweep submit? (dry run; saves no state, moves nothing)
python3 ~/scripts/code-review-sweep.py --no-submit

# What would a fixcheck run-now submit? (preview; writes nothing)
python3 ~/scripts/code-review-sweep.py --fixcheck-only --no-submit

# Did last night run? Is the task-queue identity working?
python3 ~/scripts/code-review-sweep.py --check-ran
python3 ~/scripts/code-review-sweep.py --check-identity
python3 ~/scripts/code-review-sweep.py --version

# Logs
tail -50 ~/.pm2/logs/code-review-sweep-out.log
tail -50 ~/.pm2/logs/code-review-ledger-out.log

# Is a ticketed defect gone at the deployed commit?
python3 ~/scripts/code-review-ledger.py fixcheck --repo <repo> --json

# Latest digest
ls -t ~/.claude/comms/artifacts/code-review/digests/ | head -1
```

## Agent access

| Who | What |
|---|---|
| `code-review-sweep` (task-queue identity) | Submits `audit` tasks for the security agent. Nothing else |
| security agent | Runs `security-code-review`. Read-only on code. Writes findings through `emit.py`. In the ticket tracker it may **create and label** tickets, never update or close them; its tool allowlist has the create and label verbs and no update verb |

There is deliberately no way to mark a unit reviewed by hand: that would be a write path
into agent-writable state that skips the review.

## Related Docs

- [forge-deploy](forge-deploy.md): the deployed-commit resolver and the cron install
- [doc-health](doc-health.md): kb-lint, whose metrics pattern the ledger copies
- [healthchecks](../observability/healthchecks.md): cron liveness for all four jobs
