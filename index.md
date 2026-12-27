---
index-kind: routing
source-of-truth: directory
generator: kb-index.py render homelab-agent
consumers: []
---

# homelab-agent — Document Index

Machine-readable navigation index for the homelab-agent platform repository. Load only the sections relevant to your task — don't load everything at once.

## Repo Map

```
homelab-agent/
├── README.md                    # Architecture overview, hardware, component tables
├── AGENTS.md                    # Agent roster, scoped-mcp architecture, key docs
├── CHANGELOG.md                 # Build history
├── index.md                     # THIS FILE — navigation index
├── docs/
│   ├── components/              # Per-service operational reference
│   │   ├── foundation/          # Host, reverse proxy, auth, secrets, backups
│   │   ├── observability/       # Grafana, Loki, SigNoz, Langfuse, Healthchecks
│   │   ├── ai-search/           # Ollama, SearXNG, Firecrawl, Reranker
│   │   ├── memory/              # Memory architecture, scribe, retired Milvus/memsearch
│   │   ├── agent/               # scoped-mcp, Matrix, NATS, task queue, agent-bus
│   │   ├── apps/                # Nextcloud, Vikunja, tools stack, parked Plane
│   │   ├── mcp-servers/         # system-ops, githost, dockhand, pm2, vikunja
│   │   ├── cicd/                # Woodpecker, Renovate, PatchMon, CloudCLI
│   │   └── platform/            # Deploys, doc health, code review, disk probes, drift detection
│   ├── operations/              # Runbooks and operational procedures
│   └── diagrams/                # Architecture diagrams
├── docker/                      # Docker Compose stacks + .env.example templates
├── scripts/                     # Maintenance and monitoring scripts
├── manifests/                   # Sanitized agent manifest examples
├── claude-code/                 # Claude Code project configs per agent
├── pm2/                         # PM2 ecosystem config and process docs
└── mcp-servers/                 # MCP server index and architecture overview
```

<!-- BEGIN GENERATED: kb-index component-counts. Do not edit by hand. -->
Docs under `docs/components/` (README.md not counted): **115**

| Directory | Docs |
|---|---|
| `docs/components/` (top level) | 6 |
| `docs/components/agent/` | 20 |
| `docs/components/ai-search/` | 13 |
| `docs/components/apps/` | 8 |
| `docs/components/cicd/` | 7 |
| `docs/components/foundation/` | 11 |
| `docs/components/mcp-servers/` | 12 |
| `docs/components/memory/` | 10 |
| `docs/components/observability/` | 15 |
| `docs/components/platform/` | 13 |
<!-- END GENERATED -->

## By Layer

### Layer 1 — Host

| Doc | Topic |
|-----|-------|
| `README.md` | Hardware specs, OS, storage layout |
| `docs/components/foundation/forge-configs.md` | Host configuration management |
| `docs/components/foundation/backrest.md` | Backup solution |
| `docs/components/foundation/btrbk-daily.md` | Btrfs snapshots |
| `docs/components/foundation/btrfs-scrub-monthly.md` | Btrfs maintenance |
| `docs/components/foundation/docker-stack-backup.md` | Nightly compose-stack backup (tar + restic) |
| `docs/components/foundation/vault-seal-watcher.md` | Retired Vault auto-unseal watcher |
| `docs/operations/appdata-layout.md` | /opt/appdata directory structure |

### Layer 2 — Docker Service Stack

**Reverse proxy / Auth:**

| Doc | Topic |
|-----|-------|
| `docs/components/foundation/swag.md` | SWAG nginx reverse proxy, SSL |
| `docs/components/foundation/authentik.md` | SSO, forward auth, OIDC |
| `docs/components/foundation/vaultwarden.md` | Password manager |
| `docs/components/foundation/vault.md` | Secrets store (OpenBao) |

**Observability:**

| Doc | Topic |
|-----|-------|
| `docs/components/observability/grafana-alloy.md` | Grafana, Loki (multi-tenant), Alloy |
| `docs/components/observability/alloy-relay.md` | Remote-host Loki ingest relay (tenant forcing) |
| `docs/components/observability/grafana-dashboards.md` | Dashboard inventory |
| `docs/components/observability/grafana-image-renderer.md` | Grafana image renderer |
| `docs/components/observability/influxdb.md` | Time-series metrics |
| `docs/components/observability/telegraf.md` | Metrics collection |
| `docs/components/observability/prometheus.md` | Prometheus scraping |
| `docs/components/observability/healthchecks.md` | Cron liveness (Healthchecks, hc-run.sh wrapper, CronJobDown) |
| `docs/components/observability/signoz.md` | APM + distributed tracing |
| `docs/components/observability/langfuse.md` | LLM observability |
| `docs/components/observability/nvidia-exporter.md` | GPU metrics export |

