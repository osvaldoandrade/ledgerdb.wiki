# Performance: Reads and Query

Reads in LedgerDB split cleanly into two paths. The first is a direct blob read from the Git object store — what `ledgerdb doc get` and the SDK's `Client.Get` do. The second is a query through the SQLite sidecar, kept up to date by `ledgerdb index sync`, `index watch` or `serve --index-db` — what the SDK's `Client.Query` and any SQLite client do, and what `ledgerdb query explain` plans. They have different cost models, different scaling shapes, and different freshness semantics. This page covers both, the bench that exercises the direct-read path, the cost of building and maintaining the sidecar that the query path depends on, and the tradeoffs between point lookups and scans.

## What this page covers

- The direct-read path: what `Client.Get` does, what `bench/reads_test.go` and `bench/cli_test.go` measure, and how layout affects the cost.
- The sidecar-query path: when the sidecar wins over direct reads, and what it costs to keep up to date.
- The catch-up cost of bringing a fresh sidecar online from a populated repository, and what `bench/sync_test.go` measures.
- The role of declared indexes: more indexes means more apply-time work in the sync and faster query-time access.
- The `--fast` and `--mode` flags on `index sync` and `index watch` and how each shifts the catch-up shape.

## What this page does not cover

- Query language semantics. The SQL surface of the sidecar is documented in [Indexing](Concepts-Indexing).
- Watcher operability beyond performance — error handling, audit log, metrics. See [Observability Overview](Observability-Overview) and the per-pillar pages.
- Concurrent reader scaling. The benches are single-goroutine; multi-reader behavior is bounded by SQLite's WAL mode (readers do not block a sync, and a sync does not block readers) and by the repository handle, which serializes the reads and writes of one process on one repository. Neither is exercised by the current harness.

## Direct reads: `Client.Get`

The SDK's `Get` resolves a document by collection and ID directly from the Git object store, with no sidecar dependency (`pkg/ledgerdbsdk/doc.go:63-76`, which calls `internal/app/doc/get_service.go`). The path:

1. Locate the document's `state/` entry. For `flat` layout it lives at `state/<collection>/DOC_<hash>/`; for `sharded` at `state/<collection>/<aa>/<bb>/DOC_<hash>/`, where `<hash>` is the SHA-256 of `<collection>/<doc-id>`. The lookup walks the Git tree starting from the head commit.
2. Read the entry's `HEAD` blob, which names `tx/current.txpb`, and that transaction blob.
3. Decode the transaction with `internal/infra/txv3`.
4. If it is a snapshot (a `PUT`, or the `MERGE` snapshot that every patch writes to `state/`), the payload is the document; a `DELETE` reports the document as deleted (not found, exit code 3 in the CLI). Only when the entry is missing or holds no snapshot does the read fall back to the document's stream under `documents/`: it loads, lazily, the transactions after the newest snapshot and replays their patches.

The cost is bounded by the depth of the tree walk plus two blob reads and one decode, however many times the document was patched. The tree walk is constant-ish (sharded adds two levels to flat). Patch-chain depth matters only on the fallback path: there, a document patched N times since its newest snapshot costs N+1 decodes plus N JSON Patch applications, which is what `maintenance snapshot` bounds (see [Performance Tuning Knobs](Performance-Tuning-Knobs)). In a one-shot CLI process, starting the process and opening the repository dominate; a resident process keeps the repository handle, the pack files and decoded objects warm.

The bench:

```go
// benchGet times warm SDK reads: one long-lived client whose repository
// handle and pack indexes are already open.
func benchGet(b *testing.B, layout ledgerdbsdk.StreamLayout) {
    repo := sharedRepo(b, layout, readCorpusSize)
    client := newClient(b, repo, layout, ledgerdbsdk.HistoryModeAppend, ledgerdbsdk.DurabilityRelaxed)
    defer func() { _ = client.Close() }()
    ctx := context.Background()
    if _, err := client.Get(ctx, benchCollection, docKey(0)); err != nil {
        b.Fatalf("warm get: %v", err)
    }
    keys := randomKeys(b.N)

    b.ReportAllocs()
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        if _, err := client.Get(ctx, benchCollection, keys[i]); err != nil {
            b.Fatalf("get %s: %v", keys[i], err)
        }
    }
}
```

(`bench/reads_test.go:38-57`)

