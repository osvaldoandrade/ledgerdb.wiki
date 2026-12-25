# Performance: Bench Harness

The bench harness lives under `bench/` and is a set of Go testing-package benchmarks that drive the public SDK (`pkg/ledgerdbsdk`), the `ledgerdb` binary and `ledgerdb serve --stdio` end-to-end against real repositories: a fresh one in `b.TempDir()` for writes, a corpus seeded once per process for reads. The same benchmarks run on every pull request in the performance gate, and `bench/scale` holds a separate scale harness. This page is the operator's reference for what each bench measures, how to run it, how to read the output, and what variance to expect.

The point of running these is to understand the *shape* of the cost on your hardware — how does write cost change with layout? what does sidecar catch-up cost per document? — or to compare two revisions on one machine, rather than to reproduce an absolute throughput number. The harness does not pin CPU frequency, drop page cache between iterations, or include auto-sync round-trips, so absolute figures are not comparable across hosts.

## What this page covers

- The six bench files under `bench/` and what each one exercises, plus the scale harness in `bench/scale`.
- The complementary benches in other packages: the CAS retry layer, the store's durable write path, the pack reader, and reads that rebuild a document from its stream.
- How to run each bench with `go test -bench`.
- How to interpret the `ns/op`, `B/op`, `allocs/op`, and custom-metric output (`p50-ms`, `peak-rss-B/op`, `cas_retries`).
- Variance sources and the recommendation to take medians across runs.
- The performance gate that compares every pull request with its base.
- Where pprof captures go if you wire them in.

## What this page does not cover

- A leaderboard of absolute throughput numbers. See [Performance Overview](Performance-Overview) for why this section publishes methodology rather than figures.
- The full Go testing-package documentation. Familiarity with `go test -bench=.`, `-benchtime`, and `-count` is assumed.
- Production load testing. The benchmarks measure per-operation cost, and the scale harness replays a measured workload's write profile one operation at a time; load testing concurrent clients, with the auto-sync round-trips, needs a separate harness.

## The bench files

### `bench/bench_test.go` — the harness

No `Benchmark*` functions of its own. It provides:

- `setupRepo` (line 137), which initializes a fresh repo in `b.TempDir()` with a given `StreamLayout`, `HistoryMode` and durability and returns an SDK client on it, without opening the sidecar. The client is closed via `b.Cleanup`.
- `sharedRepo` (line 88), which seeds a read-only repository of N documents (append mode, `relaxed` durability) once per process and reuses it across benchmark calls. With `LEDGERDB_BENCH_FIXTURES=<dir>` the repository outlives the process (a `.ready` marker records a complete seed), which is how the gate seeds it once for all its rounds.
- `newClient` (line 162), with `AutoSync` disabled because the bench repos have no remote configured (line 166), and `AutoWatch` disabled because the benches drive `SyncIndex` explicitly.
- The `latency` recorder (lines 211-240), which times each operation and reports the median as `p50-ms`.

The SDK write benches and the snapshot bench call `setupRepo`; the read benches, the CLI read benches and `BenchmarkIndexSync/full` use `sharedRepo`. The setup stays outside the measurement window: it runs before `b.ResetTimer()` in the write and read benches, and inside a `b.StopTimer()` / `b.StartTimer()` boundary in the snapshot and sync benches.

### `bench/writes_test.go` — write throughput

Six entry points. Four run both `append` and `amend` history modes as sub-benchmarks:

```go
func BenchmarkPutFlat(b *testing.B)    { benchPut(b, ledgerdbsdk.StreamLayoutFlat) }
func BenchmarkPutSharded(b *testing.B) { benchPut(b, ledgerdbsdk.StreamLayoutSharded) }
func BenchmarkPatchFlat(b *testing.B)    { benchPatch(b, ledgerdbsdk.StreamLayoutFlat) }
func BenchmarkPatchSharded(b *testing.B) { benchPatch(b, ledgerdbsdk.StreamLayoutSharded) }
```

