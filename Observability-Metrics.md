# Observability: Metrics

Metrics are the quantitative pillar in LedgerDB. Where the watcher's own output tells you what one sync pass did and the audit log tells you which transactions actually committed, metrics tell you how many transactions per second the replica is keeping up with, how long it has been since the index last caught up, when the last sync succeeded, how often a sync pass fails, how long a sync pass takes, and how many duplicate keys the `unique` index specs have. They are emitted by exactly one command — `ledgerdb index watch` — and they are emitted only when the operator opts in.

This page documents the seven collectors defined in `internal/app/index/metrics.go`, the labels they carry, the rationale for the counter/gauge/histogram choices, the loopback-only-by-default bind policy, how to enable scraping, and how the dashboard at `dashboards/grafana/ledgerdb-watch.json` and the alerts in [Alerts](Ops-Alerts) consume them.

## What this page covers

- The full catalog of metrics emitted by `ledgerdb index watch`.
- The opt-in `--metrics-addr` flag and the `--metrics-allow-public` safety net.
- The private-registry choice and why the metrics layer does not touch the Prometheus default registry.
- The label cardinality discipline (`collection` plus a small bucketed `reason`).
- The relationship between `OnTxApplied`, `OnSyncError`, `OnSyncDuration`, and `OnSyncSuccess` callbacks and the collectors they drive.
- How to scrape these series and what the alerts in [Alerts](Ops-Alerts) express against them.

## What this page does not cover