`readCorpusSize` defaults to 1,000 documents but is overridable via `BENCH_READ_CORPUS` (`reads_test.go:16`). `sharedRepo` writes the corpus with puts once per process, before any timer starts; `LEDGERDB_BENCH_FIXTURES=<dir>` keeps it between runs. The keys come from a fixed-seed generator (`randomKeys`), so both sides of a performance-gate comparison read the same documents, and one read before the timer opens the repository handle. That makes the bench a baseline for warm reads in a long-lived process. Because every put and patch writes a `state/` snapshot, the read cost does not grow with the number of patches. The fallback path has its own benchmarks, with and without a snapshot at patch 990 of 1,000: `BenchmarkGetFallback` (`internal/app/doc`), `BenchmarkGetFallbackGit` (`internal/infra/gitrepo`) and `BenchmarkRehydrate` (`internal/app/chain`). `BenchmarkCLIDocGet` and `BenchmarkServeDocGet` (`bench/cli_test.go`) read the same sharded corpus through one CLI process per read and through one resident `serve --stdio` process.

The benches expose the layout dimension (`BenchmarkGetFlat` vs `BenchmarkGetSharded`) so the cost of the additional tree walk for sharded layouts is measurable. At 1,000 documents both layouts perform similarly; the sharded path costs more per-read in tree walks but each tree is smaller, so the effects roughly cancel. At higher cardinalities the picture changes: the flat layout's collection tree becomes a large tree object that reads have to decode, while the sharded layout's per-level trees stay small. The crossover matches the write-side crossover discussed in [Performance Write Throughput](Performance-Write-Throughput).

To exercise larger corpora, override `BENCH_READ_CORPUS`:

```sh
BENCH_READ_CORPUS=10000 go test -run '^$' -bench 'BenchmarkGet(Flat|Sharded)$' ./bench
BENCH_READ_CORPUS=100000 go test -run '^$' -bench 'BenchmarkGet(Flat|Sharded)$' ./bench
```

The corpus is seeded once per process, outside the timed loop, so the default benchtime works; seeding 100,000 documents takes a while, which is what `LEDGERDB_BENCH_FIXTURES` saves on later runs. Issue #19 in the project tracker (index-sync benchmarks across layouts) lists 10k and 100k document tiers among the dimensions still to characterize.

## Why query through the sidecar

`Client.Get` is the right path for point lookups by document ID. It is the wrong path for everything else — filter by attribute, aggregate by field, range scan by timestamp, full-text search. The Git object store is content-addressed, not value-indexed; there is no efficient way to ask "give me all documents where `status = 'open'`" without reading every document in the collection.

That is what the SQLite sidecar is for. `ledgerdb index sync` and `index watch` materialize the committed documents into a SQLite database (`internal/infra/sqliteindex/`): one table per collection (`collection_<name>`), one row per document holding its current canonical JSON payload, and one SQLite expression index over `json_extract(payload, ...)` for each index declared on the collection. Queries run against that database through the Go SDK (`Client.Query`) or any SQLite client, using SQLite's standard SQL surface plus the indexes declared on the collection; `ledgerdb query explain` shows the plan SQLite picks.

The cost model splits:

- **Direct read** — single document by ID. Cheap, no sidecar dependency, freshness is "whatever the local `refs/heads/main` points at." Latency is bounded by the tree walk plus two blob reads (plus patch replay on the fallback path).
- **Sidecar query** — anything filter- or aggregate-shaped. Cheap *per query* once the sidecar is caught up, expensive to keep the sidecar caught up, freshness is bounded by the watcher's polling interval.

The freshness boundary is the operational tradeoff. A direct read after a local write sees the write immediately. A sidecar query after a local write sees the write only after `index watch` has applied it to the SQLite database, which happens on the next pass — bounded by `--interval` (default 5s, `internal/cli/cmd_index.go:287`). `serve --index-db` closes the gap for writes made through it: after each write it runs `index sync --mode state --fetch=false --fast` in-process, so the sidecar is at `main` when the write's response comes back.

## Sidecar catch-up cost

When a sync starts against a populated repository with no prior sidecar (or with a stale sidecar that fell out of sync), its cost depends on the mode. In state mode, the default, it diffs the head's `state/` tree against the one it last indexed (against nothing, for a new sidecar) and upserts every changed document, in batches of up to `--batch-docs` documents (2,000 by default) or 32 MiB of transactions per SQLite transaction: the cost is linear in the number of documents changed. In history mode it walks the commits since the recorded one and applies every transaction: the cost is approximately linear in `(commits since recorded state) × (txs per commit)`. Both have constants depending on operation mix and declared index count.