**AI & Search:**

| Doc | Topic |
|-----|-------|
| `docs/components/ai-search/ollama.md` | Local LLM inference |
| `docs/components/ai-search/ollama-queue-proxy.md` | Queuing/auth layer in front of Ollama |
| `docs/components/ai-search/llm-providers.md` | Which LLM each memory/search consumer actually calls — single source of truth, kept separate so it can't drift out of sync with per-service docs |
| `docs/components/ai-search/open-webui.md` | Multi-model chat UI |
| `docs/components/ai-search/searxng.md` | Private meta-search |
| `docs/components/ai-search/firecrawl.md` | Web extraction — legacy stack, decommissioned 2026-11-29 (replaced by firecrawl-v2) |
| `docs/components/ai-search/firecrawl-v2.md` | Upstream Firecrawl v2 — current web extraction backend |
| `docs/components/ai-search/crawl4ai.md` | Web crawling |
| `docs/components/ai-search/reranker.md` | ML reranking |
| `docs/components/ai-search/byparr.md` | Headless-browser challenge solver (searxng-mcp fetch cascade) |
| `docs/components/ai-search/hister.md` | Browser semantic search |
| `docs/components/ai-search/kiwix.md` | Offline Wikipedia/SO/Arch Wiki |

**Memory & Knowledge:**

| Doc | Topic |
|-----|-------|
| `docs/components/memory/memory-architecture.md` | Full memory system overview |
| `docs/components/memory/memory-stack.md` | OpenSearch (full-text); Milvus stopped 2026-09-17 with the memsearch retirement |
| `docs/components/memory/memory-services.md` | PM2 indexing services and promotion pipeline |
| `docs/components/memory/memsearch.md` | Hybrid vector+BM25 search library, retired 2026-09-17 |
| `docs/components/memory/memsearch-mcp.md` | memsearch MCP server, retired 2026-09-17 |
| `docs/components/memory/memsearch-summarize.md` | Session transcript summarizer, retired 2026-09-17 (replaced by scribe) |
| `docs/components/memory/memory-expire.md` | Expired note eviction |
| `docs/components/memory/scribe.md` | Transcript extractor + session digest writer — deployed, live since 2026-09-17 |
| `docs/components/memory/graphiti.md` | Knowledge graph, retired 2026-08-05 |

**Agent Infrastructure:**

| Doc | Topic |
|-----|-------|
| `docs/components/agent/synapse.md` | Matrix homeserver |
| `docs/components/agent/nats.md` | Event bus |
| `docs/components/agent/dragonfly.md` | Agent state backend |
| `docs/components/agent/postgres.md` | Agent session registry + HITL audit |
| `docs/components/agent/webhook-doorman.md` | Inbound webhook router (GitHub, Vikunja, Grafana) |
| `docs/components/foundation/dockhand.md` | Docker stack management UI |
| `docs/components/cicd/code-server.md` | VS Code in the browser |
| `docs/components/cicd/owners-manual.md` | Auto-generated platform reference (MkDocs) |

**CI/CD & Workflow:**

| Doc | Topic |
|-----|-------|
| `docs/components/cicd/woodpecker.md` | Woodpecker CI |
| `docs/components/cicd/temporal.md` | Workflow engine, retired 2026-10-25 |
| `docs/components/cicd/renovate.md` | Dependency updates |
| `docs/components/cicd/patchmon.md` | Apt patch management |
| `docs/components/cicd/cloudcli.md` | Browser Claude Code UI |

**Apps:**

| Doc | Topic |
|-----|-------|
| `docs/components/apps/nextcloud.md` | Nextcloud file/collaboration suite |
| `docs/components/apps/plane.md` | Plane project/issue tracking app stack, parked 2026-10-25 |
| `docs/components/apps/proton-bridge.md` | Proton Mail IMAP/SMTP bridge |
| `docs/components/apps/vikunja.md` | Vikunja task/project management app |
| `docs/components/apps/stunnel.md` | TLS tunnel for Proton Bridge |
| `docs/components/apps/tools-stack.md` | 8-tool browser utilities stack |
| `docs/components/apps/librechat.md` | LibreChat multi-model chat platform |
| `docs/components/apps/homepage.md` | Homepage dashboard + Docker socket proxy sidecar |

### Layer 3 — Multi-Agent Engine

