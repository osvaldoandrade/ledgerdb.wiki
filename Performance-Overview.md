# Performance Overview

LedgerDB's performance story is shaped by the medium it stores data in. Every write is a Git commit on `refs/heads/main`, every commit lives in the on-disk LSM-style object database that Git provides, every read either resolves a blob through the Git object store or goes to a SQLite sidecar that `index sync`, `index watch` or `serve --index-db` keeps up to date. The cost model is therefore the cost model of Git commits plus the cost model of SQLite — not the cost model of a purpose-built KV store, and not the cost model of a relational database. The numbers are different, the bottlenecks are different, and the tuning knobs are different.

This section frames how to reason about LedgerDB's performance, names the bench files that exercise the system, and is honest about what is and is not measured today.

## What this page covers

- The cost model for the four primary operations: write (`put`/`patch`/`delete`), read by key (`doc get`), query through the sidecar, and `index watch` catch-up.
- The role of CAS contention as the dominant scaling boundary for concurrent writer processes.
- What the benches under `bench/` exercise and what they do not.
- The set of knobs that move performance, with pointers to the page that documents each one.
- An explicit list of what this section does not claim.

## What this page does not cover

- Marketing numbers. The bench harness under `bench/` is a Go testing-package benchmark, and it does not print absolute throughput figures of the form "X ops/sec on hardware Y." The Go benchmark output is `ns/op` plus `B/op` plus `allocs/op`, with the median latency of writes (`p50-ms`) and the peak memory of one-shot CLI processes (`peak-rss-B/op`) as extra metrics; converting to throughput is up to the reader. Latency and memory figures measured for a release, with the scale harness (`bench/scale`) or the benchmarks, are recorded in its `CHANGELOG.md` entry with the machine they were measured on; this section quotes them with their version. The signing-cost table on [Performance Tuning Knobs](Performance-Tuning-Knobs) is older guidance and is labeled as such there; everything else is left to the reader's own run.
- Cluster-mode performance. LedgerDB is a single-process system with a Git remote for replication; there is no internal RAFT, no internal sharding, no replication-protocol cost to quantify. Cross-replica behavior is the cost of fetching and integrating (`ledgerdb sync`) plus the cost of the sidecar applying the fetched changes.
- Latency distributions for production workloads under concurrent load. The scale harness generates a repository with the write profile measured on a production team workspace and reports p50, p95 and maximum latency per operation, but it issues one operation at a time; it is not a load test.

## The cost model

Four operations dominate the wall-clock budget for a LedgerDB deployment.

**Write (`put`, `patch`, `delete`).** Each write pays for: (1) canonicalizing the new document payload (`internal/infra/canonicaljson`), (2) encoding a transaction record with `internal/infra/txv3` (protobuf), (3) staging the transaction blob, and the document's `state/` snapshot, in memory, (4) rewriting the trees above the document's stream and `state/` entries, (5) writing a new commit object referencing the parent, (6) optionally signing the commit (one `git commit-tree -S` process plus the signing backend; see the signing-cost table on [Performance Tuning Knobs](Performance-Tuning-Knobs)), (7) publishing the new objects as one pack and moving `refs/heads/main` with git's lock-file protocol and a compare-and-swap, with the flushes `--durability` asks for (`internal/infra/gitrepo/tx_store.go` with `casMaxRetries = 5` and `casBackoffBase = 25 * time.Millisecond` at lines 31-32), and (8) optionally auto-syncing with the remote when `--sync` is true: a safe fetch before the write, the `ledgerdb sync` integration (push, or replay and push) after it.

