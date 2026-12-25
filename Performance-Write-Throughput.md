# Performance: Write Throughput

Writes in LedgerDB are the most expensive operation the system performs. Every `put`, `patch`, or `delete` ends in a Git commit on `refs/heads/main`, every commit pays for transaction encoding plus blob writes plus tree updates plus the flushes its durability level asks for plus a compare-and-swap against the ref, and the entire path is serialized by the CAS guard. This page covers what the bench harness measures for that path, the role CAS contention plays in scaling concurrent writers, how `--durability`, `--history-mode amend` and `--sync=false` shift the cost shape, and how to reason about the numbers your own bench run produces.

## What this page covers

- The bench files that exercise the write path: `bench/writes_test.go` (full SDK round-trip), `bench/cli_test.go` (one `ledgerdb doc put` process per write), `BenchmarkPutTxDurability` in `internal/infra/gitrepo/durability_test.go` (the store's write path at each durability level), and `internal/infra/gitrepo/tx_store_bench_test.go` plus `tx_store_concurrency_test.go` (the CAS retry layer).
- What each benchmark actually measures, step-by-step.
- How layout (`flat` vs `sharded`) and history mode (`append` vs `amend`) move per-iteration cost.
- The mechanics of CAS contention: when it appears, how the retry schedule absorbs it, and when it surfaces as `ErrHeadChanged` to the caller.
- The effect of `--sync` (auto-sync) on the write hot path.
- Why this page does not publish absolute throughput numbers.

## What this page does not cover

- Auto-fetch latency. The benches disable `AutoSync` because the repos have no remote (`bench/bench_test.go:166`); the cost of the fetch before a write is real but workload-dependent and not exercised here.
- Signing cost. The benches do not sign. See [Performance Tuning Knobs](Performance-Tuning-Knobs) for the cost-by-backend table and where its figures come from.
- Network sync latency. Auto-sync runs only when `--sync` is enabled and a remote is configured; the benches have neither.

## `bench/writes_test.go`

The file declares six `Benchmark*` entry points. Four of them wrap two parameterized helpers:

```go
func BenchmarkPutFlat(b *testing.B)    { benchPut(b, ledgerdbsdk.StreamLayoutFlat) }
func BenchmarkPutSharded(b *testing.B) { benchPut(b, ledgerdbsdk.StreamLayoutSharded) }

func BenchmarkPatchFlat(b *testing.B)    { benchPatch(b, ledgerdbsdk.StreamLayoutFlat) }
func BenchmarkPatchSharded(b *testing.B) { benchPatch(b, ledgerdbsdk.StreamLayoutSharded) }
```

(`bench/writes_test.go:110-114`)

Each helper iterates over both history modes (`append` and `amend`) and runs the inner loop as a Go sub-benchmark. So these four entry points produce eight measured combinations: layout × history-mode × {Put, Patch}. The other two write to a sharded, append-mode repository: `BenchmarkPutLarge` puts 256 KiB documents, and `BenchmarkPutDurable` writes with the SDK's default durability (`ordered`), so that an extra flush per write still shows.

The Put loop is straightforward (`writes_test.go:56-67`):

```go
lat := newLatency(b.N)
b.ReportAllocs()
b.ResetTimer()
for i := 0; i < b.N; i++ {
    lat.time(func() {
        if _, err := client.Put(ctx, benchCollection, keys[i], payloads[i]); err != nil {
            b.Fatalf("put: %v", err)
        }
    })
}
b.StopTimer()
lat.report(b)
```

Each iteration creates a new document (`doc-00000`, `doc-00001`, …; keys and payloads are built before the timer starts) and writes a fresh snapshot (`{"i":N,"name":"bench","tags":["a","b"]}`). `lat` records the duration of every put, so the benchmark reports the median (`p50-ms`) next to the mean: on shared CI disks a few writes stall behind write-back, which swings the mean but barely moves the median. Because the document IDs are distinct per iteration, there is no CAS contention with prior iterations (the parent-hash check for each doc is trivially satisfied on first write), but every iteration still races against itself through the single `refs/heads/main` ref — though sequentially within one goroutine, so the race never materializes. The bench measures the uncontested write cost end-to-end.

The Patch loop seeds one document and patches it repeatedly (`writes_test.go:85-103`):

```go
const docID = "patch-target"
if _, err := client.Put(ctx, benchCollection, docID, samplePayload(0)); err != nil {
    b.Fatalf("seed put: %v", err)
}
ops := make([][]byte, b.N)
for i := range ops {
    ops[i] = patchOps(i + 1)
}

lat := newLatency(b.N)
b.ReportAllocs()
b.ResetTimer()
for i := 0; i < b.N; i++ {
    lat.time(func() {
        if _, err := client.Patch(ctx, benchCollection, docID, ops[i]); err != nil {
            b.Fatalf("patch: %v", err)
        }
    })
}
```

The seed Put is excluded from the measurement window via `b.ResetTimer()`. Each measured iteration applies a JSON Patch replacing the `i` field. The patch path is more expensive than the put path because the SDK must load the current document (from its `state/` snapshot) before applying the patch, and then writes both the PATCH transaction to the stream and a full MERGE snapshot of the patched document to `state/` — see `internal/app/doc/patch_service.go`. The bench captures both paths so the delta is measurable.

The SDK client is constructed with `AutoSync: false` and `AutoWatch: false` (`bench_test.go:162-176`), which means: no fetch before the write, no auto-sync after, and no background index watch running. The bench measures the local write path only. A production deployment with `--sync` enabled adds network round-trips on every write; the bench does not measure that.

The put and patch benchmarks also write with `relaxed` durability. They time the CPU work of a write (canonical JSON, encoding, hashing, tree edits, the pack) without device flushes, whose latency on shared CI disks would hide small regressions. `BenchmarkPutDurable` keeps the SDK default, and `BenchmarkPutTxDurability` (`internal/infra/gitrepo/durability_test.go`) times the store's write path at each durability level and payload size. `BenchmarkCLIDocPut` (`bench/cli_test.go`) runs one `ledgerdb doc put` process per write, with `--durability relaxed`, and reports the peak resident memory of those processes as well as `p50-ms`.

## What each iteration pays for

A single `client.Put` iteration in the bench walks roughly this sequence:

1. **Canonicalize the payload.** `internal/infra/canonicaljson` normalizes the JSON byte representation so that semantically equal documents hash identically. Cost: bounded by document size, typically microseconds for a small JSON object.
2. **Encode the transaction.** `internal/infra/txv3.Encoder` produces the protobuf representation of the `domain.Transaction`. Cost: again microseconds.
3. **Compute the tx hash.** `internal/infra/hash.SHA256` over the encoded bytes.
4. **Stage the blobs.** The transaction blob, the stream's `HEAD` pointer and the `state/` entry (the same blob as the transaction for puts and deletes, a MERGE snapshot of the whole document for patches) are staged in memory, with the trees and the commit that follow. Nothing reaches the object store before step 7.
5. **Walk and update the trees.** The document's stream lives at `documents/<collection>/DOC_<hash>/` in the `flat` layout and at `documents/<collection>/<aa>/<bb>/DOC_<hash>/` in the `sharded` one, where `<hash>` is the SHA-256 of `<collection>/<doc-id>` and `aa`, `bb` are its first two byte pairs; the `state/` entry mirrors that path under `state/`. Every tree on the path to a changed entry is rewritten once as a new tree object: 13 trees per put in the sharded layout, 9 in the flat one.
6. **Write the commit.** Includes the new root tree, the parent commit hash, the author/committer metadata, and a synthesized message containing the `tx_id`.
7. **Publish and move `refs/heads/main`.** `tx_store.go:189` enters the retry loop. Each attempt takes the ref lock (`main.lock`, with the new value written into it) and checks that main has not moved, publishes every staged object as one pack (`objects/pack/pack-<sha1>.{pack,idx}`), then renames the lock over the ref. With `full` durability that costs 4 writeouts, one write barrier and one device flush per write; `ordered` keeps the barrier and skips the device flush; `relaxed` flushes nothing. On conflict the attempt publishes nothing, and the loop sleeps the jittered backoff and retries.

The bench measures the wall-clock cost of all seven steps per iteration, without device flushes. The dominant step varies: for `flat` layouts on small collections, steps 1-4 dominate (the trees are small, encoding and hashing are most of the work); for `flat` layouts on large collections, step 5 grows with the size of the collection's trees, while the `sharded` layout keeps every rewritten tree small; with `full` durability, the device flush in step 7 is usually the largest single cost (5-9 ms per write on Apple SSDs, per the v0.3.0 `CHANGELOG.md` entry); for any write under contention, step 7 dominates.

A write can also start pack compaction once 24 packs smaller than 256 MiB have accumulated: inline in a one-shot CLI call, on a background goroutine in the Go SDK and `serve`. Compaction runs after the ref has moved, so it never fails or delays the write itself, but a one-shot CLI process that runs it exits later.

## Layout and history mode

Sharded layouts cost more per write on a fresh repository because they materialize more tree objects: 13 per put instead of 9. The per-write cost is bounded (each level rewrites a small tree), but it is measurably higher than the flat path on the first few writes. The crossover comes from collection cardinality, not per-write cost: at low document counts the flat trees are cheap to rewrite because they have few entries; at high document counts the flat collection trees (one under `documents/`, one under `state/`) become large tree objects that are rewritten on every commit, and the per-write cost balloons. The empirical guidance ("use flat below 10k docs, sharded above" — see [Performance Tuning Knobs](Performance-Tuning-Knobs)) captures the crossover. The benches start from an empty repository and write at most a few thousand documents, so they show the per-write difference at small scale, not the crossover itself.

History mode flips a different lever. `append` mode (`internal/domain/config.go:42`) creates a new commit for every write that references its parent, building a chain. `amend` mode replaces the head: each write creates a commit without a parent and keeps a single transaction per stream (`tx/current.txpb`), so only the latest state is reachable from `refs/heads/main`. The amend path saves on storage growth (older commits become unreachable, and `maintenance run` prunes them once they are past the two-week grace period) and reduces `git log` walking cost for downstream consumers, but it does the same amount of object-store work per write — the savings show up in the long-tail maintenance cost and the integrity-verify cost (`integrity verify` checks each document stream's transaction chain: one transaction per stream in amend mode, every transaction ever written in append mode), not in the per-iteration bench number.

The bench prints both modes' numbers as sub-benchmarks so the operator can compare directly. The expectation is that `append` and `amend` are within a few percent of each other on per-write cost; the divergence is in the steady-state storage profile, not the per-write hot path.

## CAS contention

The CAS layer is the part of the write path that does not scale linearly with writers. The retry policy is two compile-time constants in `internal/infra/gitrepo/tx_store.go:31-32`:

```go
casMaxRetries  = 5
casBackoffBase = 25 * time.Millisecond
```

`casMaxRetries` counts attempts: a write tries at most five times. Before retry *k* (from 0) it sleeps a random delay below 25 ms × 2^k (full jitter, `jitteredBackoff` at `tx_store.go:462-468`), so there are four sleeps of at most 25, 50, 100 and 200 ms. The worst-case cumulative wait is just under 375 ms; the average is roughly half of that. After the fifth lost attempt, the loser surfaces `domain.ErrHeadChanged`, wrapping go-git's `storage.ErrReferenceHasChanged`, to the caller (`tx_store.go:207-211`); the CLI reports it as exit code 4, `kind: conflict`, `retryable: true`.

Only separate processes race this way. Inside one process, every local operation on a repository holds the mutex of its cached repository handle (`internal/infra/gitrepo/repocache.go`), so the writes of one Go SDK client or one `serve` process are serialized and never retry. The tests and benchmarks below disable that cache (`simulateIndependentProcesses`) so that their goroutines race like separate processes.

Two benches exercise this layer directly.

`BenchmarkFixedBackoffSchedule` and `BenchmarkJitteredBackoffSchedule` in `internal/infra/gitrepo/tx_store_bench_test.go` measure the wait pattern in isolation, without surrounding Git operations. Both sum the four sleeps between a write's five attempts, so the fixed schedule reports 375 ms (25 + 50 + 100 + 200); the jittered schedule averages to roughly half of that. They report `worst_us` / `sample_us` as `b.ReportMetric` values. `TestCASWaitIsBounded` in the same file fails when the number of attempts or that 375 ms bound changes. These benches are useful for understanding the bound, not for measuring throughput.

`BenchmarkCASContention` in `internal/infra/gitrepo/tx_store_concurrency_test.go:352-410` is the one that matters operationally. It uses `b.RunParallel` to drive concurrent writers against a single shared `doc_id`, with the repository cache disabled and a `cascadeRetryCounter` recording every lost CAS attempt:

```go
b.RunParallel(func(pb *testing.PB) {
    id := writerSeq.Add(1)
    j := int64(0)
    for pb.Next() {
        // ... build and PutTx a patch against the hot doc ...
        if errors.Is(err, domain.ErrHeadChanged) {
            // refresh head and continue
        }
    }
})
b.ReportMetric(float64(counter.total()), "cas_retries")
```

The reported `cas_retries` metric is the number of lost compare-and-swap attempts, summed across all writers (the hook also fires for a fifth attempt that gives up instead of backing off). A run with `-benchtime=10s -cpu=8` typically shows tens to thousands of retries depending on the host's scheduling; the throughput in `ns/op` reflects the effective write cost *after* losers backed off and retried. The performance gate never judges `cas_retries`.

The complementary test `TestCASRetryDistribution_Ramp` (`tx_store_concurrency_test.go:140-347`) walks a ramp of 1, 4, 16, 32, 64 concurrent writers, with `relaxed` durability and the repository cache disabled, across two scenarios — each writer to its own document (low contention on the parent-hash check, high contention on the ref) and all writers to a shared "hot" document (high contention on the parent-hash check, which short-circuits before the CAS loop runs). The test logs a per-attempt histogram so the operator can see how the retry distribution shifts as concurrency grows. With one writer the retry count is zero on both scenarios (asserted); with sixteen or more writers at least one retry appears on at least one path (asserted).

The operational takeaways:

- A single-writer workload is uncontended. CAS retries are irrelevant. So is a single writer process with many goroutines: its writes are serialized before they reach the ref.
- Concurrent writer processes against disjoint documents pay ref contention only. The retry budget absorbs occasional collisions; under sustained contention, surfacing `ErrHeadChanged` (exit code 4, `retryable: true`) to the application is normal and the application should retry at its own layer.
- Concurrent writers against the same document fail fast: the parent-hash check rejects most attempts before the CAS loop runs, and the application sees `ErrHeadChanged` quickly. This is correct — two writers cannot both legitimately produce a patch from the same parent state.
- Raising `casMaxRetries` to 10 (a compile-time change) increases the contention budget at the cost of longer worst-case latency: nine sleeps, up to about 12.8 s in total. The guidance on [Performance Tuning Knobs](Performance-Tuning-Knobs) is that a retry count of 10 with the same base delay absorbs realistic ingestion bursts.

## `--sync=false` and the write hot path

The root command's persistent `--sync` flag (`internal/cli/root.go:76`, default from `LEDGERDB_AUTO_SYNC` at `root.go:38`) controls whether each write auto-fetches before and auto-syncs after. With `--sync=true` (the default), every write command (`doc put`, `patch`, `delete` and `revert`, and also `collection apply`, `migrate apply` and `maintenance snapshot`) on a repo with a configured remote does:

1. A safe fetch: it updates `refs/remotes/origin/main` and fast-forwards local `main` only when that cannot discard local commits.
2. The full local write path above.
3. The `ledgerdb sync` integration: a plain push first; when origin moved in the meantime, a fetch, a replay of the local commits on top of origin's main, and a push. A conflict exits with code 4 and leaves the write committed locally, preserved under `refs/ledgerdb/conflicts/<timestamp>`.

The fetch and push add network round-trips, and a replay adds a few more. For a workstation against a local-network remote, that is single-digit-to-tens of milliseconds per round-trip. For a remote across the public internet, it can be hundreds of milliseconds. A repo without an origin skips both steps.

Disabling auto-sync (`--sync=false` or `LEDGERDB_AUTO_SYNC=false`) removes those round-trips and turns each write into a local-only operation. The cost shape collapses to what the benches measure. The tradeoff is that the local repo can diverge from the remote between explicit `ledgerdb sync` runs (a plain `ledgerdb push` is rejected once origin has moved), which is fine for ingestion patterns that batch writes and sync periodically and problematic for patterns that expect every write to be immediately visible cluster-wide.

The bench harness sets `AutoSync: false` unconditionally because the temp-dir repos have no remote (`bench/bench_test.go:166`). To measure the auto-sync overhead, the operator needs to configure a remote (loopback or otherwise) and re-run with `AutoSync: true`. The bench files do not currently parameterize this.

## How `--history-mode amend` changes the picture

In `append` mode, every write extends the commit chain. The local Git history grows linearly with write count, the `git log` walking cost grows linearly, and the maintenance (repack) budget grows accordingly.

In `amend` mode, every write replaces the head commit with one that has no parent. The chain stays one commit deep, the old commits become unreachable from `refs/heads/main`, and `maintenance run` (or `maintenance gc`) prunes them once they are older than the two-week grace period. The per-write *bench* cost is comparable to append; the savings appear in:

- `git log` walking cost on downstream consumers (constant rather than linear).
- Storage growth (bounded by the current document set, plus two weeks of unreachable commits, rather than the full history).
- Integrity verify cost (each stream holds one transaction — append-mode verify reads every transaction ever written, amend-mode verify one per document).
- Catching up a sidecar that is far behind in history mode (the sync re-reads the head commit's tree, one transaction per document, instead of every commit since; in state mode, the default, the sync applies the state-tree diff in either history mode).

The cost is that the audit trail is destroyed. For regulated workloads this is unacceptable; for cache-like or scratchpad data it is the right tradeoff. The setting is repository-wide: it is chosen with `ledgerdb init --history-mode amend` and recorded in the manifest, `db.yaml` (`internal/domain/manifest.go:12`).

## Why this page does not publish absolute numbers

The benches print `ns/op`, `p50-ms`, `B/op`, and `allocs/op` per iteration. Converting to "X writes per second" requires accounting for the cost of the bench harness itself (the temp-dir setup, the SDK client lifecycle) and for concurrency: more goroutines in one process do not add write throughput, because their writes are serialized. The harness is not tuned for that — `setupRepo` runs inside each benchmark invocation, the temp-dir is on whatever filesystem `b.TempDir()` resolves to, and there is no pinned-CPU or fixed-frequency posture. The performance gate uses the benches the other way round: it compares a pull request with its base on one machine and fails on relative slowdowns.

Where concrete numbers exist, this page cites them with their version: the v0.3.0 `CHANGELOG.md` entry measured, on macOS in a long-lived Go process, 3.5 ms per put with `ordered` durability and 12.5 ms with `full`. The signing-cost table under [Performance Tuning Knobs](Performance-Tuning-Knobs) is older guidance and is labeled with its origin there. Everything else is "run the bench on your hardware."

The path to published throughput numbers is Epic [#8](https://github.com/osvaldoandrade/ledgerdb/issues/8), which is still open. Until it lands, the bench harness is reproducible methodology, not a leaderboard.

## See also

- [Performance Overview](Performance-Overview)
- [Performance Read And Query](Performance-Read-And-Query)
- [Performance Tuning Knobs](Performance-Tuning-Knobs)
- [Performance Bench Harness](Performance-Bench-Harness)
- [Observability Metrics](Observability-Metrics) — `index watch` exports a `ledgerdb_cas_retries_observed_total` counter, but writers do not report to the watcher: it is deprecated, always 0, and removed in v0.5.0. Count the write failures with exit code 4 and `retryable: true` in the application instead.
- `bench/writes_test.go` — the end-to-end write bench.
- `bench/cli_test.go` — `BenchmarkCLIDocPut`, one CLI process per write.
- `internal/infra/gitrepo/durability_test.go` — `BenchmarkPutTxDurability`, the store's write path at each durability level.
- `internal/infra/gitrepo/tx_store.go` — the CAS loop and the retry budget.
- `internal/infra/gitrepo/tx_store_bench_test.go` — backoff schedule micro-benches.
- `internal/infra/gitrepo/tx_store_concurrency_test.go` — the CAS retry ramp test and `BenchmarkCASContention`.
- [Performance Tuning Knobs](Performance-Tuning-Knobs) — signing-cost table and CAS retry mitigations.
