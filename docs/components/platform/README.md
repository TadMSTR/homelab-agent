# Platform — Monitoring Probes & Documentation Health

Background jobs that watch for drift, resource exhaustion, and documentation staleness. Most run as PM2 cron processes and alert via Matrix when thresholds are crossed; the exception is the root system-cron OSV DB refresh ([forge-scanners.md](forge-scanners.md)), which has no alert of its own.

## Services

| Doc | Service | Schedule |
|-----|---------|----------|
| [doc-health.md](doc-health.md) | Documentation audit — weekly full scan + nightly targeted | Weekly / Nightly |
| [doc-sync-daily.md](doc-sync-daily.md) | Daily documentation sync | Daily |
| [writer-doc-queue.md](writer-doc-queue.md) | Processes approved doc tasks from the task queue via headless writer agent | Daily |
| [disk-space-probe.md](disk-space-probe.md) | Disk usage monitoring → Matrix alerts | Every 5 min |
| [snapshot-monitoring.md](snapshot-monitoring.md) | Btrfs capacity safety net + snapshot-bloat/drift trend + retention pruning | Every 15 min / Nightly |
| [drift-detector-scan.md](drift-detector-scan.md) | Configuration drift detection | Every 6 hours |
| [build-unblock-scan.md](build-unblock-scan.md) | Stalled build detection | Every 15 min |
| [programme-graph.md](programme-graph.md) | Cross-programme dependency graph over every ledger, the queue and the component registry → `graph.md` + research-room digest; skills gate on `--ready` / `--unblocked-by` / `--ticket` | Daily |
| [git-drift-alert.md](git-drift-alert.md) | Uncommitted git change alerting | Every 6 hours |
| [git-remote-cred-check.md](git-remote-cred-check.md) | Embedded-credential leak scan on git remotes | Daily |
| [code-review.md](code-review.md) | Code-review baseline: nightly security-agent review sweep + morning dead-man, findings ledger, weekly digest, re-review of redeployed units | Nightly / Daily / Weekly |
| [forge-scanners.md](forge-scanners.md) | osv-scanner offline DB refresh for the security prescan (root system cron, no alert) | Daily |

## Alert Flow

All probes send alerts to Matrix rooms when issues are detected. Critical alerts (disk space, stalled builds) go to `#alerts`, informational drift reports go to the relevant agent room.
