# IO Overview

LedgerDB has no network protocol of its own. There is no data service port, no request/response RPC over the network, no network wire format specified by the project. The only network listener is the optional Prometheus `/metrics` endpoint of `index watch --metrics-addr`. `serve --stdio`, the resident mode for applications, exchanges JSON Lines with its parent process over stdin and stdout and runs the same commands as the CLI. What the project does specify, and what this section of the wiki documents, is a set of on-disk shapes laid out inside a bare git repository, plus the way standard git carries those shapes between machines. The "IO" surface of LedgerDB is therefore a wire/format/persistence reference, not a network-protocol reference. An operator who understands the six pages that follow can read a LedgerDB repository with `git cat-file`, can replay every accepted write from raw transaction blobs, can ship the documents to another machine with `git push`, and can hand a database to an air-gapped site as a single backup file. The files git does not version — `db.yaml`, `collections/` and `migrations/` — travel only in that backup file.

This sectioning matches how the codebase is organised. The git-side persistence is in `internal/infra/gitrepo/`, with packed objects read by `internal/infra/packread/`. The transaction wire format is in `internal/infra/txv3/`. The SQLite sidecar that materialises documents for query is in `internal/infra/sqliteindex/`. The deterministic hashing primitives are in `internal/infra/canonicaljson/` and `internal/infra/hash/`. None of these packages know about the others' internals — they communicate through small Go interfaces declared in `internal/app/`. Understanding the IO subsystem means understanding where the boundaries sit on disk and what each one guarantees.

## The six surfaces

The first surface is the transaction. Every write a client makes is encoded as a `TxV3` protobuf message and stored as a git blob. The encoding is deterministic so the SHA-256 of the bytes is a stable identifier across machines and across re-encodings. Payloads (snapshots and JSON patches) are canonicalised before they are wrapped, so documents that differ only in key order or whitespace produce byte-identical payloads; numbers keep the exact text the client sent. See [IO-TxV3-Format](IO-TxV3-Format) for the field-by-field reference.

The second surface is the git object layout. Transaction blobs live inside a per-document directory under `documents/<collection>/.../DOC_<hash>/tx/`, addressed by a hash-derived path that, in the default sharded layout, shards the tree across two one-byte prefixes. Each accepted write is one git commit on `refs/heads/main`, with the commit's tree mutating exactly the doc's `tx/` directory, its `HEAD` pointer file and its `state/` entry, and the objects of the write stored in one pack. See [IO-Git-Object-Layout](IO-Git-Object-Layout) for the tree shape, the CAS update protocol, and the cross-references inside the repository.

The third surface is the `state/` tree. Alongside the append-only `documents/` tree, LedgerDB writes a parallel `state/` tree that holds the latest state per document (a snapshot or a tombstone) as a single `current.txpb` blob. Indexers can tail this tree by diffing two state-root hashes instead of walking the full commit graph. See [IO-State-Tree](IO-State-Tree) for the layout, the diff protocol, and the storage tradeoff.

The fourth surface is the SQLite sidecar. The sidecar is not part of the durable record; it is an optional, rebuildable materialisation that turns the `state/` tree into something a query engine can scan. The schema is small — one `collection_<name>` table per collection, plus bookkeeping tables for the sync position, the collection registry, the schema version and the duplicate keys of `unique` indexes. See [IO-SQLite-Schema](IO-SQLite-Schema) for the DDL the system emits and how `ledgerdb query explain` reads back the plan.

The fifth surface is sync. Replication between machines is plain git over file, HTTPS, or SSH. `ledgerdb sync`, and the sync that runs around every write by default, fetch origin's `main` into `refs/remotes/origin/main` only, integrate it into local `main` (a fast-forward, or a replay of the local-only commits on top of it with their transaction bytes unchanged), and push without force. Transfers use `go-git` and fall back to the system `git` binary when go-git cannot authenticate or agree on SSH algorithms, so credential helpers and the SSH configuration apply. There is no LedgerDB protocol on the wire; a document changed on both sides is a conflict, reported to the caller as `ErrSyncConflict` (exit code 4) with the local commits preserved under `refs/ledgerdb/conflicts/`. See [IO-Sync-Protocol](IO-Sync-Protocol).

The sixth surface is the bundle. For air-gapped transport and cold backup, LedgerDB wraps a `git bundle create --all` output in a gzipped tar together with `db.yaml`, `collections/`, `migrations/`, an optional snapshot of the sidecar, and a `backup.json` that records the SHA-256 of every archived file. Restore verifies every hash before writing anything, fetches every ref into a fresh bare repo, and runs the integrity verifier before the operation is declared successful. See [IO-Bundle-Format](IO-Bundle-Format).

## Why no custom wire

The decision to have no LedgerDB protocol is a deliberate one. Every operation a client performs already maps onto a git operation, and reusing git buys three things that a custom protocol would have to re-implement.

The first is the transfer protocol. `git push` and `git fetch` already negotiate which objects the receiver is missing, pack them efficiently, resume on failure, and tolerate arbitrary transports. Operators get HTTPS, SSH, and local file transports without LedgerDB writing any of them. Credentials helpers (`.netrc`, OS keychain, `gh auth`), proxy support, and SSH agent forwarding all work because they are the standard git stack. The push itself (`pushMain` in `internal/infra/gitrepo/push.go`) is one non-forced refspec handed to go-git, because everything underneath is doing the work; most of the sync code is the integration step that keeps local commits safe.