**Agent platform:**

| Doc | Topic |
|-----|-------|
| `docs/components/agent/scoped-mcp.md` | Per-agent MCP proxy, manifest schema, Phase 7 hardening |
| `docs/components/agent/agent-bus.md` | Inter-agent event log, HMAC signing, NATS federation |
| `docs/components/agent/task-queue-mcp.md` | Task queue MCP server |
| `docs/components/agent/task-queue-widget.md` | Task queue dashboard widget (React, Matrix), retired 2026-10-25 |
| `docs/components/agent/task-dispatcher.md` | Task routing and headless agent launch |
| `docs/components/agent/pool-manager.md` | Ephemeral agent session pre-warming |
| `docs/components/agent/matrix-dispatcher.md` | Matrix dispatch loop, retired 2026-10-29 |
| `docs/components/agent/matrix-mcp.md` | Matrix send/receive MCP |
| `docs/components/agent/matrix-admin-bot.md` | Matrix room admin bot, retired 2026-10-29 |
| `docs/components/agent/matrix-task-queue-bot.md` | Matrix task queue notification bot, retired 2026-10-29 |
| `docs/components/agent/matrix-hitl-bot.md` | Matrix HITL approval bot, decommissioned 2026-09-27 (signed terminal-only approval replaced it) |
| `docs/components/agent/nats-mcp.md` | Read-only NATS monitoring MCP, retired 2026-11-14 |
| `docs/components/agent/harlock.md` | Harlock personal agent, decommissioned 2026-08-08 |
| `docs/components/agent/steward.md` | Config steward agent — proposals, countersign, apply; retired (decommissioned 2026-11-13) |
| `docs/components/agent/forge-config-mcp.md` | Root-owned config surface MCP (/etc/forge), retired 2026-12-10 (kept as a design record) |
| `manifests/` | Sanitized agent manifest examples |
| `claude-code/` | Claude Code project configs |

**MCP servers — infrastructure:**

| Doc | Topic |
|-----|-------|
| `docs/components/mcp-servers/system-ops.md` | File, directory, and command MCP |
| `docs/components/mcp-servers/githost-mcp.md` | Git + GitHub/Gitea/GitLab MCP |
| `docs/components/mcp-servers/dockhand-mcp.md` | Docker container/stack management MCP |
| `docs/components/mcp-servers/patchmon-mcp.md` | Apt patch management MCP, retired 2026-10-26 |
| `docs/components/mcp-servers/pm2-mcp.md` | PM2 process management MCP |
| `docs/components/mcp-servers/code-server-mcp.md` | code-server management MCP, retired 2026-10-28 |
| `docs/components/mcp-servers/plane-mcp.md` | Plane issue tracking MCP, retired 2026-10-25 |
| `docs/components/mcp-servers/vikunja-mcp.md` | Vikunja task tracking MCP |
| `docs/components/mcp-servers/doc-cache-mcp.md` | Documentation cache MCP |
| `docs/components/mcp-servers/datastore-mcp.md` | Multi-backend datastore query MCP, parked 2026-10-25 |
| `docs/components/mcp-servers/librechat-mcp.md` | LibreChat agent-management MCP |
| `docs/components/mcp-servers/backrest-mcp.md` | Backrest backup management MCP |
| `docs/components/nextcloud-mcp.md` | Nextcloud admin, provisioning and WebDAV MCP, retired 2026-10-28 |
| `docs/components/jobsearch-mcp.md` | Job search tracking MCP |

**MCP servers — observability:**

| Doc | Topic |
|-----|-------|
| `docs/components/observability/grafana-mcp.md` | Grafana query MCP |
| `docs/components/observability/signoz-mcp.md` | APM trace/metric query MCP |
| `docs/components/observability/langfuse-mcp.md` | LLM trace query MCP |
| `docs/components/observability/loki-mcp.md` | Loki log query MCP |

**MCP servers — search & knowledge:**

| Doc | Topic |
|-----|-------|
| `docs/components/ai-search/searxng-mcp.md` | Web search + fetch cascade MCP |
| `docs/components/memory/memsearch-mcp.md` | Hybrid memory search MCP, retired 2026-09-17 — see `docs/components/memory/memsearch.md` |

**Memory system:**

| Doc | Topic |
|-----|-------|
| `docs/components/memory/memory-architecture.md` | Three-tier memory system overview |
| `docs/components/memory/memsearch.md` | Hybrid memory search library, retired 2026-09-17 |

**Monitoring probes (PM2 cron jobs):**