`benchPut` writes a fresh document per iteration. `benchPatch` seeds one document and patches it repeatedly. Both measure the full local write path: encode, tree update, commit, pack, CAS (uncontested in this single-goroutine bench), with `relaxed` durability, so without device flushes. The other two write to a sharded, append-mode repository: `BenchmarkPutLarge` puts 256 KiB documents (and reports `MB/s`), and `BenchmarkPutDurable` writes with the SDK default durability, `ordered`. All six report `p50-ms`, the median latency of their writes.

Detailed coverage: [Performance Write Throughput](Performance-Write-Throughput).

### `bench/reads_test.go` — direct-read throughput

Two entry points:

```go
func BenchmarkGetFlat(b *testing.B)    { benchGet(b, ledgerdbsdk.StreamLayoutFlat) }
func BenchmarkGetSharded(b *testing.B) { benchGet(b, ledgerdbsdk.StreamLayoutSharded) }
```

Reads from a shared corpus of `BENCH_READ_CORPUS` documents (default 1,000, overridable via env var at `bench/reads_test.go:16`), seeded once per process, through one long-lived client whose repository handle is already open; the keys follow a fixed pseudo-random order. Measures the cost of a warm `Client.Get`: tree walk to the document's `state/` entry, two blob reads, tx decode.

Detailed coverage: [Performance Read And Query](Performance-Read-And-Query).

### `bench/cli_test.go` — one-shot CLI processes and `serve`

Three entry points:

```go
func BenchmarkCLIDocGet(b *testing.B)
func BenchmarkCLIDocPut(b *testing.B)
func BenchmarkServeDocGet(b *testing.B)
```

`BenchmarkCLIDocGet` and `BenchmarkCLIDocPut` run the `ledgerdb` binary once per operation, the way most clients call LedgerDB, so they include process start, opening the repository and printing JSON. `doc get` reads the shared sharded corpus; `doc put` writes into a fresh repository with `--durability relaxed` and also reports `p50-ms`. Both report the peak resident memory of those processes as `peak-rss-B/op` (`rss_unix_test.go`; 0 on platforms that do not report it). `BenchmarkServeDocGet` sends `doc get` requests to one resident `ledgerdb serve --stdio` process on the same corpus, and skips itself when the binary has no `serve`. `LEDGERDB_BENCH_BIN` selects the binary; without it, the benchmarks build `./cmd/ledgerdb` once per test process.

### `bench/snapshot_test.go` — snapshot compaction

One entry point:

```go
func BenchmarkSnapshotCompaction(b *testing.B)
```

Runs as three sub-benchmarks at chain depths of 5, 50, and 500. Each iteration:

1. Stops the timer.
2. Builds a fresh flat, append-mode repo with `relaxed` durability, seeds one document, patches it `depth` times.
3. Starts the timer.
4. Runs `SnapshotService.Snapshot` (`internal/app/maintenance`) with threshold 1, which appends one MERGE snapshot of the document to its stream; the chain itself stays.

It also reports `p50-ms`. Uses the in-module `internal/app/maintenance` service directly because the SDK does not yet expose a `Snapshot` method (`TODO(#27)`, see `bench/snapshot_test.go:31`).

### `bench/sync_test.go` — sidecar catch-up

One entry point with two sub-benchmarks:

```go
func BenchmarkIndexSync(b *testing.B) // sub-benchmarks: full, incremental
```

`full` opens a new, empty sidecar on the shared 1,000-document sharded repository (`indexCorpusSize` at line 14) and times one `SyncIndex` that indexes all of it, in state mode with `Fast: true`. The reported `ns/op` is therefore the cost of indexing 1,000 documents, not one — divide by 1,000 to get per-document cost. `incremental` seeds 100 documents and syncs them, then times one `SyncIndex` after each new write: the steady state of a sidecar that follows its repository.

Detailed coverage: [Performance Read And Query](Performance-Read-And-Query).

### `internal/infra/gitrepo/tx_store_bench_test.go` — backoff schedule

Two micro-benches:

```go
func BenchmarkFixedBackoffSchedule(b *testing.B)
func BenchmarkJitteredBackoffSchedule(b *testing.B)
```