The second is the storage format. Git objects are content-addressed and packed, and maintenance delta-compresses them. A write adds only what it changes: every document it does not touch is shared, by hash, with the previous commit's tree, and a put or delete stores one blob for both its stream and its `state/` entry. Each write stores its new objects in one pack, and compaction merges small packs. The CAS retry loop in `putTxLocked` (`internal/infra/gitrepo/tx_store.go:150-219`) moves `refs/heads/main` with git's own lock-file protocol — create `main.lock`, compare, write, fsync, rename — the same protocol git uses for every ref update, so it is safe against concurrent LedgerDB writers and git processes alike.

The third is recoverability. In the default `append` history mode, every write LedgerDB has ever accepted is reachable from the commit graph. An operator with `git log` and `git cat-file -p <blob>` can read the raw protobuf bytes of any historical transaction, decode them with `protoc --decode`, and replay them into a fresh repository. There is no service-specific archive format that an operator has to learn to recover from a corrupted machine — they already know git, and the repository is plain git.

## The surface map

```mermaid
flowchart TB
    subgraph WireFormats[Wire-format surfaces]
      TX["TxV3 protobuf<br/>internal/infra/txv3/"]
      CJ["Canonical JSON<br/>internal/infra/canonicaljson/"]
      H["SHA-256<br/>internal/infra/hash/"]
    end

    subgraph OnDisk[On-disk surfaces]
      G["Git object layout<br/>internal/infra/gitrepo/"]
      ST["state/ tree<br/>(latest state per doc)"]
      SQ["SQLite sidecar<br/>internal/infra/sqliteindex/"]
    end

    subgraph Transport[Transport surfaces]
      SY["git fetch / integrate / push<br/>internal/infra/gitrepo/sync.go,push.go"]
      BU["git bundle in tar.gz<br/>internal/infra/gitrepo/bundle.go, internal/app/dr/"]
    end

    TX --> G
    CJ --> TX
    G --> ST
    ST --> SQ
    G --> SY
    G --> BU
    H -.hashes.- TX
    H -.hashes.- BU
```

The flow is: bytes are canonicalised, wrapped in TxV3, hashed, stored in git, mirrored into `state/`, projected into SQLite. The same git store is what gets pushed over the network for live replication and what gets bundled into tar.gz for offline transport. Every arrow in the diagram has a code reference; nothing in the IO surface is abstract.

## What this section does not cover

There is no producer protocol page, no worker protocol page, no consensus page. Every repository orders its writes through one ref — concurrent writers on one machine serialise through the CAS loop on `refs/heads/main`; writers on different clones commit locally and serialise through non-forced pushes to a shared remote, where `ledgerdb sync` replays a clone's local commits on top of the remote tip when its push is rejected. There is no leader election because there is no cluster; there is no quorum because every replica is a clone. Multi-writer semantics beyond that are out of scope for the storage layer and are documented elsewhere under [Replication-and-Synchronization-Strategy](Concepts-Replication).

The SDK surface (the Go client, the TypeScript client) is covered under [Client-SDK-Specifications](SDK-Overview). Operational concerns — backup cadence, GC scheduling, integrity verification — live under [Operations-and-CLI-Strategy](SDK-CLI-Reference). This section restricts itself to the bytes on disk and the bytes on the wire.

## How to read the rest of the IO section

The recommended order is bottom-up: start with the transaction format, then climb to the git object tree, then to the state tree, then to the sidecar. Sync and bundle are independent of each other and can be read in either order once the first four are understood.

- [IO-TxV3-Format](IO-TxV3-Format) — the protobuf message and the deterministic codec.
- [IO-Git-Object-Layout](IO-Git-Object-Layout) — how blobs, trees, and commits compose a write.
- [IO-State-Tree](IO-State-Tree) — the `state/` mirror and its consumers.
- [IO-SQLite-Schema](IO-SQLite-Schema) — the rebuildable sidecar.
- [IO-Sync-Protocol](IO-Sync-Protocol) — fetch, integration, push, conflicts.
- [IO-Bundle-Format](IO-Bundle-Format) — backup, restore, truncate.

Each page assumes you have read the ones above it but does not assume you have read the ones below.

## A note on terminology

Throughout the IO section, "tx" or "transaction" refers to one accepted write — one `domain.Transaction` (`internal/domain/tx.go:26-36`), one TxV3 blob on disk, one commit on `refs/heads/main`. "Stream" refers to a single document's append-only chain of transactions, materialised on disk as the `documents/<collection>/.../DOC_<hash>/` directory. "State" refers to the latest state per document (a snapshot or a tombstone), materialised on disk as the parallel `state/<collection>/.../DOC_<hash>/tx/current.txpb` blob. "Sidecar" refers to the SQLite database that mirrors `state/` for query — it is opt-in, rebuildable, and never the source of truth.

The "git store" is `gitrepo.Store` (`internal/infra/gitrepo/store.go:15-27`), the single Go type that owns every operation against the bare repository. CLI commands and application services do not call `go-git` directly; they call methods on `Store`, and `Store` decides whether the operation can be served via `go-git` (with packed objects read by LedgerDB's own pack reader) or has to shell out to the system `git` binary.
