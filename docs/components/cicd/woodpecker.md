# Woodpecker CI

Woodpecker is a lightweight CI/CD engine integrated with the forge Gitea instance. It runs pipelines defined in `.woodpecker.yml` files in Gitea repositories, triggered by webhooks on push, PR, and tag events.

- **Version:** 3.21.0
- **URL:** `https://ci.example.com`
- **Compose:** `~/docker/woodpecker/docker-compose.yml`
- **Appdata:** `/opt/appdata/woodpecker/`
- **Network:** `woodpecker-net` (internal) + `forge-net` (server only)
- **SWAG proxy:** `ci.example.com` → `woodpecker-server:8000`

## Stack

Four services: CI server, pipeline agent, a filtered Docker socket proxy, and (since
2026-12-24) the server's own Postgres database.

| Container | Image | Role |
|-----------|-------|------|
| `woodpecker-server` | `woodpeckerci/woodpecker-server:v3.21.0` (pinned by digest) | Web UI, API, webhook receiver — port 8000 (mapped to 127.0.0.1:8100) |
| `woodpecker-agent` | `woodpeckerci/woodpecker-agent:v3.21.0` (pinned by digest) | Pipeline runner — connects to server on gRPC port 9000 |
| `woodpecker-docker-proxy` | `tecnativa/docker-socket-proxy:v0.5.0` | Filtered Docker API access for the agent |
| `woodpecker-db` | `postgres:17-alpine` (pinned by digest) | Pipelines, steps, step logs, users and tokens; on its own internal network shared only with the server |

The agent reports `next-<commit>` as its version, so check the image digest rather than the
agent's self-reported version.

## Appdata Layout

```
/opt/appdata/woodpecker/
├── server/                   → /var/lib/woodpecker (woodpecker.db — SQLite rollback copy)
├── postgres/                 → woodpecker-db data
└── agent/                    → /etc/woodpecker
```

## Configuration

**Database:** Postgres in the `woodpecker-db` container since 2026-12-24. The driver is pinned
in compose, so a lost `.env` key fails loudly instead of falling back to SQLite. The old SQLite
file at `/var/lib/woodpecker/woodpecker.db` is kept, unwritten, as the rollback copy.

**Gitea integration:** Woodpecker authenticates to Gitea as an OAuth application. Repos with `.woodpecker.yml` are auto-discovered.

- `WOODPECKER_GITEA=true`
- `WOODPECKER_GITEA_URL` — Gitea instance URL
- `WOODPECKER_GITEA_CLIENT` / `WOODPECKER_GITEA_SECRET` — OAuth credentials

**Registration:** Closed (`WOODPECKER_OPEN=false`). Admin user set via `WOODPECKER_ADMIN`.

**Agent concurrency:** `WOODPECKER_MAX_WORKFLOWS=4` (4 parallel workflows; it was
`WOODPECKER_MAX_PROCS=2` until 2026-12-24).

**Step limits:** each step container gets 4 GiB of memory with no swap and 2 CPUs; a step over
4 GiB is OOM-killed. The agent's own memory and CPU limits cap only the agent process: step
containers are siblings it creates through the socket proxy, so those limits never reach them.

**Retention:** Woodpecker 3.x has no server-side retention, so a weekly script
(`woodpecker-retention.py`) deletes, per active repo, pipelines older than 60 days while always
keeping the newest 25. Pending, running and blocked pipelines are never deleted, and a
pipeline's logs go with it. The policy was 90 days / keep 50 until 2026-12-24.

**Secrets file:** `~/.secrets/woodpecker.env` (chmod 600) — contains OAuth credentials, agent secret, admin user, and PAT.

## Docker Socket Proxy

The agent does not mount the Docker socket directly. Instead, it connects through `woodpecker-docker-proxy` which filters Docker API calls:

**Allowed:** containers, images, volumes, networks, post, info, ping, events, version
**Blocked:** exec, build, swarm, secrets, services, nodes, plugins, commit, session, restarts, start, stop

This prevents pipeline steps from exec-ing into host containers or accessing Docker secrets.

The proxy's network isolation covers containers only. Since 2026-12-28 a host firewall rule
also denies host processes outbound connections to the proxy's API port on the Docker bridge
range, and a daily probe script (`bridge-reach-probe.py`) checks that every docker-socket-proxy
container is unreachable from the host. Its positive control (the proxy running, with a healthy
client on its network) keeps a dead proxy from passing as "blocked". The CI network's container
isolation is unchanged.

## Authentication

- **Web UI:** Authentik forward auth via SWAG
- **Webhook endpoint:** `/api/hook` (POST) is exempt from forward auth — Gitea needs direct access to deliver webhooks

## Security

- Both server and agent: `cap_drop: ALL`, `security_opt: no-new-privileges:true`
- Resource limits: server 512MB / 0.5 CPU, agent 2GB / 2.0 CPU
- Docker socket proxy limits API surface available to pipeline steps

## Dependencies

- **Gitea** — source of repos, webhooks, and OAuth authentication
- **SWAG** — reverse proxy and SSL termination
- **Authentik** — forward auth for web UI

## Operations

**Restart stack:**
```bash
docker compose -f ~/docker/woodpecker/docker-compose.yml down && docker compose -f ~/docker/woodpecker/docker-compose.yml up -d
```

**View logs:**
```bash
docker logs woodpecker-server --tail 50
docker logs woodpecker-agent --tail 50
```

**Health check:** `docker inspect woodpecker-server --format '{{.State.Health.Status}}'` — should return `healthy`.

**Leftover step containers:** a pipeline step container (`wp_*`) that never started is sometimes left behind in `created` state, with no compose label. stack-lint flagged one on 2026-10-25 (vikunja#1207).
