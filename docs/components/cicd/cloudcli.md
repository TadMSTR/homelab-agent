# CloudCLI

CloudCLI is a web-based Claude Code interface for forge. It provides a browser UI for
running Claude Code sessions, exploring files, managing git repos, and accessing a shell
terminal — without needing an SSH connection to the forge host.

- **PM2 name:** `cloudcli` (id 16)
- **URL:** `cloudcli.example.com`
- **Port:** `3001` (SWAG-proxied)

## How It Runs

Launched via PM2 using `~/scripts/cloudcli.sh`, which execs the current release:

```bash
~/apps/cloudcli/current/dist-server/server/modules/cli/cli.js start --port 3001
```

CloudCLI is a forked build (version 1.37.9). Since part 6c of `deploy-standard-2026-11`
(2026-12-19) it runs from a [forge-deploy](../platform/forge-deploy.md) `node-release`:
`~/apps/cloudcli/current` points at `releases/<sha>`. Each release is built from a
deploy-only clone (`~/deploy/claudecodeui`, origin the fork, branch `forge-local`) that
nobody edits or runs npm in. The build runs `npm run build`, then `npm prune --omit=dev`
(the descriptor's `prune_dev`).

There is no fallback to a checkout and no global `npm link` (both removed in part 7,
2026-12-20). If there is no runnable `current`, the launcher logs one line and exits 1, so
PM2 shows the failure. The fix is `forge-deploy cloudcli --check` and a release, not a hand
install.

## Deploying a Change

1. Open a PR into `forge-local` on the fork. The fork carries a CI workflow
   (`forge-ci.yml`) on that branch, because forge-deploy treats a commit with no checks as
   pending and refuses it.
2. After the merge: `forge-deploy cloudcli --build <leaf> --sha merged`.
3. Restart `cloudcli`. This is an operator restart: it drops live sessions.

Never run `npm link` or `npm install -g @cloudcli-ai/cloudcli@latest`. Either puts the
unpatched registry build on `PATH`.

## Features

| Feature | Notes |
|---------|-------|
| Claude Code sessions | Launch and interact with `claude` in the browser |
| File explorer | Browse and edit files on the forge filesystem |
| Git integration | View diffs, stage, commit from the UI |
| Shell terminal | Full interactive terminal |
| MCP management | View registered MCP servers and their status |

## SWAG Routing

`cloudcli.subdomain.conf` proxies `cloudcli.example.com` to `localhost:3001`. CloudCLI
uses WebSockets for terminal and session streaming — the proxy conf enables WebSocket
upgrade headers.

## Access

CloudCLI is proxied through SWAG and accessible at `cloudcli.example.com`. Access
control is at the SWAG level.

## Related Docs

- [swag.md](../foundation/swag.md) — HTTPS reverse proxy
- [scoped-mcp.md](../agent/scoped-mcp.md) — per-agent MCP tool proxy used in Claude Code sessions