- Per-CLI-invocation metrics for one-shot commands like `put` or `patch`. There are none; metrics are tied to the long-running `index watch` loop. The resident `serve --stdio` process has no metrics endpoint either.
- Distributed tracing metrics or RED/USE rollups derived from spans. Tracing is on the roadmap (Epic [#4](https://github.com/osvaldoandrade/ledgerdb/issues/4)) and not in v0.3.x.
- Process-level metrics like Go runtime memory or goroutine counts. The private registry only registers LedgerDB's own collectors; the standard `prometheus.NewGoCollector` is not added, deliberately, so the exposed surface stays minimal and predictable.
- Repository health such as loose objects, pack count or how many commits the sidecar is behind. `ledgerdb doctor --json` reports those (`objects`, `sidecar.behind_commits`), and [Alerts](Ops-Alerts) shows how to export its checks through the node_exporter textfile collector.

## Opt-in: `--metrics-addr`

The flag is declared in `internal/cli/cmd_index.go:293`:

```go
cmd.Flags().StringVar(&metricsAddr, "metrics-addr", "",
    "Bind Prometheus /metrics on host:port (use 'auto' for 127.0.0.1:9090). Empty disables metrics.")
```

The wiring in the same file (`cmd_index.go:207-225`) constructs the `*Metrics` instance only when the flag is non-empty, calls `metrics.RunServer` to bind the listener, defers a graceful shutdown, and prints the bound address to stderr unless `--quiet` was set. The default is empty, which means no listener, no HTTP server, no Prometheus collectors registered. Zero overhead when off.

The convenience value `auto` resolves to `127.0.0.1:9090` (`metrics.go:193-195`). That is enough for most workstation use; production deployments typically set an explicit `host:port` that aligns with their Prometheus scrape config.

The bind is loopback-only by default. `assertLoopback` at `metrics.go:215-227` accepts only `127.0.0.0/8`, `::1`, and the literal `localhost`. A bind to `0.0.0.0` or to a public interface returns `ErrPublicBindRefused`:

```go
var ErrPublicBindRefused = errors.New("metrics endpoint refusing to bind on non-loopback host; pass --metrics-allow-public to override")
```

(`metrics.go:183`)

That posture matches LedgerDB's overall workstation-class default — LedgerDB does not, by accident, expose its observability surface to the network. Production deployments that scrape from a separate host pass `--metrics-allow-public` explicitly, and the operator who did so is on record having made that decision.

The HTTP server itself is plain `net/http` with a five-second `ReadHeaderTimeout` (`metrics.go:204-210`) and a `promhttp.HandlerFor` bound to the private registry on the single path `/metrics`. There is no authentication on `/metrics`. The expectation is that the bind address is reachable only from trusted scrapers (the loopback default makes that the trivial case).

## The private registry

`NewMetrics` constructs a fresh `prometheus.Registry` and registers every collector against it (`newMetrics`, `metrics.go:57-111`). It never touches `prometheus.DefaultRegisterer`. This matters for three reasons.

First, the binary is a CLI. The same process can in principle invoke `index watch` more than once in a test or a script; default-registry registration would either deduplicate (and silently merge state across runs) or panic on the second registration. The private registry sidesteps both failure modes.

Second, the `/metrics` endpoint serves LedgerDB's series and almost nothing else. There is no `go_*` runtime metric and no `process_*` family. The one foreign name is `promhttp_metric_handler_errors_total{cause}`, which the HTTP handler registers in the same registry because the registry is passed to it as `HandlerOpts.Registry`. Seven LedgerDB names appear in the exposition, plus standard Prometheus exposition metadata; the two labelled counters appear only after their first increment. A scrape's payload is bounded and the names are stable.

Third, the metrics layer can be embedded by a test harness or other code inside the module without contaminating the embedder's own Prometheus registry. The `Registry()` accessor at `metrics.go:115-117` is the explicit hook for that case. The package is internal, so programs outside the module cannot import it, and the Go SDK exposes no metrics.

The cost of the choice is that some operators expect to see `go_goroutines` and `process_resident_memory_bytes` alongside the application series. They will not. The runtime metrics for a `ledgerdb index watch` are best collected by a node-level exporter alongside it.

## The metric catalog

All seven collectors are constructed in `newMetrics` (`internal/app/index/metrics.go:57-111`). The wire-up to the sync service is one-way: the service calls `OnTxApplied`, `OnSyncError`, `OnSyncDuration`, and `OnSyncSuccess` (defined on the `Observer` interface at `internal/app/index/ports.go:89-100`), and `*Metrics` updates the corresponding collector. Two collectors work differently: `ledgerdb_replication_lag_seconds` is computed when Prometheus scrapes, from the time of the last `OnSyncSuccess`, and nothing drives `ledgerdb_cas_retries_observed_total` (see below).

### `ledgerdb_tx_applied_total`

```
# HELP ledgerdb_tx_applied_total Total transactions applied to the SQLite index by ledgerdb index watch.
# TYPE ledgerdb_tx_applied_total counter
ledgerdb_tx_applied_total{collection="orders"} 184217
ledgerdb_tx_applied_total{collection="users"}  3902
```

Defined at `metrics.go:62-68`. Labelled by `collection`. Empty collection names are normalized to the literal string `unknown` in `OnTxApplied` (`metrics.go:119-126`) so the series stays queryable even if a tx slips through with no collection.

The increment happens when `commitUnit` (`internal/app/index/service.go:172-190`) publishes the events of a SQLite transaction, and only after that transaction committed: a batch that rolls back, on a sidecar I/O error for example, is never counted. What one increment stands for depends on the sync mode. In history mode the watcher applies every transaction of every new commit. In state mode, the default, it applies the latest transaction of each document whose `state/` entry changed since the previous sync, so a document written five times between two syncs counts once. The counter is a "how busy is the watcher" signal, not a count of the writes made upstream.

The PromQL pattern is `rate(ledgerdb_tx_applied_total[5m])`, broken out by `collection` with `sum by (collection) (...)`. The Grafana dashboard at `dashboards/grafana/ledgerdb-watch.json` puts this on the first panel.

### `ledgerdb_sync_errors_total`

```
# HELP ledgerdb_sync_errors_total Total errors encountered while syncing the index, labelled by collection and reason.
# TYPE ledgerdb_sync_errors_total counter
ledgerdb_sync_errors_total{collection="_",reason="commit_not_found"} 12
ledgerdb_sync_errors_total{collection="_",reason="fetch_unavailable"} 1
```

Defined at `metrics.go:69-75`. Labelled by `collection` and `reason`. The `reason` is produced by `classifyErr` in `internal/app/index/service.go:104-127`, which buckets known sentinel errors into seven low-cardinality strings — `commit_not_found` (`ErrCommitNotFound`), `fetch_unavailable` (`ErrFetchUnavailable`), `missing_document` (`ErrMissingDocument`), `patch_unsupported` (`ErrPatchUnsupported`), `state_unavailable` (`ErrStateUnavailable`), `merge_unsupported` (`ErrMergeCommitUnsupported`) and `canceled` (`context.Canceled`, `context.DeadlineExceeded`) — with everything else bucketed as `other`. A sync pass fails as a whole, so the service always passes an empty collection, which `OnSyncError` normalizes to `_`; an empty reason would become `unknown` (`metrics.go:131-139`). The series appears in the exposition after the first error.

The deliberate cardinality cap is the point. A naive implementation that used the raw `err.Error()` as the label would explode the time-series count under any failure mode that varies a path or an offset in the error message. The bucketing is what makes rules on this counter, such as the `LedgerDBSyncErrors` alert in [Alerts](Ops-Alerts), safe to deploy on a shared Prometheus.

The increment is called from `SyncService.Sync` (`service.go:52-64`) once per failed sync pass, not per failed tx. That keeps the rate proportional to sync passes, not to retry storms. Under sustained failure the watcher also backs off: the next attempt waits `--interval` (default 5s), then twice that, doubling up to one minute, so a watcher that keeps failing adds about one error a minute (0.017/s). A success resets the backoff, so intermittent failures between successes push the rate higher than a permanent failure does.

### `ledgerdb_replication_lag_seconds`

```
# HELP ledgerdb_replication_lag_seconds Seconds since the index last caught up with the head it observed (end of the last successful sync; process start before the first). Grows while syncs fail.
# TYPE ledgerdb_replication_lag_seconds gauge
ledgerdb_replication_lag_seconds 0.05
```

Defined at `metrics.go:97-100`. Unlabelled. It is *not* the wall-clock difference between the upstream's latest commit timestamp and the local apply time. It is the wall-clock difference between *now* and the moment the index last caught up with the head it observed: the end of the last successful sync, or the start of the process before the first one.

The gauge is a `GaugeFunc`: `lagSeconds` (`metrics.go:158-167`) computes it at scrape time from the moment `OnSyncSuccess` (`metrics.go:149-156`) last recorded:

```go
func (m *Metrics) OnSyncSuccess(result SyncResult) {
    now := m.clock()
    m.mu.Lock()
    m.caughtUpAt = now
    m.mu.Unlock()
    m.lastSuccess.Set(float64(now.UnixNano()) / float64(time.Second))
    m.uniqueViolations.Set(float64(result.UniqueViolations))
}
```

Every successful sync resets the lag, including one that found nothing new, so a quiet but healthy repository keeps it below `--interval` (plus `--jitter`) plus the duration of one sync. Because it is computed at scrape time, it keeps growing while syncs fail or a sync hangs, which is exactly when an alert on it must fire.

That makes a plain threshold a sound alert: the `LedgerDBIndexStale` rule in [Alerts](Ops-Alerts) fires when the gauge stays above 300 for five minutes.

### `ledgerdb_index_last_success_timestamp_seconds`

```
# HELP ledgerdb_index_last_success_timestamp_seconds Unix time of the last successful index sync. Zero until the first success.
# TYPE ledgerdb_index_last_success_timestamp_seconds gauge
ledgerdb_index_last_success_timestamp_seconds 1.7981126674363e+09
```

Defined at `metrics.go:76-79` and set by `OnSyncSuccess`. Unlabelled. `time() - ledgerdb_index_last_success_timestamp_seconds` is the age of the last success. Unlike the lag, the timestamp reads zero after a restart until the first sync succeeds, which tells a watcher that has not caught up yet from one that has.

### `ledgerdb_index_sync_duration_seconds`

```
# HELP ledgerdb_index_sync_duration_seconds Wall time spent in a single index sync iteration.
# TYPE ledgerdb_index_sync_duration_seconds histogram
ledgerdb_index_sync_duration_seconds_bucket{le="0.005"} 0
ledgerdb_index_sync_duration_seconds_bucket{le="0.01"}  3
ledgerdb_index_sync_duration_seconds_bucket{le="0.025"} 18
...
ledgerdb_index_sync_duration_seconds_bucket{le="+Inf"} 12834
ledgerdb_index_sync_duration_seconds_sum 1842.7
ledgerdb_index_sync_duration_seconds_count 12834
```

Defined at `metrics.go:84-88` with `syncDurationBuckets` (`metrics.go:48`): Prometheus' default buckets, `.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10` seconds, followed by `30, 60, 120, 300, 600`. Unlabelled. Observed once per sync iteration, failed or successful, in `SyncService.Sync` (`service.go:52-64`), covering the full path of fetch (if enabled) + commit listing + tx decode + sidecar apply + state write + the count of unique violations.

The histogram is the right shape because the SLO question is always a percentile question. "Most sync iterations complete in under 50ms but the 99th percentile is at 800ms" is operationally different from "the average sync iteration is 75ms," and only the histogram lets you separate the two. `histogram_quantile(0.99, rate(ledgerdb_index_sync_duration_seconds_bucket[5m]))` gives you the p99; the same expression with `0.5` gives you the median.

The default buckets cover the typical regime well. A sync iteration that goes past one second is already worth investigating (either the upstream has produced an unusual number of commits or the sidecar is slow). The five longer buckets exist because an initial sync or a catch-up after downtime takes minutes. `histogram_quantile` never returns more than the largest finite bound: before v0.3.2 the histogram used only the default buckets, so every sync over 10 seconds fell into `+Inf` and a percentile threshold above 10 seconds could never fire. Percentiles up to 600 seconds are now measurable; a pass slower than that still only reaches `+Inf`.

### `ledgerdb_index_unique_violations`

```
# HELP ledgerdb_index_unique_violations Duplicate keys recorded for unique index specs (table ledger_index_violations) after the last successful sync.
# TYPE ledgerdb_index_unique_violations gauge
ledgerdb_index_unique_violations 0
```

Defined at `metrics.go:80-83` and set by `OnSyncSuccess` from the count that every sync reads back from `ledger_index_violations` (`service.go:84-88`). Unlabelled. Uniqueness is not enforced at write time: a `unique` index spec never blocks a sync, and the sidecar records duplicate keys in that table instead, one row per key with the collection, the index, the key and the colliding documents. A value above zero means documents share a key that their collection declared unique.

### `ledgerdb_cas_retries_observed_total`

```
# HELP ledgerdb_cas_retries_observed_total Deprecated: always 0, and removed in v0.5.0. index watch writes nothing, so it has no CAS retries to observe; a writer whose attempts run out exits 4 with retryable true.
# TYPE ledgerdb_cas_retries_observed_total counter
ledgerdb_cas_retries_observed_total 0
```

Defined at `metrics.go:89-92`. Unlabelled. The counter is deprecated: no code path increments it, so it always reads 0, and v0.5.0 removes it, the first release the [deprecation policy](Stability-Deprecation) allows (deprecated in 0.3, kept through 0.4). The watcher writes no transactions (its fetch only updates `refs/remotes/origin/main` and fast-forwards `main`), and the processes that do (the `doc` write commands, `sync`, the Go SDK, `serve` and the other writing commands) retry compare-and-swap on `refs/heads/main` inside their own process, up to five attempts with jittered backoff, without reporting to any metrics endpoint. `casRetryHook` in `internal/infra/gitrepo/tx_store.go` is a test-only hook and is nil in production.

A writer sees contention directly instead: when its attempts run out, the command exits with code 4 (`conflict`, with `"retryable": true` in its JSON error). The cookbook in [Alerts](Ops-Alerts) has no rule on this counter, and the reference dashboard has no panel for it. Operators who want a cluster-wide CAS retry rate need a writer-side metrics endpoint, which v0.3.2 does not have.

## Scraping configuration

A minimal Prometheus scrape config for a single watcher:

```yaml
scrape_configs:
  - job_name: ledgerdb-watch
    metrics_path: /metrics
    scrape_interval: 15s
    static_configs:
      - targets: ['127.0.0.1:9090']
```

For a fleet of replicas, the conventional pattern is one target per host, each running `ledgerdb index watch --metrics-addr 127.0.0.1:9090` with the Prometheus scraper either co-located on each host (pulling from loopback) or sitting on a control-plane host with `--metrics-allow-public` enabled on the watchers and a firewall constraining the source IP.

A 15-second scrape interval is the right starting value. The metrics surface is small enough that scraping every 5 seconds is also fine; the `for:` clauses on the alerts in [Alerts](Ops-Alerts), two to thirty minutes, are long enough to absorb the resulting jitter.

The Grafana dashboard ships at `dashboards/grafana/ledgerdb-watch.json`. Its six panels show transactions applied per second, replication lag, index sync duration (p50 and p95 of `ledgerdb_index_sync_duration_seconds`), sync errors per second, unique-index violations, and the standard `up{job="ledgerdb-watch"}` liveness probe. Each panel's description names the source metric, and four name the rule of [Alerts](Ops-Alerts) that watches the same series: `LedgerDBIndexStale` (lag above 300 s), `LedgerDBSyncSlow` (the p95), `LedgerDBUniqueViolations` and `LedgerDBWatchDown`. No panel shows the last success or the deprecated `ledgerdb_cas_retries_observed_total`. Loose objects and packs are not exported as metrics; `ledgerdb doctor --json` reports them.

## Per-collection cardinality

`ledgerdb_tx_applied_total` carries a `collection` label (`ledgerdb_sync_errors_total` has one too, always `_`). The cardinality budget is one series per active collection in the workload. For LedgerDB's intended workstation-to-small-server scale, that is single digits to low hundreds of collections, well within any Prometheus's capacity.

There is deliberately no `doc_id` or `tx_id` label on any metric. Document and transaction identifiers are unbounded cardinality; per-doc metrics would blow up the TSDB on any non-toy workload. Per-doc visibility lives in the [Observability Audit Log](Observability-Audit-Log), which is a file, not a metric, and scales through different mechanisms than Prometheus. No log record carries document or transaction identifiers either (see [Observability Logging](Observability-Logging)).

If a particular deployment has a small enough collection count that per-collection latency histograms would be tractable, the change is more than a label: a sync pass spans collections and `OnSyncDuration` receives only its total, so per-collection timing would have to be measured inside the sync. The codebase does not do this because the typical operator question is fleet-level ("is the sync loop slow on this host"), not per-collection ("is the sync loop slow when processing orders specifically"). The audit log answers the latter for the cases where it matters.

## Alerts

The cookbook in [Alerts](Ops-Alerts) defines five alert rules keyed to the metrics above:

- `LedgerDBIndexStale` — `ledgerdb_replication_lag_seconds > 300` for 5 minutes.
- `LedgerDBSyncErrors` — `sum by (reason) (rate(ledgerdb_sync_errors_total[10m])) > 0.05` for 10 minutes. Because of the backoff described above, it fires on intermittent failures between successes; a watcher that keeps failing slows to about 0.017 errors per second and is caught by `LedgerDBIndexStale`.
- `LedgerDBSyncSlow` — the p95 of `ledgerdb_index_sync_duration_seconds` over 15 minutes above 30 seconds, for 15 minutes. It needs the buckets above 10 seconds that v0.3.2 added; [Alerts](Ops-Alerts) gives the variant for older watchers.
- `LedgerDBUniqueViolations` — `ledgerdb_index_unique_violations > 0` for 30 minutes.
- `LedgerDBWatchDown` — `up{job="ledgerdb-watch"} == 0` for 2 minutes.

It adds three rules on the `ledgerdb doctor --json` report exported through the node_exporter textfile collector (`LedgerDBRepositoryCritical`, `LedgerDBRepositoryDegraded`, `LedgerDBDoctorMissing`), which do not use the watcher's metrics. No rule uses `ledgerdb_cas_retries_observed_total`.

The cookbook is the operator-facing companion to this page; this page is the source-of-truth for which Go file each series comes from.

## See also

- [Observability Overview](Observability-Overview)
- [Observability Logging](Observability-Logging)
- [Observability Audit Log](Observability-Audit-Log)
- [Performance Overview](Performance-Overview)
- `internal/app/index/metrics.go` — collector definitions and the loopback bind policy.
- `internal/app/index/service.go` — the `Observer` call sites that drive the counters.
- `internal/cli/cmd_index.go` — the `--metrics-addr` flag and the `RunServer` wiring.
- [Alerts](Ops-Alerts) — the Prometheus alerting cookbook.
- `dashboards/grafana/ledgerdb-watch.json` — the reference Grafana dashboard.
