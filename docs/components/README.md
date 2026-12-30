# docs/components

Per-service operational reference for the homelab-agent platform. 112 docs covering every service, MCP server, and background job running on forge, organized into 9 categories plus 6 uncategorised top-level docs.

Each doc covers: what the service is, where it runs, configuration, dependencies, how to restart/check health/view logs, and scoped-mcp integration where applicable.

---

## [`foundation/`](foundation/) — Host, Networking & Auth (11)

| Doc | Service |
|-----|---------|
| [`forge-configs.md`](foundation/forge-configs.md) | Host configuration management (version-controlled configs + OpenBao secrets merge) |
| [`backrest.md`](foundation/backrest.md) | Backup scheduler (restic, NFS target) |
| [`btrbk-daily.md`](foundation/btrbk-daily.md) | Btrfs snapshot scheduler |
| [`btrfs-scrub-monthly.md`](foundation/btrfs-scrub-monthly.md) | Btrfs filesystem maintenance |
| [`docker-stack-backup.md`](foundation/docker-stack-backup.md) | Nightly compose-stack backup (tar + restic, snapshots, status metrics) |
| [`vault-seal-watcher.md`](foundation/vault-seal-watcher.md) | Retired Vault auto-unseal watcher (replaced by an alert-only OpenBao seal watcher) |
| [`swag.md`](foundation/swag.md) | SWAG nginx reverse proxy, wildcard SSL |
| [`authentik.md`](foundation/authentik.md) | SSO, forward auth, OIDC provider |
| [`vaultwarden.md`](foundation/vaultwarden.md) | Password manager (Bitwarden-compatible) |
| [`vault.md`](foundation/vault.md) | OpenBao secrets store: AppRole auth, Shamir unseal, Raft snapshots |
| [`dockhand.md`](foundation/dockhand.md) | Docker stack manager UI |

## [`observability/`](observability/) — Metrics, Logs & Traces (15)

| Doc | Service |
|-----|---------|
| [`grafana-alloy.md`](observability/grafana-alloy.md) | Grafana, Loki, Alloy stack (Loki multi-tenant) |
| [`alloy-relay.md`](observability/alloy-relay.md) | Alloy ingest relay for remote host Loki pushes |
| [`grafana-dashboards.md`](observability/grafana-dashboards.md) | Dashboard inventory and management |
| [`grafana-image-renderer.md`](observability/grafana-image-renderer.md) | Grafana image renderer sidecar |
| [`grafana-mcp.md`](observability/grafana-mcp.md) | Grafana query MCP server |
| [`influxdb.md`](observability/influxdb.md) | Time-series metrics (InfluxDB 3) |
| [`telegraf.md`](observability/telegraf.md) | Host and Docker metrics collection |
| [`prometheus.md`](observability/prometheus.md) | Prometheus scraping |
| [`signoz.md`](observability/signoz.md) | APM + distributed tracing (ClickHouse backend) |
| [`signoz-mcp.md`](observability/signoz-mcp.md) | SigNoz query MCP server |
| [`langfuse.md`](observability/langfuse.md) | LLM observability (traces, scores, datasets) |
| [`langfuse-mcp.md`](observability/langfuse-mcp.md) | Langfuse query MCP server |
| [`loki-mcp.md`](observability/loki-mcp.md) | Loki log query MCP server |
| [`nvidia-exporter.md`](observability/nvidia-exporter.md) | GPU metrics exporter |
| [`healthchecks.md`](observability/healthchecks.md) | Cron-liveness monitor (crontab jobs ping it; Prometheus scrapes check state) |

## [`ai-search/`](ai-search/) — AI Inference & Search (13)

| Doc | Service |
|-----|---------|
| [`ollama.md`](ai-search/ollama.md) | Local LLM inference |
| [`ollama-queue-proxy.md`](ai-search/ollama-queue-proxy.md) | Queuing, auth, and routing layer in front of Ollama |
| [`open-webui.md`](ai-search/open-webui.md) | Multi-model chat UI |
| [`searxng.md`](ai-search/searxng.md) | Private meta-search engine |
| [`searxng-mcp.md`](ai-search/searxng-mcp.md) | Web search + fetch cascade MCP server |
| [`firecrawl.md`](ai-search/firecrawl.md) | JS-rendered web extraction, legacy `firecrawl-simple` stack (decommissioned 2026-11-29) |
| [`firecrawl-v2.md`](ai-search/firecrawl-v2.md) | Upstream Firecrawl, the current extraction backend (replaced the legacy stack above) |
| [`byparr.md`](ai-search/byparr.md) | Challenge-solving headless browser, searxng-mcp's solver tier |
| [`crawl4ai.md`](ai-search/crawl4ai.md) | Web crawling |
| [`reranker.md`](ai-search/reranker.md) | ML result reranking |
| [`hister.md`](ai-search/hister.md) | Browser history semantic search |
| [`kiwix.md`](ai-search/kiwix.md) | Offline Wikipedia / Stack Overflow / Arch Wiki |
| [`llm-providers.md`](ai-search/llm-providers.md) | Which LLM each memory/search consumer calls, and why |

