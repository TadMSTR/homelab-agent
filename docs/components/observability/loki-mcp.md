# loki-mcp

loki-mcp is a read-only FastMCP server that wraps Loki's LogQL HTTP API, giving the
security and sysadmin agents programmatic access to forge log data without exposing
Loki's ingest endpoints. It speaks Loki's tenant model: every request carries an
`X-Scope-OrgID` header, and agents can switch tenant per call within an allowlist.

- **Package:** `loki-mcp` v0.3.0 (TadMSTR/loki-mcp)
- **Repo:** `~/repos/personal/loki-mcp/`
- **Image:** `ghcr.io/tadmstr/loki-mcp:v0.3.0` (tag and digest pinned in compose)
- **Container:** `loki-mcp`, in the observability stack (`~/docker/observability/docker-compose.yml`)
- **Network:** `forge-monitoring`
- **Port:** `127.0.0.1:8511` → container port 8511 (localhost-only)
- **Transport:** streamable HTTP at `http://localhost:8511/mcp`, bearer token required
- **Loki URL:** `http://loki:3100` (Loki's container name on `forge-monitoring`)

Until v0.3.0 loki-mcp was a stdio child of the scoped-mcp brokers; see [History](#history).

## Deployment

loki-mcp is a service in the observability compose stack, next to Loki and grafana-mcp, and
deploys with the rest of that stack through [forge-deploy](../platform/forge-deploy.md):

```bash
forge-deploy stack-observability
```

It has no venv, no PM2 entry and no launcher script. A version bump is an image pin change
in the compose file (tag and digest), deployed the same way.

```yaml
loki-mcp:
  image: ghcr.io/tadmstr/loki-mcp:v0.3.0@sha256:<digest>
  user: "65534:65534"
  read_only: true
  mem_limit: 256m
  cpus: 0.5
  cap_drop:
    - ALL
  security_opt:
    - no-new-privileges:true
  ports:
    - "127.0.0.1:8511:8511"   # localhost-only; not on LAN
  networks:
    - forge-monitoring
  environment:
    - LOKI_URL=http://loki:3100
    - LOKI_ORG_ID=forge|fake
    - LOKI_TENANTS=forge|fake,argus
    - LOKI_MCP_API_TOKEN=${LOKI_MCP_TOKEN}
```

The image serves HTTP on 8511 as uid 65534, runs with a read-only root filesystem, and
carries its own `HEALTHCHECK` on `/health`. `LOKI_URL` must name Loki's container, not
`localhost`: inside the container `localhost` is the container itself, and the server would
still report healthy while every tool failed.

`get_patterns` needs Loki's pattern ingester. forge's Loki config sets
`pattern_ingester: enabled: true`; it is a bind-mounted file, so a change to it takes effect
only when Loki restarts. With the ingester off, `get_patterns` returns an error naming
`pattern_ingester.enabled`.

OpenTelemetry is off for loki-mcp on forge (`OTEL_EXPORTER_OTLP_ENDPOINT` unset): the trace
collector is not on `forge-monitoring`, and adding a wider network for traces alone would
leave the bearer as the only control between many more containers and the tool surface.

## Authentication

HTTP mode fails closed. The server will not start without `LOKI_MCP_API_TOKEN` (at least 16
characters), and every request to `/mcp` must carry `Authorization: Bearer <token>`, compared
in constant time. A request without it gets **401**. loki-mcp v0.3.0 accepts exactly one
token.

`/health` (exact path) is the only unauthenticated route. It returns `{"status":"ok"}`, never
calls Loki, and says nothing else. FastMCP's Host/Origin guard is also on: a foreign `Host` is
refused with 421 before the token is checked, a foreign `Origin` with 403. The guard is a
DNS-rebinding defence, not an access control; the token is the access control.

One token is shared by the container and both brokers:

- **Container:** `LOKI_MCP_API_TOKEN` is interpolated from `LOKI_MCP_TOKEN` in the stack's
  `.env` (`~/docker/observability/.env`), one variable at a time, as for grafana-mcp.
- **Brokers:** each of the security and sysadmin brokers resolves `LOKI_MCP_TOKEN` from its
  own agent `.env` file (`/opt/appdata/<agent>/.env`).
- **Master copy:** kept in the secrets store (OpenBao). All three `.env` copies must hold the
  same value; a rotation updates each of them.

Because there is one token, loki-mcp's logs cannot tell the two brokers apart. Per-broker
tokens wait on multi-token support in loki-mcp.

## Tenant Model

forge's Loki runs with `auth_enabled: true` and `multi_tenant_queries_enabled: true`.
Every request must carry `X-Scope-OrgID`; a client that sends no tenant header is
rejected with `401 no org id`. loki-mcp turns that 401 into an error naming
`LOKI_ORG_ID`.

| Tenant | Contents |
|--------|----------|
| `forge` | forge's own logs, written by forge's Alloy |
| `argus` | a second fleet host's logs; the ingest relay forces this tenant per entry, so the pushing client never chooses it |
| `fake` | everything written before multi-tenancy was switched on (Loki's default tenant when auth is off). Read-only bridge; drops out of the compose environment once it ages out of retention (around 2026-12-09) |

How loki-mcp uses this:

- **`LOKI_ORG_ID`** is the header sent on every call that does not pass `tenant`. It may
  name several tenants joined by `|`. forge sets `forge|fake`, so by default agents see
  forge's current logs and the pre-switch history in one query. Results that span
  tenants keep Loki's `__tenant_id__` label so the source tenant stays visible.
- **`LOKI_TENANTS`** is the allowlist for the per-call `tenant` argument:
  comma-separated, each entry one complete header value. With forge's
  `forge|fake,argus`, `tenant="argus"` and `tenant="forge|fake"` are accepted;
  `tenant="forge"` or `tenant="fake"` on their own are not, because the match is exact.
  A value not on the list is an error, never a pass-through. With `LOKI_TENANTS` unset,
  the `tenant` argument is refused entirely.
- **Tenant IDs are validated** against Loki's rules (1–150 characters from
  `0-9 A-Z a-z ! - _ . * ' ( )`). **A colon is rejected**: Loki stops reading the header
  at a colon, so `forge:x` would silently read tenant `forge`.
- **Endpoint coverage.** Every endpoint loki-mcp calls accepts a multi-tenant header
  (`/ready` and buildinfo ignore it). Loki's `tail` and `push` endpoints do not, and
  loki-mcp calls neither. `get_patterns` across several tenants returns their patterns
  merged, with no per-tenant marker.

The header is a routing key, not a credential. Isolation between tenants on the write
side rests on Loki's port being localhost-only, the ingest network, and the reverse
proxy clearing any client-supplied `X-Scope-OrgID`. On the read side, `LOKI_TENANTS`
bounds what an agent can ask for.

## Tools (15, all read-only)

Every tool carries the MCP `readOnlyHint` / `idempotentHint` annotations and takes an
optional `tenant` argument (see above). Time arguments accept a relative duration
(`-1h`, `-30m`, `-7d`), ISO 8601 (no offset means UTC), or `now`. `step` takes a
Prometheus duration (`30s`, `5m`, `1h30m`) or a number of seconds.

| Tool | Loki endpoint | Key parameters (defaults) | Returns |
|------|---------------|---------------------------|---------|
| `query_logs` | `query_range` | `logql`, `start`, `end="now"`, `limit=100`, `direction="backward"` | Log lines `{ts, line, labels}`, merged across streams in time order |
| `query_aggregate` | `query_range` | `logql`, `start`, `end="now"`, `step="5m"` | Metric series `{labels, values: [{ts, value}]}` |
| `query_instant` | `query` | `logql`, `at="now"` | Metric samples `{labels, ts, value}` at one point in time |
| `get_labels` | `labels` | `start="-24h"`, `end="now"` | Label names |
| `get_label_values` | `label/<name>/values` | `label`, `start="-24h"`, `end="now"` | Values of one label |
| `get_streams` | `series` | `selector="{}"`, `start="-1h"`, `end="now"` | Label sets of the matching streams |
| `get_volume` | `index/volume`, `index/volume_range` (when `step` is set) | `selector`, `start="-1h"`, `end="now"`, `limit=100`, `target_labels`, `aggregate_by="series"\|"labels"`, `step` | Bytes ingested per stream or label, largest first |
| `get_stats` | `index/stats` | `selector`, `start="-1h"`, `end="now"` | Streams, chunks, entries, bytes (index estimate) |
| `get_detected_fields` | `detected_fields` | `selector`, `start="-1h"`, `end="now"`, `line_limit=100` | Parsed fields and structured-metadata keys, with type and cardinality |
| `tail_recent` | `query_range` | `selector`, `n=50` | The newest N lines (24 h lookback; not a live tail) |
| `get_health` | `ready`, `status/buildinfo` | none | `ready`, `reason`, `version`, `revision`. Loki being down is `ready: false`, not an error |
| `get_detected_labels` | `detected_labels` | `selector='{job=~".+"}'`, `start="-1h"`, `end="now"` | Label names on matching streams, with cardinality |
| `get_patterns` | `patterns` | `selector`, `start="-1h"`, `end="now"`, `step`, `limit=50` | Detected line patterns `{pattern, level, total}`, most frequent first (needs the pattern ingester) |
| `count_matches` | `query` | `selector`, `line_filter=""`, `start="-24h"`, `end="now"`, `by=""` | Matching-line counts per group `{labels, count}`. **Never returns line text** |
| `compare_windows` | `query` (×2) | `selector`, `line_filter=""`, `window_a="-48h"`, `window_b="-24h"`, `by=""` | Per-group `{before, after, delta, ratio}` between `[window_a, window_b)` and `[window_b, now)`. Never returns line text |

**Output shape.** Every tool returns an object, not a bare list: the result under a named
key (`lines`, `series`, `samples`, `labels`, `values`, `streams`, `volumes`, `fields`,
`patterns`, `groups`) plus `count`, the `tenant` header that was sent, and `truncated`.
When a result is cut to fit the size budget, a `note` says how much was left out. Labels
are always nested under `labels`, never spread into the row, so a pushed label called
`line`, `ts` or `value` cannot overwrite the log line, timestamp or sample.

**Counting without copying.** `count_matches` and `compare_windows` answer "is it there,
and where" (a leaked secret, an error string) with numbers only. The tool builds the query
itself, `sum by (<by>) (count_over_time(<selector> <line_filter> [<range>]))`: `selector`
must be a bare stream selector, `line_filter` only `|=`, `!=`, `|~`, `!~` filters with
quoted strings, and `by` label names. Parser and formatting stages (`| json`, `| logfmt`,
`| regexp`, `| label_format`, ...) are refused, because they can copy line text into a
label that would come back in the result. Label values named in `by` do come back.

**Validation.** `limit`, `n` and `line_limit` must be 1–1000; `direction` must be
`backward` or `forward`; selectors must start with `{`; `start` must be before `end`.
Bad arguments are rejected before anything is sent to Loki. A metric expression sent to
`query_logs` (or a log query sent to `query_aggregate` / `query_instant`) returns an
error naming the right tool, and LogQL errors come back with Loki's own message.

No ingest, push, delete or admin endpoints are exposed. This is a read-only surface by
design.

## Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `LOKI_URL` | `http://localhost:3100` | Loki base URL. In the container it must name Loki's container (`http://loki:3100`) |
| `LOKI_ORG_ID` | unset (no header) | Default `X-Scope-OrgID`; `\|`-joined for several tenants. Unset only works against single-tenant Loki |
| `LOKI_TENANTS` | unset (`tenant` refused) | Comma-separated allowlist of exact values for the per-call `tenant` argument |
| `LOKI_TIMEOUT` | `30` | Seconds per Loki request (0–600) |
| `LOKI_MAX_BODY_BYTES` | `33554432` (32 MiB) | Largest Loki response read; a bigger one is refused before parsing |
| `LOKI_MAX_LINE_CHARS` | `2000` | Longer log lines (and pattern text) are cut and marked `line_truncated_chars` |
| `LOKI_MAX_RESPONSE_CHARS` | `100000` | Size budget for one tool result; beyond it items are dropped and `truncated` is set |
| `LOKI_MCP_PORT` | unset (stdio) | Set: serve streamable HTTP on `/mcp` at this port. The image serves on 8511 |
| `LOKI_MCP_HOST` | `127.0.0.1` | HTTP bind address. The image sets `0.0.0.0`; the published port is the exposure control |
| `LOKI_MCP_ALLOW_NONLOOPBACK` | unset | Required to bind a non-loopback address. The image sets it |
| `LOKI_MCP_API_TOKEN` | none | Bearer token. **Required in HTTP mode**, at least 16 characters |
| `LOKI_MCP_ALLOWED_HOSTS` | `localhost:8511,127.0.0.1:8511,[::1]:8511` | `Host` values the DNS-rebinding guard accepts. No wildcards |
| `LOG_LEVEL` | `INFO` | Server log level |
| `LOG_FILE` | `/opt/appdata/loki-mcp/logs/loki-mcp.log` | Rotating log file; empty for stderr only. The image sets it empty |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | unset | Enables one span per Loki request (needs the `otel` extra). Unset on forge |

An invalid value (a bad tenant ID, a short or missing token in HTTP mode, a non-numeric
or out-of-range `LOKI_TIMEOUT`) stops the server at startup with exit code 2 and the
variable named, rather than failing on an agent's first call.

## scoped-mcp Integration

loki-mcp is a module in the security and sysadmin agent manifests, reached over HTTP:

```yaml
loki-mcp:
  type: mcp_proxy
  config:
    url: http://localhost:8511/mcp
    headers:
      Authorization: "Bearer ${LOKI_MCP_TOKEN}"
    tool_allowlist:
      - query_logs
      - query_aggregate
      - query_instant
      - get_labels
      - get_label_values
      - get_streams
      - get_volume
      - get_stats
      - get_detected_fields
      - tail_recent
      - get_health
      - get_detected_labels
      - get_patterns
      - count_matches
      - compare_windows
```

The other agents (research, developer, writer) do not have access — log data is
security/ops-relevant only. To confirm the current set:

```bash
grep -l 'localhost:8511' /etc/forge/manifests/*.yml
```

**Why an allowlist when every tool is a read.** A later loki-mcp image is a compose pin
change, and Loki itself has push and delete APIs. With the 15 v0.3.0 tools named, a tool a
later image adds reaches no agent until someone has reviewed it and added it to both
manifests' `tool_allowlist`.

**Failure behaviour.**

- **Container down when a broker starts:** the loki-mcp module comes up `failed_init`, the
  broker serves its other modules, and scoped-mcp's self-healer retries loki-mcp with
  backoff. A stack deploy that replaces the container needs no broker restart.
- **`LOKI_MCP_TOKEN` unset in an agent's `.env`:** not contained to the module. scoped-mcp
  expands `${NAME}` references across the whole manifest text, comments included, before
  parsing, and an undefined name fails the entire broker at manifest load, taking every
  module down with it. Check the variable is present before restarting a broker, and never
  write a literal `${...}` in a manifest comment.

A `headers:` block makes `mcp_proxy` use streamable HTTP, hence the `/mcp` path. Calls are
recorded in each agent's scoped-mcp audit log.

## Operations

```bash
# Container state (the image's healthcheck shows as "healthy")
docker ps --filter name=loki-mcp

# Liveness: unauthenticated, never calls Loki
curl -s http://127.0.0.1:8511/health

# Caller auth check: no token → 401
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:8511/mcp

# Logs (stderr only; the image sets LOG_FILE empty)
docker logs --tail 50 loki-mcp

# Recreate after a .env or compose change
cd ~/docker/observability && docker compose up -d loki-mcp
```

`/health` only shows the server is up. Whether Loki answers is the `get_health` tool's job:
call it through a broker, which also proves the token and the module wiring.

A container restart or redeploy needs no broker restart (see failure behaviour above). A
change to the manifests, such as adding a tool to `tool_allowlist`, takes effect only when
the brokers reload their manifests at start, so install the manifests and then restart
`scoped-mcp-security` and `scoped-mcp-sysadmin`. The sysadmin broker is restarted by the
operator, not by the sysadmin agent (see [scoped-mcp.md](../agent/scoped-mcp.md)).

## Observability

Structured logging (structlog, JSON-L) is always on. In the container, logs go to stderr
only and are read with `docker logs`.

- One line per Loki request (`loki_request`): path, tenant, status, duration. The LogQL
  text is logged only at `DEBUG`.
- `httpx`, `httpcore` and the MCP SDK's request logger are held at `WARNING`.
- Tracing is opt-in via `OTEL_EXPORTER_OTLP_ENDPOINT` and is off on forge (see
  [Deployment](#deployment)).

## Security Notes

- Read-only: only `GET` requests to Loki's query endpoints; no ingest tools exposed
  (SC-07 confirmed in security audit 2026-05-26).
- Bearer token mandatory on `/mcp`; `/health` is the only open route and returns nothing
  but `{"status":"ok"}`.
- Published on `127.0.0.1:8511` only, on `forge-monitoring` only; no reverse proxy.
- Container runs as `65534:65534`, `read_only`, `cap_drop: ALL`, `no-new-privileges`,
  `mem_limit: 256m`.
- Tool access is an allowlist in both broker manifests; tenant access is an allowlist
  (`LOKI_TENANTS`).
- `count_matches` and `compare_windows` never return line text.
- Bounded reads: Loki's response is capped at `LOKI_MAX_BODY_BYTES` before parsing, and
  the result handed to the agent is cut to `LOKI_MAX_RESPONSE_CHARS`.
- Errors: a 4xx from Loki is returned with Loki's message (the agent needs it to fix the
  query); a 5xx is returned as a generic error with its body sent to the log.
  Credentials in `LOKI_URL` are never echoed.
- No outbound calls except Loki (and the OTLP endpoint, if set). FastMCP's startup
  banner, which checks PyPI for updates, is disabled.
- **Accepted risk:** while the container is stopped, another local process could bind
  `127.0.0.1:8511` and receive the next broker call's bearer. Accepted because Loki's own
  localhost port already serves every tenant to any local process with only an
  `X-Scope-OrgID` header, so the token guards nothing beyond loki-mcp's read-only tools.

## History

- **v0.2.0 (until 2026-12-01):** a stdio server installed in a venv
  (`/opt/venvs/loki-mcp`, deployed by [venv-deploy](../venv-deploy.md)) and launched by a
  wrapper script (`run-loki-mcp.sh`) as a child process of each scoped-mcp broker that
  declared it. It had no network binding and no token; restarting it meant restarting the
  brokers. v0.2.0 added tenant support and the output shape still in use.
- **v0.3.0 (vikunja#493):** HTTP transport with a mandatory bearer, the GHCR image and five
  new tools (`get_health`, `get_detected_labels`, `get_patterns`, `count_matches`,
  `compare_windows`). The same build moved the brokers to `url:` modules with a tool
  allowlist, enabled Loki's pattern ingester, started grafana-mcp with `--disable-loki`,
  and removed the venv, the wrapper script and loki-mcp's venv-deploy registration.

## Related Docs

- [scoped-mcp.md](../agent/scoped-mcp.md) — agent proxy that loads loki-mcp
- [grafana-alloy.md](grafana-alloy.md) — the Grafana + Loki + Alloy stack loki-mcp queries
- [grafana-mcp.md](grafana-mcp.md) — runs with `--disable-loki`; Loki reads go through loki-mcp
- [forge-deploy](../platform/forge-deploy.md) — deploys the observability stack
- [loki-mcp README](https://github.com/TadMSTR/loki-mcp) — upstream reference and CHANGELOG