The v0.3.0 entry of `CHANGELOG.md` gives a scale. On macOS, an uncontested put took 3.5 ms with `ordered` durability and 12.5 ms with `full` in a long-lived Go process, and a one-shot `doc put` CLI process with `full` durability took about 25 ms on a one-month repository. When signing is enabled it is the largest fixed cost; without it, the largest is the device flush that `full` durability adds (5-9 ms per write on Apple SSDs, per the same entry). The largest variable cost is auto-sync (network round-trips plus the remote's processing time). Under concurrent writer processes, CAS retries dominate: a write makes up to five attempts and sleeps a random 0-25, 0-50, 0-100 and 0-200 ms between them (full jitter, see `jitteredBackoff` at `internal/infra/gitrepo/tx_store.go:462`), so it waits less than 375 ms in total before surfacing `ErrHeadChanged` to the caller (exit code 4, `retryable: true` in the CLI). Writers inside one process are serialized on the repository handle and never retry.

**Read by key (`doc get`).** A point lookup against the Git object store. The read walks the head commit's tree to the document's `state/` entry and reads two small blobs: the entry's `HEAD`, which names `tx/current.txpb`, and that transaction, which holds the whole current document (every put and patch writes one). Sharded layouts (`--layout sharded`, see `internal/domain/config.go:11-12`) add two levels of hex-prefix directories to the walk; flat layouts have none. Patches are replayed only for a document without a usable `state/` snapshot, and then only from its newest snapshot. There is no per-read commit work, no CAS, no signing — reads are cheap relative to writes. In a one-shot CLI call most of the cost is starting the process; a resident process (the Go SDK, `serve --stdio`) keeps the repository handle and decoded objects warm. The benchmarks `BenchmarkGetFlat` / `BenchmarkGetSharded` in `bench/reads_test.go:59-60` exercise the warm path; `BenchmarkCLIDocGet` and `BenchmarkServeDocGet` in `bench/cli_test.go` exercise the one-shot and resident ones.

**Query through the sidecar.** Filter and aggregate operations go through the SQLite sidecar, kept up to date by `ledgerdb index sync`, `index watch` or `serve --index-db`. The cost is whatever the SQLite query optimizer chooses; for indexed fields it is point lookups or range scans, for unindexed fields it is a sequential scan over the populated rows. The relevant tradeoff is that querying requires the sidecar to be caught up: a query against a freshly-cloned replica without a sidecar must first wait for the first sync. In the default state mode that sync reads the head's state tree once, so its cost is linear in the number of documents, not in the length of the history.

**`index watch` catch-up.** In the default state mode, each sync diffs the `state/` tree it last indexed against the head's and applies the changed documents, in batches of up to 2,000 documents or 32 MiB per SQLite transaction (`--batch-docs`); the cost is linear in the number of documents changed since the last sync. In history mode the loop walks the commits since the last recorded one, decodes each transaction, and applies it in order. That cost is approximately linear in `(commits since last state) × (txs per commit)`, with constants depending on the operation mix (PUT is cheap, PATCH reads the document's current row from the sidecar to apply the JSON Patch to, see `applyPatch` in `internal/app/index/service.go:466-482`). The `--batch-commits` flag (`internal/cli/cmd_index.go:48`) controls how many commits history mode coalesces into one SQLite transaction; larger values amortize SQLite commit cost but increase the work a crash rolls back and the next sync replays.

## CAS contention

The single most operationally consequential property of LedgerDB's write path is that `refs/heads/main` is the serialization point for *all* writes in the repo. Every commit ends with a compare-and-swap on that ref; concurrent writers race; losers retry with exponential backoff. Writers inside one process (a Go SDK client, `serve`) are serialized on the repository handle before they reach the ref, so the race is between processes.

For a single-writer workload, CAS retries do not happen. For two writer processes occasionally writing at the same moment, they happen rarely, whichever documents they touch: the compare-and-swap is on the whole ref. For two writers fighting over the same document, the loser usually fails on the stream check (the parent hash it wrote against is stale) with `ErrHeadChanged`, without backing off; the retry budget itself is spent in under 375 ms of sleep. The test at `internal/infra/gitrepo/tx_store_concurrency_test.go::TestCASRetryDistribution_Ramp` exercises the exact distribution, with the per-process repository cache disabled so that its goroutines race like separate processes: with one writer the retry count is zero; with sixteen or more writers some retries appear on either path; with a "hot document" (multiple writers patching the same `doc_id`) the parent-hash check rejects most attempts before the CAS loop runs, surfacing `domain.ErrHeadChanged` faster than the CAS retry path would.

The mitigation set is documented on [Performance Tuning Knobs](Performance-Tuning-Knobs): send the writes through one process, where they are serialized without retries; keep large collections in the sharded layout, so each attempt rewrites small trees and the window another process can win stays short; or raise the retry budget (a compile-time constant at `tx_store.go:31-32`). The right answer depends on whether contention is a real correctness signal (two writers should not both be authoring the same document) or an incidental scaling pain (many writers, naturally disjoint, occasionally racing on the ref).

## What the benches exercise

The `bench/` package contains Go testing-package benchmarks that drive the public SDK (`pkg/ledgerdbsdk`), the `ledgerdb` binary and `serve --stdio` end-to-end against real repositories. The harness is `bench/bench_test.go`: `setupRepo` initializes a fresh repo in `b.TempDir()` with a configurable `StreamLayout`, `HistoryMode` and durability and opens an SDK client on it, without opening the sidecar; `sharedRepo` seeds a read-only corpus once per process. `AutoSync` is off because the bench repos have no remote configured.

Six bench files:

- `bench/writes_test.go` — `BenchmarkPutFlat`, `BenchmarkPutSharded`, `BenchmarkPatchFlat`, `BenchmarkPatchSharded`, each in both `append` and `amend` history modes, plus `BenchmarkPutLarge` (256 KiB documents) and `BenchmarkPutDurable` (the SDK's default `ordered` durability). The first four write with `relaxed` durability, so they time the CPU work of the write path (encode, tree update, commit, pack, CAS) without device flushes. Every write benchmark also reports the median latency of its writes (`p50-ms`). No auto-push (the bench repos have no remote).
- `bench/reads_test.go` — `BenchmarkGetFlat`, `BenchmarkGetSharded`. Warm reads through one long-lived client on a corpus of `BENCH_READ_CORPUS` documents (default 1,000), seeded once per process, in a fixed pseudo-random key order.
- `bench/cli_test.go` — `BenchmarkCLIDocGet` and `BenchmarkCLIDocPut` run the `ledgerdb` binary as one process per operation and report the peak resident memory of those processes (`peak-rss-B/op`); `BenchmarkServeDocGet` sends `doc get` requests to one resident `ledgerdb serve --stdio` process.
- `bench/snapshot_test.go` — `BenchmarkSnapshotCompaction`. Measures `maintenance snapshot` cost at chain depths of 5, 50, and 500. Uses `internal/app/maintenance` directly because the SDK does not yet expose a `Snapshot` method (`TODO(#27)`).
- `bench/sync_test.go` — `BenchmarkIndexSync`. Its `full` case builds the sidecar from scratch for a 1,000-document repository; its `incremental` case brings the sidecar up to date after one write.
- `bench/bench_test.go` — the harness. No `Benchmark*` functions itself; provides `setupRepo`, `sharedRepo` and the recorder behind `p50-ms` for the others.

Two more pieces sit next to them. `bench/scale` (build tag `scale`) is the scale harness: it generates a repository with the write profile measured on a production team workspace and measures how latency and memory evolve as the repository ages. `bench/gate.conf` lists the benchmarks that the performance gate compares between the base and the head of every pull request.

Variance per iteration is dominated by filesystem I/O: pack writes, device flushes and SQLite commits. The benches do not pin CPU frequency, do not disable Turbo Boost, do not drop the page cache between iterations, and do not include the auto-sync step that production deployments typically run. They are useful for measuring the *shape* of the cost (does adding indexes increase sync cost? does sharded layout amortize better at 50k documents?) and for comparing two revisions on one machine, less useful for absolute throughput targets.

See [Performance Bench Harness](Performance-Bench-Harness) for the full operator's reference on running these.

## What moves performance

Every knob that has been observed to move LedgerDB's performance is documented on its own page. The summary:

- A resident process instead of one process per call — the Go SDK client, or `ledgerdb serve --stdio` for other languages, keeps the repository handle and decoded objects warm; `serve --index-db` also keeps the sidecar at `main` after every write. See [Performance Tuning Knobs](Performance-Tuning-Knobs).
- `--durability full|ordered|relaxed` — how a write reaches stable storage. `full` (the CLI and `serve` default) flushes the device once per write; `ordered` (the Go SDK default) skips that flush. See [Performance Tuning Knobs](Performance-Tuning-Knobs) and [Performance Write Throughput](Performance-Write-Throughput).
- `init --layout flat|sharded` — Git tree topology, chosen once per repository. Sharded amortizes per-commit tree-rewrite cost as collection cardinality grows. See [Performance Tuning Knobs](Performance-Tuning-Knobs).
- `init --history-mode append|amend` — whether each commit chains or replaces the head, chosen once per repository. `amend` reduces the storage growth rate and the integrity-verify cost at the price of destroying audit history. See [Performance Tuning Knobs](Performance-Tuning-Knobs).
- `--sync` — whether writes auto-fetch before and auto-sync after. Disabling removes the network round-trips from the write hot path. See [Performance Tuning Knobs](Performance-Tuning-Knobs).
- `index watch --batch-commits N` and `--batch-docs N` — SQLite transaction size in history mode (commits) and in state mode (documents). See [Performance Tuning Knobs](Performance-Tuning-Knobs) and [Performance Read And Query](Performance-Read-And-Query).
- `index watch --fast` — relaxed SQLite durability (`synchronous=NORMAL`). See [Performance Read And Query](Performance-Read-And-Query).
- `index watch --mode state|history` — whether to apply via the materialized state tree or via the full history. See [Performance Read And Query](Performance-Read-And-Query).
- `--sign` / `--sign-key` — commit signing. Each signed commit pays the signing backend's per-commit cost. See [Performance Write Throughput](Performance-Write-Throughput) and the signing-cost table on [Performance Tuning Knobs](Performance-Tuning-Knobs).
- Collection indexes declared via `ledgerdb collection apply --indexes` — each declared index adds per-PUT/PATCH cost to the sidecar's apply path. See [Performance Read And Query](Performance-Read-And-Query).
- `maintenance snapshot` — bounds the patches a read replays when it has to rebuild a document from its stream. See [Performance Tuning Knobs](Performance-Tuning-Knobs).
- CAS retry budget — compile-time constants at `internal/infra/gitrepo/tx_store.go:31-32`. See [Performance Write Throughput](Performance-Write-Throughput).

## What this section deliberately does not claim

LedgerDB does not publish absolute throughput numbers in this wiki. The reason is honesty rather than reticence: the bench harness emits per-iteration timings, and converting to "X writes per second on Y hardware" requires a stable hardware reference and a tuning posture that the project does not maintain. What the project does publish is per-operation latency and memory, measured with the scale harness or the benchmarks, in the `CHANGELOG.md` entry of the release that changed them and with the machine they were measured on. For example, the v0.3.0 entry reports, on macOS with one CLI process per call, a `doc get` of 12 ms / 19 MiB on a one-month repository and 13 ms / 19 MiB on a one-year one, and a full sidecar rebuild of the one-month repository in 0.8 s / 139 MiB. The signing-cost table on [Performance Tuning Knobs](Performance-Tuning-Knobs) quotes order-of-magnitude per-commit costs from older guidance, labeled with its origin; everything else is left to the reader's own run.

A few claims that are *not* made:

- There is no published p99 latency. The write benchmarks report a median (`p50-ms`) next to the mean, and the scale harness reports p50, p95 and the maximum over at most 200 samples per operation (a single run for each index sync).
- There is no published replica catch-up rate. `BenchmarkIndexSync/full` measures a full build of a 1,000-document sidecar and the scale harness a full rebuild of its generated repository; converting either to "commits per second of catch-up" depends on the size and shape of each commit and on the index mode.
- There is no published memory-under-load number for long-lived processes. The benches report `B/op` and `allocs/op` per iteration, and resident memory only for one-shot CLI processes (`peak-rss-B/op`, and the scale harness's `max_rss_mb`).
- There is no model of cold-start cost; it is measured instead. `BenchmarkCLIDocGet` and `BenchmarkCLIDocPut` include process start, and the v0.3.1 entry records a one-shot `doc get` going from 8.54 to 7.65 ms (M1 Max, 400 interleaved runs).

Epic [#8](https://github.com/osvaldoandrade/ledgerdb/issues/8) ("Performance, Benchmarks & Tuning") remains open for hardware pinning and throughput figures. Meanwhile the scale harness writes its results as JSON (`LEDGERDB_SCALE_OUT`) and runs nightly in CI, and the performance gate compares every pull request with its base on one machine, so regressions are caught without publishing absolute figures. The discipline stays the same: publish methodology, and quote a figure only with the version and machine it was measured on.

## Mental model

The shortest mental model is three layers. The bottom layer is the Git object store — content-addressed blobs in packfiles (`internal/infra/gitrepo/`). Each write adds one small pack, compaction merges small packs geometrically, and `maintenance run` delta-compresses history. Packed objects are read by LedgerDB's own pack reader (`internal/infra/packread`), which binary searches the pack indexes on disk; loose objects and everything else go through `go-git`. Reads and writes at this layer are bounded by disk I/O and the Git pack-delta machinery. The middle layer is the LedgerDB tx model — every domain operation is encoded as a `domain.Transaction`, written as a blob, and referenced from a commit. This layer adds canonicalization, encoding, and the CAS loop. The top layer is the SQLite sidecar — kept up to date by `ledgerdb index sync`, `index watch` or `serve --index-db`, queried with SQL through the Go SDK or any SQLite client (`ledgerdb query explain` shows the plan), and the only source of efficient filter/aggregate access.

Performance work in LedgerDB is almost always work in one of those three layers in isolation. Writes are slow → look at the Git layer, the durability level and the CAS retry rate. Queries are slow → look at the SQLite layer and the index declarations. Catch-up is slow → look at the cross-layer cost (state diff or commit walk, plus tx decode, plus SQLite apply). The bench files map cleanly to each: `writes_test.go` exercises layers one and two, `reads_test.go` exercises layer one, `cli_test.go` adds process start on top of both, `sync_test.go` exercises all three together.

## See also

- [Performance Write Throughput](Performance-Write-Throughput)
- [Performance Read And Query](Performance-Read-And-Query)
- [Performance Tuning Knobs](Performance-Tuning-Knobs)
- [Performance Bench Harness](Performance-Bench-Harness)
- [Observability Metrics](Observability-Metrics)
- `bench/` — the Go benchmark harness this section describes.
- `internal/infra/gitrepo/tx_store.go` — the CAS retry loop and the compile-time retry budget.