## [`memory/`](memory/) — Memory & Knowledge Graph (10)

| Doc | Service |
|-----|---------|
| [`memory-architecture.md`](memory/memory-architecture.md) | **Start here** — full three-tier memory system overview with diagrams |
| [`memory-stack.md`](memory/memory-stack.md) | Milvus (stopped) + OpenSearch (live) Docker stack |
| [`memory-services.md`](memory/memory-services.md) | PM2 indexing services and promotion pipeline |
| [`scribe.md`](memory/scribe.md) | Transcript extractor + session digest writer |
| [`memsearch.md`](memory/memsearch.md) | Hybrid vector+BM25 search library, retired 2026-09-17 |
| [`memsearch-mcp.md`](memory/memsearch-mcp.md) | memsearch MCP server, retired 2026-09-17 |
| [`memsearch-summarize.md`](memory/memsearch-summarize.md) | Session transcript summarizer, retired 2026-09-17 (replaced by scribe) |
| [`memory-expire.md`](memory/memory-expire.md) | Expired note eviction cron |
| [`memory-compact-qc.md`](memory/memory-compact-qc.md) | QC grader for memsearch `compact`, retired with memsearch (replaced by scribe's `qc-report`) |
| [`graphiti.md`](memory/graphiti.md) | Temporal knowledge graph (Neo4j backend), retired 2026-08-05 |

## [`agent/`](agent/) — Agent Infrastructure (20)

| Doc | Service |
|-----|---------|
| [`scoped-mcp.md`](agent/scoped-mcp.md) | Per-agent MCP proxy — manifest schema, Phase 7 hardening, OpenBao/Vault integration |
| [`agent-bus.md`](agent/agent-bus.md) | Inter-agent event log, HMAC signing, NATS federation |
| [`task-queue-mcp.md`](agent/task-queue-mcp.md) | Task queue MCP server |
| [`task-queue-widget.md`](agent/task-queue-widget.md) | Task queue dashboard widget (React, embedded in Matrix), retired 2026-10-25 |
| [`task-dispatcher.md`](agent/task-dispatcher.md) | Task routing and headless agent session launcher |
| [`pool-manager.md`](agent/pool-manager.md) | Ephemeral agent session directory pre-warming |
| [`synapse.md`](agent/synapse.md) | Matrix homeserver |
| [`matrix-mcp.md`](agent/matrix-mcp.md) | Matrix send/receive MCP server |
| [`matrix-dispatcher.md`](agent/matrix-dispatcher.md) | Matrix-to-agent task dispatch loop, retired 2026-10-29 |
| [`matrix-admin-bot.md`](agent/matrix-admin-bot.md) | Matrix room administration bot, retired 2026-10-29 |
| [`matrix-task-queue-bot.md`](agent/matrix-task-queue-bot.md) | Matrix task queue notification bot, retired 2026-10-29 |
| [`nats.md`](agent/nats.md) | NATS JetStream event bus |
| [`nats-mcp.md`](agent/nats-mcp.md) | Read-only NATS monitoring MCP server, retired 2026-11-14 |
| [`dragonfly.md`](agent/dragonfly.md) | Agent state backend (Redis-compatible) |
| [`postgres.md`](agent/postgres.md) | Agent session registry + HITL approval audit (PostgreSQL) |
| [`steward.md`](agent/steward.md) | Config-proposer agent for the root-owned manifest and workspace-policy surface, retired 2026-11-13 (fully removed) |
| [`forge-config-mcp.md`](agent/forge-config-mcp.md) | Closed op vocabulary steward authored config proposals through, retired 2026-12-10 (repository archived) |
| [`webhook-doorman.md`](agent/webhook-doorman.md) | Fail-closed inbound webhook router (verify, dedupe, fan out to sinks) |
| [`matrix-hitl-bot.md`](agent/matrix-hitl-bot.md) | Matrix front end for HITL approvals, decommissioned 2026-09-27 |
| [`harlock.md`](agent/harlock.md) | Resident personal-assistant Matrix agent, decommissioned 2026-08-08 |

## [`mcp-servers/`](mcp-servers/) — Infrastructure MCP Servers (12)

| Doc | Service |
|-----|---------|
| [`system-ops.md`](mcp-servers/system-ops.md) | File, directory, and command execution MCP |
| [`githost-mcp.md`](mcp-servers/githost-mcp.md) | Git + GitHub / Gitea / GitLab MCP (74 tools) |
| [`dockhand-mcp.md`](mcp-servers/dockhand-mcp.md) | Docker container and stack management MCP |
| [`patchmon-mcp.md`](mcp-servers/patchmon-mcp.md) | Apt patch management MCP, retired 2026-10-26 |
| [`pm2-mcp.md`](mcp-servers/pm2-mcp.md) | PM2 process management MCP |
| [`code-server-mcp.md`](mcp-servers/code-server-mcp.md) | code-server management MCP, retired 2026-10-28 |
| [`plane-mcp.md`](mcp-servers/plane-mcp.md) | Plane issue tracking MCP, retired 2026-10-25 |
| [`backrest-mcp.md`](mcp-servers/backrest-mcp.md) | Backup plan status, snapshots, restore MCP (Backrest) |
| [`vikunja-mcp.md`](mcp-servers/vikunja-mcp.md) | Vikunja task/project tracker MCP |
| [`librechat-mcp.md`](mcp-servers/librechat-mcp.md) | LibreChat agent management MCP (22 tools) |
| [`doc-cache-mcp.md`](mcp-servers/doc-cache-mcp.md) | Allowlisted list/add/sync MCP for the shared documentation cache |
| [`datastore-mcp.md`](mcp-servers/datastore-mcp.md) | Read-only multi-database query MCP, parked 2026-10-25 |

## [`cicd/`](cicd/) — CI/CD & Dev Tools (7)

| Doc | Service |
|-----|---------|
| [`woodpecker.md`](cicd/woodpecker.md) | Woodpecker CI |
| [`temporal.md`](cicd/temporal.md) | Temporal workflow engine, retired 2026-10-25 |
| [`renovate.md`](cicd/renovate.md) | Automated dependency updates |
| [`patchmon.md`](cicd/patchmon.md) | Apt patch tracking (operator patches fleet hosts in the UI) |
| [`code-server.md`](cicd/code-server.md) | VS Code in the browser |
| [`cloudcli.md`](cicd/cloudcli.md) | Browser Claude Code UI |
| [`owners-manual.md`](cicd/owners-manual.md) | Auto-generated platform reference (MkDocs site) |

## [`platform/`](platform/) — Deploys, Monitoring & Doc Health (12)

| Doc | Service |
|-----|---------|
| [`forge-deploy.md`](platform/forge-deploy.md) | Single deploy entry point: refuses unmerged, red-CI, unaudited or unapproved deploys; per-type adapters with rollback |
| [`doc-health.md`](platform/doc-health.md) | Documentation audit system (weekly full scan + nightly targeted) |
| [`programme-graph.md`](platform/programme-graph.md) | One graph over every programme ledger, the task queue and the component registry; daily check, digest and the cross-programme gates skills call |
| [`doc-sync-daily.md`](platform/doc-sync-daily.md) | Daily documentation sync cron |
| [`disk-space-probe.md`](platform/disk-space-probe.md) | Disk usage monitoring + Matrix alerts |
| [`snapshot-monitoring.md`](platform/snapshot-monitoring.md) | Btrfs snapshot capacity + bloat monitoring |
| [`drift-detector-scan.md`](platform/drift-detector-scan.md) | Configuration drift detection |
| [`build-unblock-scan.md`](platform/build-unblock-scan.md) | Stalled build detection |
| [`git-drift-alert.md`](platform/git-drift-alert.md) | Uncommitted git change alerting |
| [`git-remote-cred-check.md`](platform/git-remote-cred-check.md) | Plaintext credentials in git remote URLs, alerting |
| [`writer-doc-queue.md`](platform/writer-doc-queue.md) | Daily headless writer session that works approved doc tasks |
| [`forge-scanners.md`](platform/forge-scanners.md) | osv-scanner offline DB refresh (daily root cron) for the security prescan |

## [`apps/`](apps/) — Productivity & Self-Hosted Services (8)

| Doc | Service |
|-----|---------|
| [`nextcloud.md`](apps/nextcloud.md) | File sync, collaboration suite |
| [`librechat.md`](apps/librechat.md) | Self-hosted multi-provider AI chat web app |
| [`proton-bridge.md`](apps/proton-bridge.md) | Proton Mail SMTP relay (native) |
| [`stunnel.md`](apps/stunnel.md) | TLS wrapper for Proton Mail Bridge |
| [`tools-stack.md`](apps/tools-stack.md) | 8 stateless browser utilities (PDF, diagrams, dev tools, image edit) |
| [`vikunja.md`](apps/vikunja.md) | Self-hosted task and project tracker (the platform's ticket system) |
| [`homepage.md`](apps/homepage.md) | Service dashboard behind a locked-down Docker socket proxy |
| [`plane.md`](apps/plane.md) | Previous issue tracker, parked 2026-10-25 (stack stopped, kept intact) |

## Top level — Uncategorised (6)

These sit directly in `docs/components/` rather than in a category directory.

| Doc | Service |
|-----|---------|
| [`venv-deploy.md`](venv-deploy.md) | Repeatable deploy step installing Python services into per-service venvs |
| [`dep-update-check.md`](dep-update-check.md) | Weekly check for host-global dependency updates (npm, pip venvs, Claude Code CLI, Node.js) |
| [`forge-reboot-gate.md`](forge-reboot-gate.md) | Gated daily reboot window for pending kernel updates |
| [`plugin-drift-sentinel.md`](plugin-drift-sentinel.md) | Drift detector for forked Claude Code plugin marketplaces (alerts, never repairs) |
| [`jobsearch-mcp.md`](jobsearch-mcp.md) | Job-search assistant MCP server |
| [`nextcloud-mcp.md`](nextcloud-mcp.md) | Nextcloud admin, provisioning and WebDAV MCP, retired 2026-10-28 |