Measure the cumulative wait across all CAS attempts under the fixed and jittered schedules. Both report custom metrics (`worst_us` and `sample_us` respectively) via `b.ReportMetric`. They sum the four sleeps between a write's five attempts, so the fixed schedule reports the real bound of 375 ms, and `TestCASWaitIsBounded` in the same file fails when the number of attempts or that bound changes. Useful for understanding the retry-budget bound, not for measuring throughput.

### `internal/infra/gitrepo/tx_store_concurrency_test.go` — CAS contention

```go
func BenchmarkCASContention(b *testing.B)
func TestCASRetryDistribution_Ramp(t *testing.T)
```

The benchmark drives `PutTx` against a shared "hot" stream via `b.RunParallel`, with the `casRetryHook` installed to count retries and the per-process repository cache disabled (`simulateIndependentProcesses`), so that its goroutines race like separate processes. Reports `ns/op` plus a custom `cas_retries` metric.

The test (not a benchmark, but operationally informative) walks a ramp of 1, 4, 16, 32, 64 concurrent writers across two scenarios — each writer to its own document and all writers to a shared hot document — and logs a per-attempt histogram. Run with `go test -v` to see the histogram in the test output.

Detailed coverage: [Performance Write Throughput](Performance-Write-Throughput).

### Other packages

The performance gate also runs benchmarks that live next to the code they measure:

- `BenchmarkRehydrate` (`internal/app/chain`), `BenchmarkGetFallback` (`internal/app/doc`) and `BenchmarkGetFallbackGit` (`internal/infra/gitrepo`): reading a document that has to be rebuilt from its stream, 1,000 patches without and with a snapshot at patch 990.
- `BenchmarkPutTxDurability` (`internal/infra/gitrepo/durability_test.go`): one document put through the store per op, at each durability level and payload size.
- `BenchmarkReaderObject` (`internal/infra/packread`): random object reads through LedgerDB's pack reader, from one pack and from 32.

### `bench/scale` — the scale harness

The scale harness only builds with the `scale` build tag. `TestScale` (`bench/scale/scale_test.go`) generates a repository with the write profile measured on a production team workspace (about 1,065 commits a day and 16.7 git objects per commit, with hot documents rewritten in full up to 400 times), by streaming commits into `git fast-import`, or reuses one from `LEDGERDB_SCALE_CACHE`. It then measures one-shot CLI `doc get` and `doc put` (latency and peak memory), warm SDK gets and puts (with `ordered` and with `full` durability), resident `serve` reads, and a full and a no-op sidecar sync, and reports the p50, p95 and maximum of each.

- `LEDGERDB_SCALE_PROFILE` picks `smoke` (2 days, the default), `month`, `measured` (16 days at real payload sizes), `year` or `three-years`.
- `LEDGERDB_SCALE_OUT` writes the report as JSON.
- `LEDGERDB_SCALE_BUDGET_<METRIC>_MS` (p95), `LEDGERDB_SCALE_BUDGET_<METRIC>_P50_MS` (median) and `LEDGERDB_SCALE_BUDGET_<METRIC>_RSS_MIB` (peak memory) fail the run when a metric exceeds its budget.

`bench/scale/README.md` lists the metrics and budgets in detail.

## Running the benches

The standard invocations:

```sh
# All benches under bench/, tests skipped, default benchtime (1s per bench).
go test -run '^$' -bench . ./bench

# Reads only, larger corpus (seeded once per process).
BENCH_READ_CORPUS=10000 go test -run '^$' -bench 'BenchmarkGet(Flat|Sharded)$' ./bench

# SDK writes, with the gate's fixed iteration count.
go test -run '^$' -bench 'Benchmark(Put|Patch)(Flat|Sharded)$' -benchtime=200x ./bench

# One-shot CLI processes, against a binary you built.
LEDGERDB_BENCH_BIN=/path/to/ledgerdb go test -run '^$' -bench 'BenchmarkCLIDoc' -benchtime=20x ./bench

# CAS contention with explicit parallelism.
go test -run '^$' -bench=BenchmarkCASContention -benchtime=10s -cpu=8 ./internal/infra/gitrepo

# Backoff micro-benches.
go test -run '^$' -bench=BackoffSchedule -benchtime=1000000x ./internal/infra/gitrepo

# The scale harness, smoke profile (seconds).
go test -tags scale -run TestScale -v ./bench/scale/
```

