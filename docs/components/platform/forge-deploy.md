# forge-deploy

**Last updated: 2026-12-28 (forge-deploy 0.4.6)**

The one entry point for deploying anything on the host. Before it, each service type had its
own deploy habit: `venv-deploy.sh` for Python venvs, `git pull` plus a PM2 restart for script
trees, `docker compose up` for stacks, a hand-written root script per scoped-mcp release. None
of them asked whether the commit had been reviewed. `forge-deploy` puts one gate in front of
all of them. It refuses a commit that isn't merged, CI that isn't green, a build whose security
audit hasn't cleared and an invocation nobody approved. Only then does it run the service
type's adapter, with a rollback point, a health probe, an automatic rollback on failure and one
event on the agent bus.

It shipped in two parts of the `deploy-standard-2026-11` programme: the core and the first
adapters in 0.1.0 (2026-11-10), and an adapter plus a descriptor for every running service in
0.2.0 (2026-11-13). 0.2.1 is a fix release. 0.3.0 (2026-11-29) lets a uv-built service's first
deploy infer where its range starts, and reads merge commits against their first parent. 0.3.1 makes
the `observability` adapter re-run the health probe for up to 90 s after restarting a container,
since a container with no healthcheck (Grafana) was being probed before it was listening. 0.4.0 fixes compose rollback of digest-pinned images, waits out container
healthchecks, splits root `--verify` per broker and adds the optional `restart_paths` descriptor
field. 0.4.1 (2026-12-01) lets a `configs` service reload its server after the health probe
([below](#configs-reload-041)). 0.4.2 (2026-12-10) makes `venv-uv` find `uv` when it isn't on
`PATH` ([below](#finding-uv-042)). 0.4.3 (part 6b, 2026-12-19) gives `venv-uv` its own uv cache
([below](#uv-cache-043)) and adds a settle check after every restart ([below](#settle-check)).
0.4.4 (part 6c, 2026-12-19) adds the `node-release` options `legacy_tree` and `prune_dev`
([below](#node-release-044)). Part 7 (2026-12-20) made `--verify` run the settle check too; it
did not change the version (0.4.4). 0.4.5 (2026-12-24) makes `compose` read the stacks clone's
HEAD back after the fast-forward and after the docker steps, and stops a release prune when the
releases in use can't be determined ([below](#guards-045)). 0.4.6 (2026-12-28) tightens the CLI
and the root and Grafana targets ([below](#cli-guards-046)). Later parts of the programme
moved the script, skills and Docker stacks trees onto deploy-only clones and put every compose
project behind `forge-deploy` ([Deploy-only clones](#deploy-only-clones)). Part 6a (2026-12-10)
put the first uv-built Python services onto `venv-uv` releases; 6b moved backrest-mcp,
dockhand-mcp and pm2-mcp, 6c [CloudCLI](../cicd/cloudcli.md) (`node-release`), 6d
[agent-bus](../agent/agent-bus.md), and 7 [system-ops](../mcp-servers/system-ops.md). The
programme closed with part 7.

## Usage

```bash
forge-deploy <service> --build NAME --sha SHA|merged [--dry-run] [--json]
forge-deploy <service> --verify --build NAME --sha SHA   # after a needs-operator stop (exit 20)
forge-deploy <service> --no-build "<reason>" --sha SHA   # operator only, at a real terminal
forge-deploy --check [--json] [<service> ...]            # read-only drift report
```

- `--sha` is a full 40-hex commit, or `merged`: the commit that merged the build's PR, found
  from the build's audit-clearance record. A plan can name `merged` before the merge exists.
- `--dry-run` runs every check and prints what apply would do, writing nothing. Since 0.4.6
  `--verify --dry-run` is a usage error (2): a verify writes the deploy record, clears the
  pending operator step and prunes, so it has no harmless rehearsal.
- `--check` reports each service's deployed commit as its adapter sees it, against the remote
  default branch. Exit 0 in sync, 1 drift, 3 gap. Other tools (the code-review baseline) read
  its `--json` output as the shared "what is deployed" answer.
- Options can't be abbreviated: `--no x` is a usage error, not `--no-build`.

## Where it sits in a build

A build plan ends with a `## Deploy (after audit)` table, one `forge-deploy` command per row.
The build's agent does the work, the security agent audits it, and the finalize step records
the cleared PR head in a `cleared.json` before merging. Each Deploy row then runs as written.
A row that isn't in the build's approved list is refused (13); so is any commit in the deploy
range that no cleared build covers (12). An agent can't deploy unreviewed code by typing a
different SHA.

## Check order

The first check that fails decides the exit code.

1. **Descriptor.** `services/<service>.yaml` is read at the scripts repo's remote default tip
   (never the working tree) and validated against `services/schema.yaml`.
2. **SHA is on the remote default branch** (10).
3. **CI is green** at the SHA (11; 75 if still pending at the ceiling). GitHub repos are polled;
   for a self-hosted Gitea repo the green result recorded at finalize is used.
4. **Adapter pre-check** (3): a dirty checkout, the wrong branch, a venv built by the wrong tool.
5. **Position.** If the target is already *ahead* of `--sha`, something deployed outside
   forge-deploy. That is a gap, and the target is never reset.
6. **Audit cleared** over every commit the deploy adds (12). Since 0.3.0 a commit's paths are
   read against its first parent only. Before that, a merge's diff was read against every
   parent, so a PR branch's paths could refuse a merge that touched no deployed path.
7. **Approved row** (13).
8. **Rollback point** recorded before anything changes (3 if it can't be).
9. **Apply, restart, settle, health probe.** Since 0.4.3 the restarted processes must settle
   ([below](#settle-check)) before the probe counts. On failure: roll back, restart, probe again.
10. **One event**: `deploy.completed`, `deploy.needs_operator`, `deploy.failed` or
    `deploy.refused`.

After the rollback point, every failure goes through rollback, including unexpected
exceptions. The one exception is a target that someone else moved during the deploy: that is a
gap, and nothing is rolled back, because a rollback would undo commits that were already live.

<a id="settle-check"></a>**Settle check (0.4.3; `--verify` since part 7).** A process can pass
a health probe and then crash a few seconds later, and PM2 restarts it in a loop. After a
restart, every restarted process must still be online about 8 s later with a steady restart
count; otherwise the deploy fails and rolls back. One-shot cron apps and apps with autorestart
off are exempt and named in the output. Since part 7, `--verify` runs the same check over every
process the operator restarted, before the health probe: a crash-looping release is a gap (3)
and `pending.json` is kept, so the operator step stays open.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Deployed, health passed |
| 1 | Apply, settle or health failed; rolled back and healthy again |
| 2 | Usage error |
| 3 | Gap: invalid descriptor, unreadable record, no rollback point, target ahead of `--sha`, a restarted process not settled at `--verify`, since 0.4.5 a compose stacks clone that moved while docker ran |
| 4 | Deployed and healthy, but its record could not be written |
| 10 | Refused: SHA not on the remote default branch |
| 11 | Refused: CI failed |
| 12 | Refused: audit not cleared for every commit in the range |
| 13 | Refused: not an approved Deploy row |
| 20 | Needs operator: the exact command is printed; run it, then `--verify`. Since 0.4.0, `--json` says which kind: `needs: install` (run the printed root command) or `needs: restart` (only process restarts are missing) |
| 21 | Rollback failed; service state unknown |
| 75 | CI still pending at the ceiling. Re-run later; never treated as green |

Each state has its own code. A new state gets a new code, never a reused one.

### Waiting on CI and merges

An unattended agent session never polls CI or a PR by hand, and never writes its own probe that
reads a forge token. It uses the scripts repo's wait tools, which own the ceiling (at most
6600 s): `ci-wait.py` for GitHub CI, `gitea-ci-wait.py` for
Gitea and Woodpecker CI, and `forge-wait.py` around a probe for anything else. `gitea-ci-wait.py`
takes a repo and a commit SHA and reads Gitea's commit statuses, one per Woodpecker workflow,
so the caller handles no token and needs no Woodpecker credential. Green must hold for two reads.
A commit with no CI reported is pending, not green, and ends degraded after a timeout. Its attest
line (`woodpecker pipeline <n> (...): success`) is what a build's cleared record and
`--ci-attest` quote for a Gitea repo. `pr-state-probe.py` (`--host gitea|github`) is a
`forge-wait.py` probe for "has this PR merged?": it reads the forge's `merged` field, never
`state`, and prints the merge commit, so a session that has asked the operator for a gated
merge can wait for it and then hand the SHA to the CI waiter. As in `forge-deploy`, exit 75 means still
pending at the ceiling and is never treated as green. Exit 76, which `forge-deploy` doesn't use,
means superseded: with `--branch`, the branch has
moved past the SHA being waited on, so the wait stops at once.

## Adapters

The descriptor names the adapter. Each one implements check, plan, apply and rollback, and
refuses if its target moves mid-deploy. Rollback points are pruned to a retention count
(default 3).

| Adapter | Deploys | How |
|---|---|---|
| `repo-tree` | A script tree run in place (PM2 services, cron scripts) | Fast-forwards the checkout; compare-and-swap rollback |
| `venv-pip` | A pip-built service venv | Wraps [venv-deploy](../venv-deploy.md); any non-zero exit counts as changed and is rolled back |
| `venv-uv` | A uv-built service | `releases/<sha>` built from the lockfile, probed, then a `current` symlink switch. Since 0.4.3 every `uv sync` uses forge-deploy's own uv cache ([below](#uv-cache-043)) |
| `node-release` | A Node service | Same release-directory pattern as `venv-uv`. Since 0.4.4, optional `legacy_tree` and `prune_dev` ([below](#node-release-044)) |
| `compose` | One Docker Compose project | Fast-forwards a deploy-only stacks clone, then `pull`, `build`, `up -d --pull never`. Rollback re-tags each tag-only image onto its recorded id; a digest-pinned image (`name:tag@sha256:…`) can't be re-tagged, so since 0.4.0 it must already resolve locally to the recorded id, or the rollback fails (21) naming the service. A rollback never pulls. Since 0.4.5 HEAD is read back after the fast-forward and after the docker steps ([below](#guards-045)). After `up`, in apply and rollback, it waits up to about 90 s while any container's healthcheck is still `starting`, then the descriptor's probe decides. A failed docker call is reported by command and exit code only: compose's own error text, which can quote `.env` values, is never repeated |
| `cron` | The user crontab | Installs the tracked crontab file as the whole table; rollback is the saved table |
| `configs` | Config mirrors under the app-data root | File-level copy with a rollback snapshot. Since 0.4.1, an optional `reload` command runs after the health probe passes |
| `observability` | Monitoring configs (Prometheus, Alloy, Telegraf, Grafana) | Signals each changed container to reload and confirms it; Grafana, which has no provisioning reload, is restarted, and since 0.3.1 its probe is retried for up to 90 s after the restart. File-level rollback point: the TSDB is never copied |
| `root-scripts`, `root-manifests` | Root-owned scripts and agent manifests | Stops at 20 with the `sudo` command for the operator; `--verify` then checks the installed copies byte for byte against `--sha`. For manifests, each broker process must also have restarted since the files *it* reads changed (per process since 0.4.0); processes still waiting are listed as a restart, with no install command |
| `root-venv` | Root-owned venvs (the scoped-mcp brokers) | Stops at 20; a root installer builds a hash-pinned venv from the commit's `uv.lock` and keeps 3 previous venvs |

The release-directory adapters (`venv-uv`, `node-release`) never touch the running release
until the new one has passed its probe, so a failed build leaves `current` where it was.

**First deploy of a uv-built service (0.3.0).** The range check needs a deployed commit. A
`venv-uv` service with no `current` release, no deploy record and no install stamp used to have
none, so its first deploy was a gap, `--no-build` included. It now reads the running version (from
the installed venv, or from `pyproject.toml` at a checkout's HEAD) and walks the default branch for
the oldest first-parent commit carrying it. The base is then set before that arrival: for a merge,
the merged branch's fork point; for a squash, one version back. The source must predate every
process in the restart set, since a process runs what it loaded at start. An editable install, a
version on no commit, or a walk past 5000 commits is a gap, never a fall back to the tip. The
inference errs early: an earlier base only adds commits to the range check. A recorded release,
deploy record or stamp still wins.

<a id="finding-uv-042"></a>**Finding `uv` (0.4.2).** `uv` is installed in the deploying user's
`~/.local/bin`, which is on no deploying process's `PATH` (cron, the web terminal, an agent's
shell). Before 0.4.2 every `venv-uv` apply would have failed when it tried to run `uv`. The adapter
now uses `uv` from `PATH`, else `~/.local/bin/uv`, and stops with a gap (3) before building
anything if neither exists. There is no per-descriptor setting for it: one resolution rule for
every service.

<a id="uv-cache-043"></a>**uv cache (0.4.3).** uv hardlinks files from its cache into the
venv. With the shared user cache, wheels an agent had unpacked under its `077` umask came through
unreadable, and the release failed the world-readable mode gate. `venv-uv` now runs every
`uv sync` with `UV_CACHE_DIR` set to a cache under forge-deploy's own state directory
(`~/.local/state/forge-deploy/uv-cache`), created `0755` at umask 022. If that directory is
owned by another user or is group- or world-writable, the deploy stops with a gap (3).

<a id="node-release-044"></a>**`node-release` options (0.4.4).** Two optional `adapter` fields:

- `legacy_tree`: for a service's first deploy, the path of the old in-place tree. The base
  commit is read from that tree's ref files, without running git there, and accepted only as a
  40-hex commit that exists in the deploy clone and is an ancestor of the remote default tip.
  With no `current` release, `--check` then reports drift rather than a gap. It only matters
  for a first deploy; part 7 removed it from the CloudCLI descriptor (and the matching
  `legacy_repo_tree` from agent-bus's).
- `prune_dev`: run `npm prune --omit=dev --no-audit --no-fund` after the build, before the
  mode gate and the probe, so dev dependencies don't ship in the release.

<a id="guards-045"></a>**Compose read-back and prune guard (0.4.5).** Several compose projects
share one stacks clone, and a fast-forward to an ancestor exits 0, so a clone that another deploy
or a hand pull had already moved past `--sha` could go `up` with content no range check covered.
`compose` now reads HEAD back after the fast-forward, before any docker step: HEAD past `--sha`
is a gap (3) and is not rolled back, since that would undo commits live for other projects; any
other unexpected HEAD or a dirty tree is an apply failure and is rolled back. HEAD is read again
after `pull`, `build` and `up`; if it moved, the run is a gap with no deploy record, and the health
probe's result is reported for the operator to decide. This detects the window, it doesn't
prevent it. Separately, the release prune (`venv-uv`, `node-release`) treats an unknown answer to
"which releases are live processes running from?" as unknown, not as "none": it removes nothing
and says so. Before 0.4.5 that case pruned by retention alone.

<a id="cli-guards-046"></a>**CLI, root and Grafana guards (0.4.6).** From a batch of code-review
findings:

- `--verify --dry-run` is refused as a usage error (see [Usage](#usage)).
- The `root-manifests` and `root-scripts` position check now also compares the generated
  managed-settings files and their inputs, so a change to managed settings alone reads as
  *behind* and stops at 20 with the `sudo` line. Before, it read as a gap that blamed a deploy
  outside forge-deploy.
- The Grafana target syncs and checks exactly the repo's tracked provisioning tree: a file
  deleted in the repo is removed live, an ignored file never rides along, and `--check` reports an
  untracked or deleted-in-repo file under `provisioning/` as drift. A `provisioning/` directory
  that is a symlink or owned by someone else is refused, or reported as a gap.
- Rollback restores files relative to directory handles opened one component at a time with
  `O_DIRECTORY|O_NOFOLLOW`, so a parent directory swapped for a link mid-restore can't redirect a
  delete or a write.

<a id="configs-reload-041"></a>**`configs` reload (0.4.1).** A config tree's server may read its
files only when signalled. Before 0.4.1 the reverse proxy's config deployed and passed its probe
(`nginx -t` reads the new files), while nginx went on serving the old ones. A `configs` descriptor
can now set `adapter.reload`, an argv list. Apply runs the descriptor's health probe after the
copy, then the reload only if the probe passed; a failed probe or a failed reload is an apply
failure, so the files are rolled back. If a reload had started, the rollback restores the files,
then probes and reloads again, and a failure there is 21. The reverse-proxy descriptor sets it to
reload nginx in its container. `--dry-run` names the probe and the reload. Exit codes are
unchanged. The same build added a check to the root agent-manifest installer, not to
`forge-deploy`: it refuses a manifest whose `${NAME}` placeholder has no key in that agent's
`.env`, since scoped-mcp won't start on an undefined name.

**Permissions.** `forge-deploy` sets `umask 022` before any adapter runs, so builds and installs
are world-readable whatever the caller's shell umask; a deploy from a restrictive-umask shell once
left a service unable to read its own package. Mode gates check the result and never chmod: the
`venv-pip` installer checks the service's package and dist-info after install and refuses before
any restart, and the release-directory adapters check the whole new release before the probe,
removing it if anything isn't world-readable.

## Service descriptors

Every running service has a descriptor: 62 of them in the scripts repo's `services/`, covering
every compose project, PM2 service, venv, cron table and config mirror. Each records the
adapter, the source repo and checkout, the restart set, the health probe and the docs the
service owns.

`restart_paths` (0.4.0, optional) maps a restart-set process to globs relative to the checkout.
That process restarts, or is asked of the operator, only when the deploy range changes a matching
file; a process without an entry restarts on any change. A restart an earlier deploy asked for and
nobody verified stays asked for. It applies to `repo-tree`, `configs`, `compose`, `cron` and
`observability` only. A script-tree deploy that doesn't touch a long-running service's launcher no
longer asks the operator to restart it.

`service-descriptor.py --coverage` checks the other direction: every PM2 process, crontab line,
system cron file and running compose project must have a descriptor. It runs daily as a cron job.
An uncovered crontab line is reported by hash, never by its text.

## Deploy-only clones

The script tree, the skills tree and the Docker stacks tree used to run straight from the clones
agents branch and commit in. A checked-out branch, an in-place commit or a hand `git pull` changed
production without passing the gate. Parts 4 and 5 of the programme (2026-11-28 and 29) split
each into two clones:

- a **deploy-only clone** that the services run from and only `forge-deploy` should move;
- a **working clone** where agents edit, branch and open PRs. Nothing runs from it.

The script and skills deploy clones moved to a separate deploy directory, and a cutover tool
repointed their consumers (symlinks, PM2 processes, cron lines). For the stacks the deployed tree
kept its path, because every running container's compose labels name it, and a new working clone
was added instead. Every compose project, the reverse proxy, SSO and secrets-store stacks
included, now deploys through `forge-deploy`; no hand path is left for any stack. The container
manager UI's bind of the stacks tree became read-only, so it can't save a compose file there.

A pull in a working clone now deploys nothing: a change goes live through a build's Deploy row,
or the operator's `--no-build`. The workspace policy's edit hook refuses edits in the deploy
clones, and plan-lint flags a Deploy row that pulls one. Shell commands are not gated, so this
closes the accidental path, not a same-user write.

## `--no-build`: the operator's escape hatch

For a deploy with no build behind it (an urgent fix, a revert), the operator can pass
`--no-build "<reason>"`. It skips the audit and approval checks only; SHA, CI, rollback, health
and the event still apply. It requires a real terminal and a typed confirmation, and it refuses
in an agent session. That refusal is mistake-proofing, not a security boundary: an agent that
blanked its environment variables and wrapped the command in a pty could get past it. The
control is the rule that an agent never passes `--no-build`.

## State and events

- Per-service state (rollback point, last deploy, pending operator step) lives under a state
  directory in the deploying user's home (`~/.local/state/forge-deploy/<service>/`).
- Each run writes one agent-bus event file to the comms outbox, so deploys show up in the same
  audit stream as everything else agents do.

## Related docs

- [venv-deploy](../venv-deploy.md): the Python venv installer the `venv-pip` adapter wraps
- [doc-health](doc-health.md): kb-lint, which uses the same 0 / 1 / 3 exit convention as `--check`