The bench:

```go
func BenchmarkIndexSync(b *testing.B) {
    b.Run("full", func(b *testing.B) {
        repo := sharedRepo(b, ledgerdbsdk.StreamLayoutSharded, indexCorpusSize)
        dbDir := b.TempDir()
        ctx := context.Background()
        b.ReportAllocs()
        b.ResetTimer()
        for i := 0; i < b.N; i++ {
            b.StopTimer()
            client := openIndexedClient(b, repo, filepath.Join(dbDir, fmt.Sprintf("index-%d.db", i)))
            b.StartTimer()
            res, err := client.SyncIndex(ctx)
            b.StopTimer()
            if err != nil {
                b.Fatalf("sync: %v", err)
            }
            if res.DocsUpserted != indexCorpusSize {
                b.Fatalf("sync indexed %d documents, want %d", res.DocsUpserted, indexCorpusSize)
            }
            _ = client.Close()
            b.StartTimer()
        }
    })
    // b.Run("incremental", ...)
}
```

(`bench/sync_test.go:47-69`)

`indexCorpusSize` is 1,000 (`sync_test.go:14`). Each iteration of `full`:

1. Stops the timer.
2. Opens an SDK client on the shared 1,000-document repository (sharded layout, seeded once per process) with a new, empty sidecar, in state mode with `Fast: true` (`openIndexedClient`).
3. Starts the timer.
4. Runs one `SyncIndex` call that indexes all 1,000 documents, and checks that it did.

The reported `ns/op` of `BenchmarkIndexSync/full` is therefore the cost of building a 1,000-document sidecar from scratch, as after a clone or a reset. `BenchmarkIndexSync/incremental` seeds 100 documents and syncs them, then times one `SyncIndex` after each new write (the write itself is outside the timer): the steady state of a sidecar that follows its repository. Only the sharded layout is exercised.

To characterize larger repositories, edit `indexCorpusSize`, or use the scale harness, whose `cli_index_sync_full` metric rebuilds the sidecar of a generated month or year of the measured workload. The expectation is roughly linear scaling in the number of documents — the per-document work is bounded, and state mode already commits up to 2,000 documents per SQLite transaction. In history mode the default `--batch-commits=1` (`cmd_index.go:49`) commits each applied commit separately; raising it to 64 or 256 amortizes the SQLite commit across more applied transactions (see [Performance Tuning Knobs](Performance-Tuning-Knobs)).

The end-to-end story: a fresh replica needs a complete sidecar before queries return correct results. In state mode that costs one pass over the current documents, whatever the length of the history: the v0.3.0 `CHANGELOG.md` entry measured a full rebuild of the scale harness's one-month repository at 0.8 s and 139 MiB (macOS, down from 2.3 s and 314 MiB). History mode replays every commit instead, which for a repository with hundreds of thousands of commits means hundreds of thousands of transactions to apply. `--fast` shortens the window further by relaxing SQLite durability (see below).

## `--fast` and `--mode`

Two flags on `index sync` and `index watch` change the catch-up cost shape.

**`--fast`** (`internal/cli/cmd_index.go:51`) opens the SQLite database with relaxed durability (`sqliteindex.OpenWithOptions` with `OpenOptions{Fast: true}`, `internal/infra/sqliteindex/store.go:116-120`). Concretely this sets `synchronous=NORMAL`, keeps temporary tables in memory and enlarges the page cache to about 20 MB; the default is `synchronous=FULL`. Both run SQLite in WAL mode with a 5 s busy timeout, so the database never corrupts, and a process crash loses nothing that was committed. A power loss or OS crash can roll back the last committed transactions. The recorded sync position (`ledger_index_state`) moves in the same SQLite transactions as the documents, so it rolls back with them, and the next sync re-applies what was lost. That makes `--fast` safe for long-running sidecars as well as for catch-up: `serve --index-db` syncs with `--fast` after every write, and the Go SDK's `DefaultConfig` sets `Fast: true`. Leave it off where readers must never see the sidecar step back after a power loss.

**`--mode state|history`** (`internal/cli/cmd_index.go:52`) picks between two source-of-truth strategies for the sync. `state` mode (the default) consults the materialized state tree at the head commit and applies the diff between the recorded state tree and the head's state tree. This is O(documents changed since last apply), never more than O(documents), which is fast when only a small fraction of the corpus has changed. `history` mode walks the full commit chain since the last recorded commit and applies each transaction in order. This is O(commits since last apply).

