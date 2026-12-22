# system-ops

system-ops (internally `homelab-ops-mcp`) is a FastMCP Python server providing shell
command execution, file system read/write access, and process inspection on the forge
host. It gives agents direct local system access, scoped per agent via manifests.

- **Package:** `homelab-ops-mcp` v0.5.2 (TadMSTR/homelab-ops-mcp), with the `telemetry` extra
- **Repo:** `~/repos/personal/homelab-ops-mcp/` (dev tree only; nothing runs from it)
- **Install:** `/opt/venvs/system-ops/current` → `releases/<sha>`, a [forge-deploy](../platform/forge-deploy.md) `venv-uv` release
- **Transport:** streamable-http — `127.0.0.1:8282`
- **Runtime:** Python 3.10+

## Tools (6)

| Tool | Description |
|------|-------------|
| `run_command` | Execute shell commands via `bash -c`; returns stdout, stderr, exit_code |
| `read_file` | Read file contents with optional line range |
| `write_file` | Write/overwrite files; creates parent directories by default |
| `edit_file` | Find-and-replace editing (old_str must match exactly once) |
| `read_directory` | List directory contents, optionally recursive with max_depth |
| `list_processes` | List running processes sorted by CPU/memory/PID with optional name filter |

## Environment Variables

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `--host` | No | `127.0.0.1` | Bind address (CLI arg) |
| `--port` | No | `8282` | Listen port (CLI arg) |

No external env vars required. Host, port, and working directory are configurable via
CLI arguments. Default working directory is the operator's home directory (`~`).

## Dependencies

- Python 3.10+ with `fastmcp>=3.3.1` and `psutil>=7.2.2`

## Launch

PM2 process named `system-ops`, running the release's entry point directly (interpreter
`none`, cwd `/opt/venvs/system-ops`):

```bash
/opt/venvs/system-ops/current/bin/homelab-ops-mcp --host 127.0.0.1 --port 8282
```

The ecosystem file in the repo names these absolute release paths. There is no wrapper
script: the old `run-hardened.sh` (which ran `ulimit -c 0`) is gone, because since 0.5.2 the
server sets `RLIMIT_CORE` to `(0, 0)` itself in `main()`.

Logs to `~/logs/system-ops.log`.

## Deploy

system-ops has been a `venv-uv` release since part 7 of `deploy-standard-2026-11`
(2026-12-20). `current` points at `releases/<sha>`, built from the lockfile at a merged
commit:

```bash
forge-deploy system-ops
```

Restarting system-ops, and the sysadmin [scoped-mcp](../agent/scoped-mcp.md) proxy that
fronts it, is an operator restart.

## scoped-mcp Wiring

| Manifest | Access | Rate limit |
|----------|--------|------------|
| `sysadmin-agent.yml` | Full access | Unrestricted |
| `developer-agent.yml` | Full access | 60/min |
| `security-agent.yml` | All except `edit_file` | 30/min |
| `writer-agent.yml` | All except `list_processes` | 20/min |
| `research-agent.yml` | No access | — |

All manifests register it as `mcp_proxy` type pointing to `http://localhost:8282/mcp`.

## Security Notes

- Binds to localhost only — no external network exposure
- No authentication (local agent use only)
- Full shell access via `run_command` — security boundary enforced at scoped-mcp manifest level
- File write operations create parent directories automatically; agents must be trusted
- Security agent has `edit_file` denied to prevent modification of audited files

## Paths Must Be Absolute

`read_file`, `read_multiple_files`, `write_file`, `edit_file`, `read_directory` and
`run_command`'s `cwd` reject any path that isn't absolute, including a leading `~`, and the
error names the offending path. Before v0.3.0 a path like `~/notes/example.md` was resolved
against the server's own working directory and silently created a literal `~` directory
there. Always pass absolute paths (`/home/<user>/...`). `run_command` with no `cwd` runs in
the home directory, not in the server's PM2 cwd.