A few conventions worth knowing:

- `-bench=<pattern>` is a regular expression matched against function names.
- `-run '^$'` skips the package's tests, so only the benchmarks run.
- `-benchtime=Ns` runs each bench for at least N seconds. `-benchtime=Nx` runs each bench exactly N iterations. The latter is the right form for benches whose cost grows with the writes before them (a write gets slower as the repository grows, so the gate pins every write benchmark) and for benches that have expensive setup inside the iteration loop (like the sync and snapshot benches), where you want a fixed number of measured iterations. `bench/gate.conf` lists the benchtime the gate uses for each benchmark.
- `-count=N` repeats each bench N times, which is useful for taking medians.
- `-cpu=N1,N2,...` runs each bench at each `GOMAXPROCS` value, which matters for `b.RunParallel` benches.
- `-v` is informative for benches that emit `t.Logf` or `b.Logf` lines (the CAS ramp test in particular).

## Reading the output

A `go test -run '^$' -bench 'BenchmarkPutFlat$' -benchtime=200x ./bench` run prints lines of this shape (the values depend on the machine, so they are left out here):

```
goos: darwin
goarch: arm64
pkg: github.com/osvaldoandrade/ledgerdb/bench
cpu: Apple M1 Max
BenchmarkPutFlat/append-10    200    <ns> ns/op    <ms> p50-ms    <bytes> B/op    <count> allocs/op
BenchmarkPutFlat/amend-10     200    <ns> ns/op    <ms> p50-ms    <bytes> B/op    <count> allocs/op
PASS
ok      github.com/osvaldoandrade/ledgerdb/bench  <seconds>s
```

Field-by-field:

- `BenchmarkPutFlat/append-10` — bench name, sub-bench, and `GOMAXPROCS` (10).
- `200` — number of iterations (fixed here by `-benchtime=200x`; with a duration, the number completed in the benchtime window).
- `ns/op` — average wall time per iteration in nanoseconds.
- `p50-ms` — median latency of the timed operations, in milliseconds. Every write benchmark and the snapshot benchmark report it, and the performance gate judges it instead of the mean wherever it is present.
- `B/op` — average bytes allocated per iteration (dominated by Git object encoding, tree rewrites and the pack).
- `allocs/op` — average allocation count per iteration.

The CLI benchmarks add `peak-rss-B/op`, the peak resident memory of their CLI processes in bytes, and `BenchmarkPutLarge` adds `MB/s`.

To convert `ns/op` to ops/second: `1e9 / ns_per_op`; a bench at 2,000,000 ns/op does 500 ops/sec single-threaded. Do not multiply by the number of goroutines of one process: its writes are serialized on the repository handle. Separate writer processes contend on the ref instead (see [Performance Write Throughput](Performance-Write-Throughput)).

For the benches that emit custom metrics:

```
BenchmarkCASContention-8    <n>    <ns> ns/op    <retries> cas_retries    <bytes> B/op    <count> allocs/op
```

The `cas_retries` value is the total of lost compare-and-swap attempts across all parallel writers during the bench run. Divide by `b.N` (iterations) to get retries per write, or read it as a raw count to understand whether the contention is dominating the cost. The gate never judges this unit.

The snapshot bench output looks like:

```
BenchmarkSnapshotCompaction/depth=5-10      <n>    <ns> ns/op    <ms> p50-ms    ...
BenchmarkSnapshotCompaction/depth=50-10     <n>    <ns> ns/op    <ms> p50-ms    ...
BenchmarkSnapshotCompaction/depth=500-10    <n>    <ns> ns/op    <ms> p50-ms    ...
```