The right choice is `state` mode in almost every case. A replica that is nearly caught up pays for the actual delta; a replica that is far behind, or a new sidecar, pays at most one upsert per current document, while the history walk would apply every transaction since, including every intermediate version of documents that changed many times. `history` mode is for when each transaction must be applied in order: the audit log and `ledgerdb_tx_applied_total` then see every historical transaction, not only the net change. The watcher falls back to history mode automatically when the head commit has no `state/` tree: see `syncMode` in `internal/app/index/service.go:92-102`, which catches `ErrStateUnavailable` before any batch was applied and retries through `syncHistory`.

For a fresh replica with a long upstream history, the typical posture is the default `--mode state` with `--fast`: one pass over the current documents, in batches of `--batch-docs`. `--batch-commits` matters only in history mode, where `--batch-commits 256` amortizes SQLite commit cost across more applied transactions.

## Declared indexes

Collections declare secondary indexes with `ledgerdb collection apply <name> --indexes ...`, either comma-separated field names or a JSON array of `{name, fields[], unique?}` (see `internal/domain/index.go`). Each declared index is materialized in the SQLite database, as an expression index over `json_extract(payload, '$.<field>')`, by `EnsureIndexes` (`internal/app/index/ports.go:52`), called from `collectionIndexes` (`internal/app/index/service.go:523-545`) the first time a sync touches each collection.

Indexes change the cost model in two ways. At apply time, every PUT/PATCH for an indexed collection has to update each declared index — more indexes means more SQLite work per applied tx. At query time, indexed fields enable point lookups and range scans rather than sequential scans — more indexes means faster queries against the indexed fields.

The tradeoff is the conventional one for any indexed store. Add an index when the queries against the field are frequent enough that the per-query savings exceed the per-write cost. Composite indexes (multiple fields) and unique-modifier indexes are supported as of commit `cdc4a85` ("feat(collection): support composite indexes with unique modifier (#120)"). A unique spec does not block the sync and is not enforced at write time: duplicates are recorded in the `ledger_index_violations` table and counted by `ledgerdb_index_unique_violations`. The sync refreshes that table for the documents each SQLite transaction touches, and rescans the unique specs of every collection it touches once per sync, which adds apply-time work for every unique index.

The bench harness does not currently parameterize index count. Workloads with many indexes will see `BenchmarkIndexSync` numbers grow proportionally; that is expected and is the cost of trading apply-time work for query-time speed.

## When the sidecar is the wrong answer

Two scenarios push back the other way.

First, a replica that does not need queries does not need a sidecar. Pure ingest-and-mirror deployments (this replica receives writes, pushes to upstream, never asks "find me documents matching X") can skip the sidecar entirely and save the catch-up cost and the per-tx apply cost. The cost of querying the Git object store directly via `Client.Get` is bounded for point lookups, and the absence of a sidecar is one less moving piece.

Second, a query that is fundamentally a scan over the entire corpus is no faster through SQLite than through a direct walk. If the query is "give me all documents in the collection," the sidecar has to read every row anyway. The win from the sidecar comes from indexes that turn the scan into a point lookup or a narrow range scan. Workloads that always full-scan see less benefit.

The decision lives one level above LedgerDB: does the application need filter/aggregate access? If yes, the sidecar is the right answer and the catch-up cost is the price. If no, direct reads are sufficient and the watcher is unnecessary overhead.

## See also

- [Performance Overview](Performance-Overview)
- [Performance Write Throughput](Performance-Write-Throughput)
- [Performance Tuning Knobs](Performance-Tuning-Knobs)
- [Performance Bench Harness](Performance-Bench-Harness)
- [Indexing](Concepts-Indexing)
- [Observability Metrics](Observability-Metrics) — the `ledgerdb_index_sync_duration_seconds` histogram exposed by `index watch`.
- `bench/reads_test.go` — direct-read benches.
- `bench/cli_test.go` — one-shot CLI and resident `serve` reads.
- `bench/sync_test.go` — sidecar catch-up benches.
- `internal/app/index/service.go` — the sync loop, the state vs history strategies, and the index materialization path.
- `internal/infra/sqliteindex/` — the sidecar implementation and `OpenOptions{Fast: true}`.
- [Performance Tuning Knobs](Performance-Tuning-Knobs) — sync interval tuning and snapshot policy.
