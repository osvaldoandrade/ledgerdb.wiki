# Operations: Alerts

This page is a copy-paste PromQL alerting cookbook for LedgerDB deployments. It covers two sources:

- the Prometheus endpoint of `ledgerdb index watch --metrics-addr`;
- the `ledgerdb doctor --json` health report, exported through the node_exporter textfile collector.

Every `ledgerdb_*` metric of the `index watch` endpoint below is registered by the current binary (`internal/app/index/metrics.go`). `ledgerdb_doctor_status` is produced by the export script on this page, and `up` by Prometheus itself. Earlier revisions of this page referenced `ledgerdb_cas_retries_total` and `ledgerdb_loose_objects_count`, which were never exported. Rules built on them could never fire.

## Metrics

### `index watch` endpoint

The endpoint exists only when `index watch` runs with `--metrics-addr` (`auto` binds 127.0.0.1:9090). It refuses a non-loopback address unless `--metrics-allow-public` is also given, so a Prometheus server on another host needs that flag, or an agent on the same host that forwards the samples.

| Metric | Type | Meaning |
| --- | --- | --- |
| `ledgerdb_tx_applied_total{collection}` | counter | Transactions applied to the sidecar. |
| `ledgerdb_sync_errors_total{collection,reason}` | counter | Failed sync passes. The watcher keeps running and retries with backoff. `reason` is `commit_not_found`, `fetch_unavailable`, `missing_document`, `patch_unsupported`, `state_unavailable`, `merge_unsupported`, `canceled` or `other` (a failed fetch counts as `other`); `collection` is always `_`, because errors are counted per pass. |
| `ledgerdb_index_last_success_timestamp_seconds` | gauge | Unix time of the last successful sync (0 before the first). |
| `ledgerdb_replication_lag_seconds` | gauge | Seconds since the index last caught up with the head it observed (since the process started, before the first success). It keeps growing while syncs fail. |
| `ledgerdb_index_sync_duration_seconds` | histogram | Wall time of one sync pass. Its buckets (`le`, in seconds) are 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10, 30, 60, 120, 300 and 600; before v0.3.2 they stopped at 10. |
| `ledgerdb_index_unique_violations` | gauge | Duplicate keys recorded for `unique` index specs (`ledger_index_violations`). Uniqueness is not enforced at write time. |
| `ledgerdb_cas_retries_observed_total` | counter | Deprecated: always 0, and removed in v0.5.0. `index watch` writes nothing, so it has no CAS retries to observe; a writer whose attempts run out exits 4 with `"retryable": true`. Do not alert on it. |
| `up{job="ledgerdb-watch"}` | gauge | Recorded by Prometheus for every scrape target; `job` is the name of your scrape job. |

### Doctor (textfile collector)

Export the doctor report every few minutes:

```sh
ledgerdb --repo /srv/ledger doctor --db /srv/ledger/index.db --json \
  | jq -r '.checks[] | "ledgerdb_doctor_status{check=\"\(.name)\"} \(if .status == "ok" then 0 elif .status == "warn" then 1 else 2 end)"' \
  > /var/lib/node_exporter/textfile/ledgerdb_doctor.prom.tmp \
  && mv /var/lib/node_exporter/textfile/ledgerdb_doctor.prom.tmp /var/lib/node_exporter/textfile/ledgerdb_doctor.prom
```

`ledgerdb_doctor_status{check}` is 0 (ok), 1 (warn) or 2 (critical) for each check. The checks are `main_ref`, `manifest`, `loose_objects`, `packs`, `stale_locks`, `gc_auto`, `remote`, `sidecar` and `maintenance`. Thresholds are in [Ops: Maintenance Runbook](Ops-Maintenance-Runbook).

## Rules

Save as `/etc/prometheus/rules/ledgerdb.yaml`, reference it from `rule_files`, and reload Prometheus. Replace the `runbook_url` root with your own.

