# scoped-mcp (forge)

scoped-mcp is a per-agent MCP tool proxy giving each forge agent an isolated,
manifest-controlled tool surface. Each agent session launches its own scoped-mcp process;
the proxy loads only the modules the agent is allowed to use and injects credentials so
agents never see token values directly.

The 5 interactive resident agents (sysadmin, research, developer, writer, security) are the
primary consumers, but non-interactive automation processes get their own scoped-mcp
instance too — the running set has grown beyond those 5 and will keep growing, so this doc
does not attempt to enumerate every instance name. PM2 instances follow the convention
`scoped-mcp-<agent>`; get the live list with:

```bash
pm2 list | grep scoped-mcp
```

- **Package:** `scoped-mcp` v1.29.0 (installed at `/opt/venvs/scoped-mcp/`)
- **Venv:** `/opt/venvs/scoped-mcp/` (root-owned; see [Installation](#installation))
- **Manifests:** `/etc/forge/manifests/<agent>-agent.yml` (root-owned, published from `origin/main` — see below)
- **Transport:** stdio (launched by Claude Code settings.json)

## Installation

Every broker runs from one shared venv at `/opt/venvs/scoped-mcp/`, owned by `root:root` so no
agent can write the code that enforces its own limits. Nothing installs into it with `pip` by
hand, and no agent installs it at all. A release goes through
[forge-deploy](../platform/forge-deploy.md)'s `root-venv` adapter:

1. A build's Deploy row runs `forge-deploy scoped-mcp`. After its checks pass it stops at exit 20
   and prints the `sudo` command for the operator.
2. The operator runs that root install script. It builds a fresh venv from the release commit's
   `uv.lock` (hash-pinned wheels only), keeps the venv it replaces as a timestamped
   `.prev-<UTC>` copy for rollback, and writes a `.forge-deploy.json` stamp into the new venv:
   `service`, `commit`, `version`, `deployed_at` and `deployed_by` (the install script).
3. The operator restarts the per-agent brokers, `scoped-mcp-sysadmin` last, since every agent's
   tool access, the deploying agent's included, goes through them.
4. `forge-deploy scoped-mcp --verify` checks the installed version and that each broker has
   restarted since the install.

To see what is running, read the stamp:

```bash
cat /opt/venvs/scoped-mcp/.forge-deploy.json
```

As of 2026-12-28 the live release is 1.29.0 (commit `a91a667`, tag v1.29.0), deployed
2026-12-28.

**Recent releases.** 1.23.0 (2026-12-13) hardened the `mcp_proxy` request path: an upstream
schema's remote `$ref` is never fetched, status and span text is screened for secrets, cancelled
calls are audited, and a new per-module `call_timeout` bounds each proxied call. 1.24.0
(2026-12-14) followed a code review of 1.23.0: log redaction is linear and catches camelCase and
header-style key names, a manifest that repeats a key is refused, a failed schema validation no
longer quotes the upstream schema to the agent, filter `decode` steps decode more and fail closed,
and `per_tool` rate limits use the most specific matching pattern rather than the first. 1.25.0
(2026-12-19) followed a code review of 1.24.0, with no new config keys or manifest change: response
blobs are scanned unless their type is known binary (image, audio, video, font, zip, pdf, gzip;
`application/octet-stream` is scanned), more credential key names are redacted (names ending
`Authorization` or `Cookie`, plus `auth`, `cookies`, `credential`, `credentials`), and
`scoped-mcp-approve` keeps every scalar under a secret-looking key hidden unless its own key is a
short, plain role/type/scheme/mode/username/user value. 1.26.0 to 1.28.0 (2026-12-25 and 26)
were the later parts of the same hardening programme: session attribution is bound to the task
dispatcher's launch record (its run id), startup and Vault token renewal were fixed, audit
redaction and `mcp_proxy` header validation were widened, and the built-in modules got bounds
and credential fixes. 1.29.0 (2026-12-28) closed what that series left open: the secrets file is
read with no YAML typing, so each value stays the text written; an empty or null value counts as
missing, and a YAML merge key (`<<`) is refused at startup. More glued secret names are redacted
(`authtoken`, `apitoken`, `clientsecret` and similar). The HITL approver now hides values only by
credential or key-material name, so the operator sees more of what they sign. A module whose
startup fails no longer keeps a live instance. See the project CHANGELOG for detail.

## Agent File Layout

Agent platform files are maintained in source repos and symlinked into place. Always edit
the source repo — never the symlink target.

| Symlink path | Source repo | Local clone |
|-------------|-------------|-------------|
| `~/.claude/projects/<agent>/CLAUDE.md` | `agent-platform-agents` | `~/repos/gitea/agent-platform-agents/<agent>/CLAUDE.md` |
| `~/.claude/skills/<skill>/SKILL.md` | `agent-platform-skills` | `~/repos/gitea/agent-platform-skills/<skill>/SKILL.md` |

All repos above commit directly to main. Run `qmd update && qmd embed` for the relevant
collection after changing CLAUDE.md or skill files (QMD indexes these for agent retrieval).

**Manifests are not symlinked.** They live in `host-forge-scripts` (`manifests/<type>-agent.yml`)
but scoped-mcp reads a root-owned copy at `/etc/forge/manifests/<agent>-agent.yml`, published by
`sudo /usr/local/sbin/forge/agent-manifests-deploy.sh`. A manifest edit only takes effect after
**both** merge to `origin/main` and a deploy run — merged-but-undeployed is a no-op. This replaced
the old model (`~/.claude/manifests/<type>-agent.yml` as a symlink straight into the working
tree, live on merge). The deploy set has grown past the original five interactive agents plus `jobsearch` — nine
manifests are live at `/etc/forge/manifests/` as of this writing (`doc-health`,
`memory-sync`, and `steward` were added since). Don't trust a specific count here; it will
drift again. Verify what a running process actually has loaded with:

```bash
tr '\0' '\n' < /proc/$(pm2 pid scoped-mcp-<agent>)/cmdline | grep -A1 manifest
```

## Session Wiring

scoped-mcp is launched differently for interactive vs headless sessions.

```mermaid
flowchart TD
    subgraph "Interactive - Claude Code desktop/terminal"
        settings["settings.json"]
        settings -->|"stdio command"| scoped_i["scoped-mcp"]
    end

    subgraph "Headless - claude -p"
        mcp_json[".mcp.json"]
        mcp_json -->|"stdio command"| wrapper["run-scoped-mcp.sh"]
        wrapper --> scoped_h["scoped-mcp"]
    end

    scoped_i --> manifest["agent manifest YAML\nmodules, denylists, rate limits,\nHITL, audit, filters"]
    scoped_h --> manifest

    manifest --> tools["Allowed MCP modules"]
    tools --> mcp1["searxng-mcp"]
    tools --> mcp2["githost-mcp"]
    tools --> mcp3["system-ops"]
    tools --> mcp4["dockhand-mcp, pm2-mcp,\nqmd, matrix, ..."]
```

### Interactive sessions (Claude Code desktop/terminal)

Each agent's `settings.json` at `~/.claude/projects/<agent>/.claude/settings.json` wires
scoped-mcp using the **full venv path**:

```json
{
  "mcpServers": {
    "scoped-mcp": {
      "type": "stdio",
      "command": "/opt/venvs/scoped-mcp/bin/scoped-mcp",
      "args": ["--manifest", "/etc/forge/manifests/<agent>-agent.yml"]
    }
  }
}
```

### Headless sessions (`claude -p`)

Headless mode reads `.mcp.json` from the project directory, **not** `settings.json`. Each
agent has `~/.claude/projects/<agent>/.mcp.json` using the `run-scoped-mcp.sh` wrapper:

```json
{
  "mcpServers": {
    "scoped-mcp": {
      "command": "~/scripts/run-scoped-mcp.sh",
      "args": [],
      "env": {
        "AGENT_ID": "<agent>-01",
        "AGENT_TYPE": "<agent>",
        "MATRIX_HOMESERVER": "https://matrix.example.com",
        "MATRIX_ACCESS_TOKEN": "<token>",
        "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4318",
        "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
        "OTEL_RESOURCE_ATTRIBUTES": "service.name=scoped-mcp-<agent>,agent.type=<agent>"
      }
    }
  }
}
```

`run-scoped-mcp.sh` sources `/opt/appdata/agents/<type>/.env` (Vault credentials,
Dragonfly URL) before invoking scoped-mcp. Both `AGENT_ID` and `AGENT_TYPE` are required.

## Agent Tool Surfaces

Each agent has a manifest published to `/etc/forge/manifests/<agent>-agent.yml` defining
which MCP modules it can access, with per-tool denylists enforcing least-privilege.

| Agent | Modules | Denylisted Tools |
|-------|---------|-----------------|
| sysadmin | system-ops, githost-mcp, dockhand-mcp, searxng-mcp, qmd, memory-metadata-mcp, task-queue-mcp, pm2-mcp, grafana-mcp, loki-mcp, signoz-mcp, claudebox-ops, matrix | `searxng-mcp: clear_cache` |
| research | searxng-mcp, qmd, memory-metadata-mcp, task-queue-mcp, langfuse-mcp, signoz-mcp, claudebox-ops, matrix | `searxng-mcp: clear_cache` |
| developer | system-ops, githost-mcp, searxng-mcp, qmd, memory-metadata-mcp, task-queue-mcp, langfuse-mcp, matrix | `searxng-mcp: clear_cache` |
| writer | system-ops, searxng-mcp, qmd, memory-metadata-mcp, task-queue-mcp, matrix | `system-ops: list_processes`, `searxng-mcp: clear_cache` |
| security | system-ops, searxng-mcp, memory-metadata-mcp, task-queue-mcp, loki-mcp, matrix | `system-ops: edit_file`, `searxng-mcp: clear_cache` |

This table covers manifests for the 5 interactive resident agents only. Automation-only
scoped-mcp instances (e.g. for jobsearch, doc-health, memory-sync workflows) have their own
manifests under `/etc/forge/manifests/` but are not tabulated here — see `pm2 list | grep
scoped-mcp` for the current live set.

The `memory-fulltext-mcp` module was removed from the research and writer manifests (and one
other) when that server was stopped 2026-10-26, pending retirement (vikunja#881) — see
[memory-services.md](../memory/memory-services.md#memory-fulltext-mcp-stopped).

### claudebox-ops

Cross-host access to claudebox via the homelab-ops-mcp instance running there at `:8282`.
Allows agents to inspect claudebox PM2 services, read configs, and run commands without SSH.

- **Endpoint:** `http://<server-ip>:8282/mcp`
- **Tools:** `run_command`, `read_file`, `read_directory`, `list_processes` (`write_file` + `edit_file` denylisted for research)
- **Rate limit:** 30/min (research), 60/min (sysadmin)

## Rate Limits

Each agent has a global rate limit and per-tool overrides for intensive operations:

| Agent | Global Limit | Per-Tool Overrides |
|-------|-------------|-------------------|
| research | 120/min | `searxng-mcp_search_and_summarize`: 10/min |
| developer | 120/min | `system-ops_run_command`: 60/min |
| sysadmin | 60/min | `dockhand-mcp_*`: 10/min, `pm2-mcp_*`: 20/min |
| writer | 60/min | `system-ops_run_command`: 20/min |
| security | 60/min | `system-ops_run_command`: 30/min |

## HITL Gates (sysadmin, developer, fleet)

Three manifests run `hitl.mode: enforce` and list tools in `hitl.approval_required`; a call to
any of them waits for a signed human approval before it executes. The other agents (research,
writer, security, doc-health, memory-sync, jobsearch) have no `hitl` block: their
manifests simply do not grant high-impact tools. Gated tools as of 2026-10-27, read from the
live manifests:

| Tool group | sysadmin | developer | fleet |
|---|---|---|---|
| `dockhand-mcp_container_action`, `dockhand-mcp_stack_action`, `dockhand-mcp_update_container` | yes | — | — |
| `pm2-mcp_stop_service`, `pm2-mcp_restart_service` | yes | — | — |
| `githost-mcp_gitea_pr_merge`, `githost-mcp_github_pr_merge`, `githost-mcp_gitlab_mr_merge` | yes | yes | — |
| `githost-mcp_woodpecker_pipeline_cancel` | yes | yes | — |
| `githost-mcp_git_branch_delete_remote`, `githost-mcp_git_push_force_with_lease` | yes | yes | — |
| `githost-mcp_release` | yes | yes | — |
| `githost-mcp_github_repo_create`, `githost-mcp_gitea_repo_create` | yes | yes | — |
| `librechat-mcp_delete_agent`, `librechat-mcp_set_role_permissions`, `librechat-mcp_revert_agent` | yes | — | — |
| `vikunja-mcp_project_user_update`, `vikunja-mcp_project_user_remove`, `vikunja-mcp_team_delete`, `vikunja-mcp_team_member_remove`, `vikunja-mcp_team_member_toggle_admin` | yes | — | — |
| `system-ops-<host>_run_command`, `system-ops-<host>_write_file`, `system-ops-<host>_edit_file` (per remote host) | — | — | yes |

The list drifts as tools are added. The manifest's `approval_required` list is the source of
truth; re-read it rather than trusting this table. sysadmin and developer post the approval
notice to their own Matrix room (`notify.type: matrix`); fleet logs it instead
(`notify.type: log`).

**Approval timeout:** 300 seconds

**Approval flow (as of `operator-panel-2026-09` p1, live under `enforce` 2026-09-27):**
`hitl.mode: enforce` + `hitl.signing.mode: enforce` retired every route an agent could use to
approve its own gated call. Matrix still carries the **notification** (`notify.type: matrix`,
posted to the requesting agent's own room), but the [matrix-hitl-bot](matrix-hitl-bot.md) that
used to receive the approval action is stopped and removed — its `POST /hitl/approve` caller no
longer exists, and that route is unregistered under `enforce` regardless. Approval is
**terminal-only**, run by Ted as the dedicated `forge-approver` system account, which alone
holds the Ed25519 private key:

```mermaid
sequenceDiagram
    participant Ted
    participant Agent as sysadmin agent
    participant SM as scoped-mcp
    participant Matrix

    Agent->>SM: tool call (e.g. dockhand-mcp_container_action)
    SM->>SM: gate: HITL required
    SM->>Matrix: notify agent's room (Ted reads it there)
    SM-->>Agent: pending — approval needed

    Ted->>SM: sudo -u forge-approver scoped-mcp-approve <id> (terminal, password-prompted)
    SM->>SM: verify Ed25519 signature, args_hash, expiry (<=120s), approval_id unconsumed
    SM->>SM: execute tool call
    SM-->>Agent: tool result
```

```bash
# Ted runs this at a terminal — not something an agent calls via system-ops
sudo -u forge-approver /opt/venvs/scoped-mcp/bin/scoped-mcp-approve <approval_id>
```

`scoped-mcp-approve` shows Ted the agent, tool and sanitised arguments and asks `y/N`;
`timestamp_timeout=0` means a cached sudo credential can't be reused by another process. No
agent instruction should ask an agent to run the HITL list/approve commands or the in-session
`scoped_mcp_hitl_confirm` tool via system-ops — both are gone under `enforce`
(`scoped-mcp hitl approve` refuses and names the new command; a manifest combining
`hitl.mode: interactive` with `signing.mode: enforce` fails startup validation). Full build
record: `host-forge-knowledge-base/phases/operator-panel-2026-09-p1-signed-approvals.md`.
`sysadmin` and `developer` both run `enforce`.

**State backend:** Dragonfly (Redis-compatible) stores pending HITL state:
```yaml
state_backend:
  type: dragonfly
  url: "${DRAGONFLY_URL}"   # expanded from /opt/appdata/agents/sysadmin/.env
```

## Argument & Response Filters

### Argument filters (all agents)

| Rule | Pattern | Action |
|------|---------|--------|
| `credential-leak` | password/secret/api_key/bearer token patterns | `warn` |
| `path-traversal` | `../` or `..\` in path fields | **`block`** |
| `shell-injection-warn` | `rm -rf /`, `/etc/shadow`, `/etc/passwd` in command fields | `warn` |

Only `path-traversal` is a hard block. The other two are `warn` — flagged in ops logs.

### Response filters (all agents)

| Rule | Pattern | Action |
|------|---------|--------|
| `response-credential-leak` | API keys, GitHub tokens, AWS access key IDs, OAuth bearer tokens | `redact` |
| `response-injection-attempt` | Prompt injection patterns | `warn` |

## Audit & Signed Events

All 5 agents emit tool call events to agent-bus:

```yaml
audit:
  agent_bus_emit: true
  agent_bus_comms_dir: "~/.claude/comms"
  log_args: true
```

### ed25519 signed audit trail

scoped-mcp signs agent-bus audit events using ed25519 keys stored in OpenBao (Vault-compatible API). Private keys
are fetched at session startup via per-agent AppRoles; public keys are registered in
`~/.claude/comms/agent-keys.json` (chmod 644). agent-bus runs in `enforce` mode — invalid
signatures are rejected.

```mermaid
sequenceDiagram
    participant SM as scoped-mcp startup
    participant Env as agent .env file
    participant Vault as OpenBao :8210
    participant Keys as agent-keys.json

    SM->>Env: read VAULT_ADDR, VAULT_ROLE_ID, VAULT_SECRET_ID
    SM->>Vault: AppRole login (role_id + secret_id)
    Vault-->>SM: client token
    SM->>Vault: KV read secret/data/agents/[type]
    Vault-->>SM: ed25519 private key
    SM->>SM: register signing_hook (pre-call)
    SM->>Keys: register public key
    Note over SM: All subsequent log_event() calls are signed
```

### AppRole mapping

One AppRole and one policy per agent; each policy grants `read` on that agent's path only
(no wildcard).

| Agent | AppRole | Policy | KV path |
|-------|---------|--------|---------|
| sysadmin | `sysadmin` | `agent-sysadmin` | `secret/data/agents/sysadmin` |
| research | `research` | `agent-research` | `secret/data/agents/research` |
| developer | `developer` | `agent-developer` | `secret/data/agents/developer` |
| writer | `writer` | `agent-writer` | `secret/data/agents/writer` |
| security | `security` | `agent-security` | `secret/data/agents/security` |

Credentials are in `/opt/appdata/agents/<type>/.env` (chmod 600, never committed to git).
OpenBao listens on loopback only, at `http://127.0.0.1:8210`. If it is sealed when a
broker starts, the broker exits and PM2 parks it as `errored`; restart it after unsealing
(see [vault.md](../foundation/vault.md)).

## Agent .env Files

Each agent has `/opt/appdata/agents/<type>/.env` (chmod 600):

```
VAULT_ADDR=http://127.0.0.1:8210
VAULT_ROLE_ID=<role-id>
VAULT_SECRET_ID=<secret-id>
DRAGONFLY_URL=redis://:<password>@127.0.0.1:6380   # sysadmin only
```

These are sourced by the agent's launch environment. The manifest loader expands
`${VAR_NAME}` placeholders from the process environment before parsing.

## Operations

### Adding a new MCP server

1. Deploy and start the new PM2 MCP service
2. Add an `mcp_proxy` entry to each manifest in `host-forge-scripts` (`manifests/<type>-agent.yml`)
3. Merge to `origin/main`, then run `sudo /usr/local/sbin/forge/agent-manifests-deploy.sh` to
   publish to `/etc/forge/manifests/` — merge alone does not take effect
4. Restart scoped-mcp (Claude Code picks up changes on next session start)

No venv rebuild needed — `mcp_proxy` entries are configuration only.

### Legacy cleanup

`/opt/agents/*/config/scoped-mcp.json.legacy` files are dead — superseded by the YAML
manifests at `/etc/forge/manifests/`. Safe to delete once confirmed no tooling references them.

## Related Docs

- [loki-mcp.md](../observability/loki-mcp.md) — read-only Loki query MCP (security + sysadmin agents)
- [patchmon-mcp.md](../mcp-servers/patchmon-mcp.md) — apt patch management MCP (retired 2026-10-26)
- [dockhand-mcp.md](../mcp-servers/dockhand-mcp.md) — Docker management MCP
- [langfuse-mcp.md](../observability/langfuse-mcp.md) — LLM observability MCP
- [vault.md](../foundation/vault.md) — OpenBao AppRole auth and KV setup
- [agent-bus.md](agent-bus.md) — Inter-agent event log and signature verification
- [dragonfly.md](dragonfly.md) — HITL state backend
- [postgres.md](postgres.md) — session registry + HITL approval audit (`AGENT_REGISTRY_DSN`)
- [matrix-hitl-bot.md](matrix-hitl-bot.md) — Matrix front end for the in-session
  `/hitl/approve`/`/hitl/deny` HTTP routes (SMCP-14 Phase C)