The depth scales by 10x at each step; the cost scales sub-linearly, because a snapshot writes one transaction and one commit regardless of chain depth. Loading and replaying the chain is the linear component.

## Variance

Variance per iteration is dominated by:

- **Filesystem timing.** Pack writes, device flushes (`BenchmarkPutDurable`, `BenchmarkPutTxDurability`) and SQLite commits are syscall-bound. Background filesystem activity, page-cache state, and SSD garbage collection all introduce variance. On shared CI disks a few writes stall behind write-back, which swings the mean of a write benchmark far more than its median; that is why the write benchmarks report `p50-ms`.
- **Go runtime scheduling.** GC pauses, goroutine scheduling, and OS scheduler decisions add noise on the order of tens of microseconds per iteration.
- **Temperature throttling.** Sustained benches on laptops can trigger thermal throttling, which shows up as throughput degradation late in long runs.

A reasonable discipline is to run any bench at least three times and take the median. The `-count=N` flag does this in one invocation:

```sh
go test -run '^$' -bench 'BenchmarkPut(Flat|Sharded)$' -benchtime=200x -count=5 ./bench
```

The output produces five lines per bench, which you can median manually or pipe through `benchstat` (`go install golang.org/x/perf/cmd/benchstat@latest`) for statistical summaries and across-run deltas.

For benches with significant setup-per-iteration cost (the snapshot and sync benches), a small fixed count such as `-benchtime=10x` (what the gate uses) keeps total wall-clock bounded while still averaging over a few iterations. Repeat the run to get several samples:

```sh
go test -run '^$' -bench 'BenchmarkIndexSync$/^full$' -benchtime=10x -count=5 ./bench | grep ns/op
```

Then median the five lines by hand.

## The performance gate

Every pull request runs the `performance gate` job of `.github/workflows/bench.yml`, a workflow separate from `ci.yml`. The job calls `scripts/bench-gate.sh`, which builds the base and the head of the pull request, each with the Go toolchain named by the `toolchain` line of its own `go.mod`, and runs the benchmarks listed in `bench/gate.conf` on both, in interleaved rounds on one runner (8 by default, at least 6; the side that runs first alternates from round to round). The head's `bench/*.go` files measure the base too whenever they compile against it, so a change to a benchmark cannot pass for a change in performance. `tools/benchgate` then compares the two result sets with benchstat's statistics (medians and Mann-Whitney U tests) and fails the job when:

- a benchmark is confidently worse (one-sided U test, p < 0.05) than the base grown by 10% in time, or by 10% in `B/op`, `allocs/op` or another per-op counter such as `peak-rss-B/op`;
- the geometric mean of the time per operation over all benchmarks grows by more than 5%.

A benchmark's time is its `p50-ms` when it reports one, `sec/op` otherwise. Tail percentiles, throughput units such as `B/s` and `cas_retries` are never judged, and neither is a result with fewer than 6 samples on a side. To accept a slowdown on purpose, a maintainer adds the `perf-regression-accepted` label and re-runs the job: the job reads the labels when it runs, not from the event that started it. Pull requests that change no Go code and no benchmark skip the comparison. A nightly `drift` job runs the same comparison between `main` and the latest release tag, so slowdowns that each stay under the threshold cannot add up unnoticed, and the nightly `scale` job runs the scale harness's `month` profile with latency and memory budgets.

Run the gate locally before opening a pull request:

```sh
scripts/bench-gate.sh origin/main
```

Without a second revision the head is the working tree, uncommitted changes included. `--rounds N`, `--out DIR` (keep the binaries, fixtures and raw results) and `--local-toolchain` (build both sides with the local Go, for offline runs) are the most useful options; `scripts/bench-gate.sh --help` lists them all. The exit status is 0 without a significant regression, 1 with one, and 2 on errors.

## pprof captures

The current bench harness does not include built-in pprof captures. To profile a specific bench, use the standard Go test flags:

```sh
go test -run '^$' -bench=BenchmarkPutSharded -benchtime=5s \
  -cpuprofile=/tmp/cpu.pb.gz \
  -memprofile=/tmp/mem.pb.gz \
  -blockprofile=/tmp/block.pb.gz \
  -mutexprofile=/tmp/mutex.pb.gz \
  ./bench
```

Then read with `go tool pprof`:

```sh
go tool pprof -top -cum /tmp/cpu.pb.gz
go tool pprof -top -cum /tmp/mutex.pb.gz
```

The conventions are the standard Go ones. `-cum` ranks by cumulative samples (function plus everything it called), which is usually what you want for finding bottlenecks. `-flat` ranks by samples in the function itself, which is useful when a single leaf is the suspected hot spot.

A typical CPU profile for `BenchmarkPutSharded` will show time distributed across: protobuf encode (`internal/infra/txv3`), canonical JSON encode (`internal/infra/canonicaljson`), Git object hashing (SHA-1 plus SHA-256 for tx hash), tree rewrites in `go-git`, and zlib compression of the write's pack. The benchmark opens no sidecar and writes with `relaxed` durability, so neither SQLite nor fsync appears; profile `BenchmarkPutDurable` or `BenchmarkIndexSync` for those. No single function should dominate above roughly 20-30%; if one does, that is the next investigation target.

For `BenchmarkCASContention`, a block profile says more than a mutex profile: the benchmark disables the repository cache, so its writers spend their waits in backoff timers (`sleepWithBackoff` in `internal/infra/gitrepo/tx_store.go`) after losing the compare-and-swap, not on a Go mutex. In an application that writes from many goroutines, a mutex profile shows them queueing on the repository handle (`internal/infra/gitrepo/repocache.go`), which serializes the operations of one process on one repository.

## What to do when numbers do not match expectations

The most common diagnostic shape is "my throughput dropped after a code change." The investigation order:

1. Re-run the bench three to five times. Variance is real and a single low number is often noise.
2. Compare the `B/op` and `allocs/op` columns. A regression in allocations is often the precursor to a regression in `ns/op`; finding the new allocation site with a memprofile is usually the next step.
3. Take a CPU profile under the regressed bench. Look for new entries in the top-cum view that were not there before.
4. Take a mutex profile if the regression is concurrency-shaped. New contention almost always shows up as a new top-cum entry.

`scripts/bench-gate.sh <base-ref>` automates the first two steps: it measures both revisions on your machine in interleaved rounds and reports which differences are significant, the way the pull-request gate does.

The most common diagnostic shape for a fresh deployment is "my numbers are lower than the documentation suggests." The most likely cause is hardware, storage first: the durable write paths pay a device flush per write, 5-9 ms on Apple SSDs according to the v0.3.0 `CHANGELOG.md` entry and different on every other device, while the `relaxed` put and patch benches depend more on the CPU. The ratios between benches (Put vs Patch, flat vs sharded, append vs amend) are more stable across hardware than the absolute numbers; if the ratios are preserved, the system is healthy on your hardware.

If `BenchmarkCASContention` reports zero retries even at high `-cpu` values, the bench is not actually contending — most often because `GOMAXPROCS` is too low or because the host is single-threaded. Bump `-cpu=8` or higher explicitly.

## See also

- [Performance Overview](Performance-Overview)
- [Performance Write Throughput](Performance-Write-Throughput)
- [Performance Read And Query](Performance-Read-And-Query)
- [Performance Tuning Knobs](Performance-Tuning-Knobs)
- `bench/bench_test.go` — the harness, `setupRepo` and `sharedRepo`.
- `bench/writes_test.go`, `bench/reads_test.go`, `bench/cli_test.go`, `bench/snapshot_test.go`, `bench/sync_test.go` — the five bench surfaces.
- `bench/gate.conf`, `scripts/bench-gate.sh`, `tools/benchgate` and `.github/workflows/bench.yml` — the performance gate.
- `bench/scale` and its `README.md` — the scale harness.
- `internal/infra/gitrepo/tx_store_bench_test.go` — backoff micro-benches.
- `internal/infra/gitrepo/tx_store_concurrency_test.go` — CAS contention bench and ramp test.