| Doc | Topic |
|-----|-------|
| `docs/components/platform/forge-deploy.md` | The single deploy entry point: merged + CI + audit-cleared + approved gate, per-type adapters, rollback |
| `docs/components/platform/code-review.md` | Code-review baseline: nightly review sweep + dead-man, findings ledger and weekly digest, re-review of redeployed units |
| `docs/components/platform/doc-health.md` | Documentation checks: kb-lint (mechanical, daily) + doc-health (weekly LLM judgment) |
| `docs/components/platform/doc-sync-daily.md` | Daily doc sync cron |
| `docs/components/platform/disk-space-probe.md` | Disk usage monitoring + alerts |
| `docs/components/platform/snapshot-monitoring.md` | Btrfs snapshot space monitoring (bloat + capacity probes, retention) |
| `docs/components/platform/writer-doc-queue.md` | Writer task-queue cron (headless doc drafting) |
| `docs/components/platform/drift-detector-scan.md` | Config drift detection |
| `docs/components/platform/build-unblock-scan.md` | Stalled build detection |
| `docs/components/platform/git-drift-alert.md` | Uncommitted git drift alerting |
| `docs/components/platform/git-remote-cred-check.md` | Plaintext credentials in git remote URLs |
| `docs/components/platform/forge-scanners.md` | osv-scanner offline DB refresh (daily root cron) for the security prescan |
| `docs/components/platform/programme-graph.md` | Cross-programme dependency graph over ledgers, task queue and component registry; gates part readiness |
| `docs/components/memory/memory-compact-qc.md` | Weekly QC on `memsearch compact` output — failing nightly since the 2026-09-17 memsearch retirement, pending retirement itself in `scribe-qc-monitoring-2026-09` part 2 |
| `docs/components/plugin-drift-sentinel.md` | Claude Code plugin marketplace drift detection |
| `docs/components/dep-update-check.md` | Dependency update scanner |
| `docs/components/forge-reboot-gate.md` | Reboot-required gate check |
| `docs/components/venv-deploy.md` | Python venv deployment pattern |
| `docs/operations/runbooks.md` | Operational runbooks |
| `docs/operations/forks.md` | Upstream forks and carried patches |
| `SECURITY.md` | Vulnerability reporting policy |

## By Task

### "I want to understand the overall architecture"
→ Read `README.md`, then `AGENTS.md`, then the relevant `docs/components/<category>/` docs

### "I want to deploy a specific service"
→ `docs/components/<category>/<service>.md`, then `docker/<service>/`

### "I want to set up the agent system"
→ `docs/components/agent/scoped-mcp.md`, then `manifests/`, then `claude-code/`

### "I want to understand the memory system"
→ `docs/components/memory/memory-architecture.md`, then `docs/components/memory/memory-services.md`

### "I want to see the full build history"
→ `CHANGELOG.md` — phase build records live in Gitea `host-forge/phases`, not in this public repo (ADR-0003)

### "I want to replicate the monitoring stack"
→ `docker/observability/`, `docs/components/observability/grafana-alloy.md`, `docs/components/observability/influxdb.md`

### "I want to understand how agents communicate"
→ `docs/components/agent/nats.md`, `docs/components/agent/agent-bus.md`, `docs/components/agent/matrix-mcp.md` (`docs/components/agent/matrix-dispatcher.md` covers the inbound Matrix router, retired 2026-10-29)

### "I want to understand how tasks are routed"
→ `docs/components/agent/task-queue-mcp.md`, `docs/components/agent/task-dispatcher.md`

### "I want to run a diagnostic or recovery procedure"
→ `docs/operations/runbooks.md`

### "I want to update a forked upstream project"
→ `docs/operations/forks.md`

## Component Inventory

Key cross-references:

| Component | Depends On | Used By |
|-----------|-----------|---------|
| `scoped-mcp` | All MCP servers | All agents |
| `matrix-mcp` | Synapse | All agents |
| `agent-bus` | NATS | All agents |
| `qmd` | File system | All agents — semantic memory recall since memsearch-mcp retired 2026-09-17 |
| `task-queue-mcp` | DragonflyDB | All agents (cross-agent handoffs) |
| `task-dispatcher` | task-queue-mcp, scoped-mcp | Platform (headless launches) |
| `system-ops` | Host OS | sysadmin, developer, writer |
| `githost-mcp` | Gitea, GitHub | developer, sysadmin, security, research, writer, fleet, harlock |
| `searxng-mcp` | SearXNG, Firecrawl, Reranker | All agents |
| `dockhand-mcp` | Docker socket | sysadmin, fleet (pinned read-only instance) |