```yaml
groups:
  - name: ledgerdb
    rules:
      - alert: LedgerDBIndexStale
        expr: ledgerdb_replication_lag_seconds > 300
        for: 5m
        labels: {severity: warning}
        annotations:
          summary: "LedgerDB sidecar has not caught up for 10 minutes"
          description: "Index sync has not succeeded for {{ $value | humanizeDuration }}. SQL readers see stale data."
          runbook_url: "https://runbooks.example.com/ledgerdb#index-stale"

      - alert: LedgerDBSyncErrors
        expr: sum by (reason) (rate(ledgerdb_sync_errors_total[10m])) > 0.05
        for: 10m
        labels: {severity: warning}
        annotations:
          summary: "LedgerDB index sync failing ({{ $labels.reason }})"
          description: "The watcher is retrying with backoff. Use --auto-rebuild for commit_not_found."
          runbook_url: "https://runbooks.example.com/ledgerdb#sync-errors"

      - alert: LedgerDBSyncSlow
        expr: histogram_quantile(0.95, sum by (le) (rate(ledgerdb_index_sync_duration_seconds_bucket[15m]))) > 30
        for: 15m
        labels: {severity: info}
        annotations:
          summary: "LedgerDB index sync p95 above 30s"
          runbook_url: "https://runbooks.example.com/ledgerdb#sync-slow"

      - alert: LedgerDBUniqueViolations
        expr: ledgerdb_index_unique_violations > 0
        for: 30m
        labels: {severity: info}
        annotations:
          summary: "Duplicate keys for a unique index spec"
          description: "See table ledger_index_violations in the sidecar."
          runbook_url: "https://runbooks.example.com/ledgerdb#unique-violations"

      - alert: LedgerDBWatchDown
        expr: up{job="ledgerdb-watch"} == 0
        for: 2m
        labels: {severity: critical}
        annotations:
          summary: "LedgerDB index watch is down"
          runbook_url: "https://runbooks.example.com/ledgerdb#watch-down"

      - alert: LedgerDBRepositoryCritical
        expr: max by (instance, check) (ledgerdb_doctor_status) >= 2
        for: 15m
        labels: {severity: critical}
        annotations:
          summary: "LedgerDB doctor check {{ $labels.check }} is critical"
          description: "Run `ledgerdb doctor` on {{ $labels.instance }} and follow the maintenance runbook."
          runbook_url: "https://runbooks.example.com/ledgerdb#doctor"

      - alert: LedgerDBRepositoryDegraded
        expr: max by (instance, check) (ledgerdb_doctor_status) == 1
        for: 6h
        labels: {severity: warning}
        annotations:
          summary: "LedgerDB doctor check {{ $labels.check }} has warned for 6 hours"
          runbook_url: "https://runbooks.example.com/ledgerdb#doctor"

      - alert: LedgerDBDoctorMissing
        expr: absent(ledgerdb_doctor_status)
        for: 1h
        labels: {severity: warning}
        annotations:
          summary: "No LedgerDB doctor report exported for an hour"
```

`histogram_quantile` never returns more than the largest finite bucket of the histogram. Since v0.3.2 that is 600 s, so `LedgerDBSyncSlow` can fire on a p95 above 30 s. An older watcher's buckets stop at 10 s (its `/metrics` has no `le="600"` bucket): its p95 never exceeds 10, and this rule never fires for it. For such a watcher use `>= 10`, which fires when more than 5% of passes take longer than 10 s.

`LedgerDBSyncErrors` catches failures that alternate with successful passes. A watcher that keeps failing backs off to one attempt a minute, about 0.017 errors per second, which stays below its threshold: `LedgerDBIndexStale` catches that case.

## Scheduled jobs

Watch the exit codes of the scheduled jobs from [Ops: Maintenance Runbook](Ops-Maintenance-Runbook) with your scheduler's own alerting:

| Job | Fails when |
| --- | --- |
| `maintenance run` | non-zero exit |
| `integrity verify --incremental --fail-on-issues` | exit 4 when issues are found |
| `backup` and `backup verify` | any non-zero exit |

`integrity verify` exits 0 even when it finds issues unless you pass `--fail-on-issues`.

## Validation checklist

- [ ] `promtool check rules ledgerdb.yaml` returns clean.
- [ ] `curl -s localhost:9090/metrics | grep ledgerdb_index_last_success_timestamp_seconds` shows a recent timestamp (use the address given to `--metrics-addr`; `auto` is 127.0.0.1:9090).
- [ ] The textfile collector exposes `ledgerdb_doctor_status` for every check.
- [ ] A test alert reaches the on-call route (temporarily lower a threshold).

## See also

- [Ops: Maintenance Runbook](Ops-Maintenance-Runbook)
- [Ops: Replication and HA](Ops-Replication-HA)
- [Storage Contract](Stability-Storage-Contract)
