# AGENTS.md — homelab-agent

Public reference repository documenting the homelab-agent platform — a multi-agent AI homelab built on Claude Code running on forge. Covers the full three-layer architecture: dedicated host, self-hosted Docker service stack, and a nine-agent Claude Code engine with scoped tool surfaces, persistent memory, and Matrix-based dispatch.

## Purpose

This repo has two audiences: humans learning to build a similar platform, and AI agents navigating the docs to assist with homelab tasks.

- **For humans:** Start with `README.md`, then `docs/phases/` for the build narrative. Stop at any layer — each is independently useful.
- **For AI agents:** Use `docs/components/` for per-service operational context. The `manifests/` directory has sanitized examples of agent configuration.

## Resident Agents

Nine agents run as scoped Claude Code projects on forge, each behind its own
`scoped-mcp-*` PM2 process. A former agent, `steward`, ran separately under systemd; it was
taken out of service in September 2026, decommissioned on 2026-11-13 and is now fully
removed. Its row is kept below for history only — see
[`docs/components/agent/steward.md`](docs/components/agent/steward.md). Config changes it
used to propose now ship as a reviewed PR followed by an operator-run deploy.

| Agent | Role | Matrix Room | Key Tools |
|-------|------|-------------|-----------|
| `sysadmin` | Infrastructure ops — Docker updates, apt patching, service diagnostics | its own room (`MATRIX_ROOM_SYSADMIN`) | system-ops, dockhand-mcp, pm2-mcp, githost-mcp |
| `research` | Research and build planning — upstream docs, architecture decisions, handoffs | `#research:` | searxng-mcp, qmd, githost-mcp, task-queue-mcp |
| `developer` | Code — MCP servers, scripts, config changes, PRs | `#developer:` | system-ops, githost-mcp, task-queue-mcp, signoz-mcp |
| `writer` | Documentation — READMEs, runbooks, component docs, public repo updates | `#writer:` | system-ops, githost-mcp, qmd, task-queue-mcp |
| `security` | Security audits, triage reports, remediation verification | `#security:` | system-ops, githost-mcp, searxng-mcp, signoz-mcp |
| `doc-health` | Weekly automated documentation staleness audit — report-first, only index fixes auto-committed | its own room | system-ops, matrix-mcp, task-queue-mcp |
| `jobsearch` | Personal job-search tooling — find/rank/assess/track openings. Not a build agent; no task-queue work, no commits | its own room | system-ops |
| `memory-sync` | Memory lifecycle — promote session notes to working tier, distill to permanent records, expire stale entries | its own room | system-ops, matrix-mcp |
| `fleet` | Operations on homelab hosts other than forge (argus first, then atlas and unraid) — compose stacks, DNS (Technitium), monitoring (Gatus), host health. Reaches hosts only through approval-gated `system-ops-<host>` modules; repo write limited to `host-<name>/stacks` on Gitea | `#agents:` (no dedicated room) | system-ops-\<host\>, dockhand-mcp, githost-mcp, task-queue-mcp, vikunja-mcp |
| `steward` (**retired**, removed) | Formerly the sole proposer of changes to forge's root-owned config surface (`/etc/forge/manifests/*.yml`, `workspace-policy.yml`) — proposed only, never applied | — (retired) | formerly githost-mcp-steward, forge-config-mcp (both gone) |

## scoped-mcp Architecture

Each agent's tool surface is controlled by a manifest file. [scoped-mcp](docs/components/agent/scoped-mcp.md) reads the manifest and proxies only the allowed tools — agents never hold credentials directly.

```
                                             agent session
                                                           ↓
                                          scoped-mcp reads manifest
                                                           ↓
                                     agent ↔ MCP proxy ↔ backend service
```

Matrix is notify-only. Until 2026-10-29, [matrix-dispatcher](docs/components/agent/matrix-dispatcher.md)
routed operator messages from Matrix rooms into agent project dirs; it was retired that day.

Sanitized manifest examples are in [`manifests/`](manifests/). The full manifest schema is documented in [`docs/components/agent/scoped-mcp.md`](docs/components/agent/scoped-mcp.md).

## Recent Agent Framework Changes

- **fleet agent added (2026-10-04):** a tenth resident agent, scoped to homelab hosts other
  than forge — argus first, with atlas and unraid planned. It is the first agent whose
  `system-ops-*` reach is per-host (`system-ops-<host>`) rather than a single forge-wide
  module, and the first whose repo write is scoped to a host's own `host-<name>/stacks`
  repo rather than a platform repo. Landed as programme `fleet-argus-2026-10` (parts 1-3,
  vikunja#1015).
- **HITL interactive-mode contract (2026-07-21):** scoped-mcp v1.11.0 added an
  `hitl.mode: interactive` option, currently enabled for the developer and sysadmin
  manifests. Under this contract the operator can verbally authorize a gated action in
  the same conversation, and the agent self-approves the HITL gate rather than requiring
  a separate out-of-band CLI approval step. See
  [`docs/components/agent/scoped-mcp.md`](docs/components/agent/scoped-mcp.md) for the
  gate mechanics.
- **githost-mcp per-agent launchers (v0.5.0):** each of the five agent manifests
  (developer, sysadmin, research, security, writer) launches its own
  githost-mcp process via a dedicated per-agent launcher script and env file, rather
  than sharing one process — giving each agent its own `ALLOWED_REPO_ROOTS` scope and
  clean per-agent attribution in the audit log. At v0.5.0 there were six: the sixth,
  steward's, was removed when steward was decommissioned. See
  [`docs/components/mcp-servers/githost-mcp.md`](docs/components/mcp-servers/githost-mcp.md).

## Key Docs

- `README.md` — Architecture overview, layer descriptions, component tables
- `docs/phases/` — Build history (read in order for the full build narrative)
- `docs/components/` — Per-component operational reference (76 docs)
- `docs/operations/` — Runbooks for common operational tasks
- `manifests/` — Sanitized agent manifest examples
- `claude-code/` — Claude Code project configs (CLAUDE.md examples per agent)
- `docker/` — Docker Compose stacks with `.env.example` templates
- `pm2/` — PM2 ecosystem config and process documentation

## Conventions

- **Sanitized for public use** — Internal IPs, credentials, and room IDs are replaced with placeholders. Component docs describe real architecture but use generic values.
- **Layer attribution** — Each component doc includes which layer it belongs to (Layer 1/2/3) and its dependencies.
- **One doc per component** — Cross-references via links, not duplication.
- **`.env.example` not `.env`** — All docker/ stacks ship with example env files only. No real values are committed.

## What Not to Change Without Discussion

- Sanitization policy — Public repo. No real IPs, tokens, room IDs, or personally identifying paths.
- Layer categorization — Misclassifying a component confuses the build narrative in docs/phases/.
