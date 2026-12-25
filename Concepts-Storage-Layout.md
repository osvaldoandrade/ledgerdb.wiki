# Storage Layout

A LedgerDB repository is one bare git directory plus, in operating use, one SQLite file outside it. This page is about what lives inside the bare git directory. It catalogues the directory hierarchy under the working tree captured by every commit on `refs/heads/main`, explains how a document ID is hashed into a deep directory path, walks the relationship between the two committed trees (`documents/`, `state/`) and the files kept beside them (`collections/`, `db.yaml`), and discusses what git's object database does and does not give you for free. The SQLite sidecar — which is per-replica and outside the bare repo — is covered in [Indexing](Concepts-Indexing).

## What lives where

A freshly initialised repository (`ledgerdb --repo mydb init`; the database name defaults to the directory name, `--name` overrides it) creates this on disk:

```
mydb/                 <- bare git repo (--bare)
  HEAD                <- git's symbolic-ref file, pointing at refs/heads/main
  config              <- git's repo config (gc.auto=0, receive.autogc=false, core.logAllRefUpdates=true)
  objects/            <- git object database
  refs/
  db.yaml             <- LedgerDB manifest (not in any commit)
```

Using the repository adds more files next to these: `logs/` (git's reflogs; every move of `main` is recorded), `ledgerdb.lock` (the repository lock, held shared by writers and exclusively by maintenance), `ledgerdb-maintenance.json` (the record of the last `maintenance run`), and `migrations/` if you use `ledgerdb migrate`. Each write adds one pack under `objects/pack/`.

After the first `collection apply` and a few `doc put` calls, the LedgerDB files and trees look like this. `documents/` and `state/` are the *committed* working tree (the contents of the tree pointed to by the latest commit on `refs/heads/main`); the other entries are plain files in the repository directory:

```
db.yaml                                              <- NOT in any commit
collections/                                         <- NOT in any commit (working-tree only)
  users/
    schema.json
    indexes.json
    policy.json                                      <- only after --enforce-schema
documents/                                           <- IN every commit
  users/
    aa/
      bb/
        DOC_aabb...c4/
          HEAD
          tx/
            1700000001000000000_put.txpb
            1700000002000000000_patch.txpb
state/                                               <- IN every commit
  users/
    aa/
      bb/
        DOC_aabb...c4/
          HEAD
          tx/
            current.txpb
```

The split is worth pausing on. `db.yaml` and `collections/` are written as flat files directly to disk by `Store.WriteManifest` (`internal/infra/gitrepo/store.go:86-98`; `clone` and `repair manifest` use the atomic `WriteManifestFile` in `internal/infra/gitrepo/manifest.go`), `Store.WriteSchema` (`internal/infra/gitrepo/collection.go:17-49`) and `Store.WriteCollectionPolicy`. They are not written into git's object database, are not in the tree of any commit, and do not replicate via `git push` or `ledgerdb sync`. A clone of the bare repo pulls only the committed content. It has no `db.yaml` at first: LedgerDB detects the layout and history mode from the documents (`DetectStreamFormat` in `internal/infra/gitrepo/format_detect.go`), refuses to guess when collections disagree and asks for `ledgerdb repair manifest`, and `ledgerdb clone` writes the detected `db.yaml`. The cloning side must re-apply its collection schemas (with `--enforce-schema` where wanted) or copy `collections/` over; `ledgerdb backup` archives `db.yaml`, `collections/` and `migrations/` along with the git bundle. This is a deliberate simplification — the alternative would be to make every schema change a transaction and put it through the CAS loop — but it does mean schemas drift independently of data. The [Storage Contract](Stability-Storage-Contract) also limits the tree roots to `documents` and `state`, so this metadata cannot move into the tree as a new root.

`documents/` and `state/` are the committed trees. Every `doc put` writes new entries under both, all inside one commit. Every `git clone` gets both. Every `ledgerdb integrity verify --deep` walks both.

## The hashed directory path

Given `(collection, doc_id)`, the path under `documents/` and `state/` is computed by `domain.StreamPath` and `domain.StatePath` (`internal/domain/hds.go:21-48`). Tree paths always use `/`, on every operating system. The function uses `domain.HDSHash`, which is SHA-256 over `<collection>/<doc_id>`:

```go
func HDSHash(collection, key string) string {
    payload := collection + "/" + key
    sum := sha256.Sum256([]byte(payload))
    return hex.EncodeToString(sum[:])
}
```

The 64-character hex digest is then split into directory segments. There are two layouts, declared at init time and stored in the manifest:

- **flat**: `documents/<collection>/DOC_<hash>/` — one segment per document, all siblings of every other document in the collection.
- **sharded** (default): `documents/<collection>/<hash[0:2]>/<hash[2:4]>/DOC_<hash>/` — two intermediate directory levels of 256 entries each.

The sharded layout is the system default since manifest version 2 (`internal/domain/manifest.go:5`); `flat` exists for compatibility with older repos and for tiny collections where the overhead of the extra directories is not worth it. The choice is made by `ledgerdb init --layout {flat|sharded}` and is then immutable for the life of the repository — there is no online conversion. Mixing layouts within one repo would break the deterministic path derivation, and format detection reports such a repository as ambiguous.

The constant prefix `DOC_` is there so that intermediate directories (the `aa`/`bb` levels in sharded mode) can be distinguished from leaf document directories by name. The stream walker (`collectDocStreams` in `internal/infra/gitrepo/stream_list.go:72-98`) exploits this: when listing collections, it recurses into any subdir that does not start with `DOC_` and treats any `DOC_*` directory as a leaf stream to verify. Format detection relies on the same rule, matching `DOC_` followed by 64 hex digits.

### Why hash, not user-chosen names

A flat directory of one million sibling git tree entries makes every tree-update operation linear in that million. Git serialises tree entries on every commit; adding one file to a one-million-entry directory means rewriting a one-million-entry tree. The SHA-256 hash levelled with two byte-pairs converts that flat structure into a balanced trie of depth two, with roughly `1M / 65536 ≈ 16` leaves per intermediate directory on average. Tree updates touch only the chain from root to leaf, so the cost is proportional to log(N) rather than N.

Hashing also gives uniform distribution for free. A naturally clustered ID scheme (e.g. timestamp-prefixed user IDs) would still hash uniformly. The application does not need to think about the storage layout to get even fan-out.

### Why SHA-256 and not the doc ID directly

Using the doc ID's characters as path segments would tie the disk layout to the user's choice of identifiers. Filenames with `/`, characters that are illegal on Windows, very long IDs, identifiers that hash-cluster on the first few characters — all of these would create cliff-edge failure modes. SHA-256 produces 256 bits of uniform entropy from any input string, sidestepping the entire class of problems at the cost of one fixed-size hash per write. The cost is small: a SHA-256 of a typical `<collection>/<id>` pair takes nanoseconds.

## The two parallel trees

Both `documents/` and `state/` carry the same set of document streams. They differ only in what each `tx/` directory holds.

`documents/.../tx/` is the **history tree**. In `append` mode it holds one file per transaction, named `<unix_ns>_<op>.txpb` (`txFileName` at `internal/infra/gitrepo/tx_store.go:640-653`). The set of files plus the `HEAD` pointer forms the parent-hash chain documented in [Transactions and TxV3](Concepts-Transactions-And-TxV3) and [Versioning and Causality](Concepts-Versioning-And-Causality). In `amend` mode it holds exactly one file, named `current.txpb` (`domain.TxCompactFile`).

`state/.../tx/` is the **state tree**. It always holds exactly one file, named `current.txpb`, carrying the current document body as a snapshot TxV3 blob (or a `DELETE` tombstone). After a put or a delete, the state entry is the stream transaction itself, byte for byte (its `parent_hash` included), so both paths point to one git blob and `doc get` returns the `tx_hash` the write returned. After a patch, the history-side `PATCH` is rewritten as a state-side `MERGE` carrying the resulting snapshot, with `parent_hash` cleared; the rewrite is done by `PatchService.buildStateTx` (`internal/app/doc/patch_service.go:202-220`). Readers ignore `parent_hash` in `state/`.

The `HEAD` files are one line of text each: the path of the current tx file relative to the stream directory (`tx/<unix_ns>_<op>.txpb`, or `tx/current.txpb`). `LoadStreamHead` reads it and resolves the actual blob (`internal/infra/gitrepo/tx_store.go:56-110`), then computes the SHA-256 of the resolved bytes — the value used for parent-hash comparisons and for the CAS check.

The state tree is what makes `doc get` cheap. A get against the state path returns in one blob read regardless of how long the history chain is (see `GetService.Get` at `internal/app/doc/get_service.go:31-94`). The history-tree path is the fallback for when the state copy is missing — for example, on a repository that has only ever been written by an older LedgerDB that did not maintain the state tree. The fallback reads back only to the newest `PUT`, snapshot `MERGE` or `DELETE` in the stream and replays the patches after it.

## How the trees become git objects

Git's object database has four object types. LedgerDB uses three of them:

- **Blob**: the bytes of a single file. Each TxV3 file and each `HEAD` file becomes one blob (`schema.json`, `indexes.json` and `policy.json` are not in git at all). Identical bytes produce one blob — git deduplicates content-addressed by SHA-1.
- **Tree**: a sorted list of `(mode, name, hash)` entries that maps to one directory. Trees are written by `writeTree` (`internal/infra/gitrepo/tx_store.go:509-515`), called by `applyTreeEdits` (`internal/infra/gitrepo/tree_edit.go`), which loads and writes every tree a commit touches exactly once. Two trees with the same entries collapse to the same object.
- **Commit**: a reference to a single root tree plus parent commit hashes, author info, and a message (`writeUnsignedCommit` at `tx_store.go:547-571`; signed commits are created by `git commit-tree -S`, see `commitTree` at `tx_store.go:583-633`). The author and committer are `ledgerdb <ledgerdb@local>`. The commit message is `ledgerdb tx <tx_id>` — short, deterministic, and parseable by `git log`.

Tag objects are not used. References point directly to commits: `refs/heads/main` is the ledger; `refs/remotes/origin/main` is what the last fetch saw; `refs/ledgerdb/verified` and `refs/ledgerdb/verified-deep` record the commit covered by the last incremental integrity check that found no issue; `refs/ledgerdb/conflicts/<timestamp>` preserves local commits when a sync stops on a conflict; and `ledgerdb truncate --yes` records its plan on two `refs/heads/ledgerdb-*` branches.

The result is that every LedgerDB repository is a fully valid git repository. `git log` works. `git cat-file -p <commit>` works. `git show <commit>:documents/users/aa/bb/DOC_.../tx/<file>.txpb | xxd` shows the raw protobuf. `gitk` opens it as you would expect. This is not a metaphor — it is the actual storage, and that fact constrains every other design decision.

## A typical commit's tree

```mermaid
flowchart TB
    Commit[commit abc123]
    Root[tree: root]
    Docs[tree: documents]
    State[tree: state]
    Users1[tree: documents/users]
    Users2[tree: state/users]
    Shard1a[tree: aa]
    Shard1b[tree: bb]
    Doc1[tree: DOC_aabb...c4]
    Head1[blob: HEAD]
    Tx1[tree: tx]
    File1[blob: 17000..._put.txpb]
    Shard2a[tree: aa]
    Shard2b[tree: bb]
    Doc2[tree: DOC_aabb...c4]
    Head2[blob: HEAD]
    Tx2[tree: tx]
    File2[blob: current.txpb]

    Commit --> Root
    Root --> Docs
    Root --> State
    Docs --> Users1 --> Shard1a --> Shard1b --> Doc1
    Doc1 --> Head1
    Doc1 --> Tx1 --> File1
    State --> Users2 --> Shard2a --> Shard2b --> Doc2
    Doc2 --> Head2
    Doc2 --> Tx2 --> File2
```

A `doc patch` modifies the chain from root to leaf in both subtrees, rewriting each touched tree once. In the sharded layout that is 13 new tree objects per write in `append` mode, however many collections exist: the root, plus `documents`/`state`, the collection, the two shard levels, `DOC_<hash>` and `tx` under each of the two subtrees (`1 + 2 * 6`). In `amend` mode it is often fewer, because a stream and its state entry usually hold the same bytes and git stores identical trees once. Add the commit and a few blobs: the tx, the stream `HEAD` and the state `HEAD`, plus, after a patch, the separate state `MERGE` (a put or a delete shares one blob between the two paths). The write stores all of these objects in one pack under `objects/pack/` (see [Pack Reader and One Pack per Write](ADR-Pack-Storage)); compaction merges small packs as they accumulate, and `ledgerdb maintenance run` repacks with delta compression.

## Hierarchical Doc Storage (HDS)

The design that combines content-addressed naming and balanced directory sharding is called **Hierarchical Doc Storage** (HDS) in the code (`internal/domain/hds.go`). The module is small — three constants and a few path functions — but it encodes the entire layout policy:

```go
const (
    DocumentsRoot = "documents"
    StateRoot     = "state"
    HDSSeparator  = "/"
)

func HDSHash(collection, key string) string { ... }
func StreamPath(layout StreamLayout, collection, key string) string { ... }
func StatePath(layout StreamLayout, collection, key string) string { ... }
```

Centralising the path computation in one file means every service that addresses a document by `(collection, doc_id)` — put, patch, delete, get, log, revert — computes the same path for the same inputs, and the services that walk every stream (integrity verify, snapshot, sync) recognise the same `DOC_*` leaves. The integrity verifier walks the on-disk tree in one pass (`Store.ScanStreams` in `internal/infra/gitrepo/stream_list.go`) and asserts that every found `DOC_*` directory has a valid head and a coherent tx chain; if HDS were spread across several modules with subtly different rules, the verifier would have to know about all of them. Concentrated in one place, the layout policy can evolve in one commit.

## Flat vs sharded: when to choose what

The default of `sharded` is right for almost everyone. The exception is a small collection where you know the document count will stay in the low thousands and the operational simplicity of one flat directory matters more than the per-directory cost. The break-even point is empirical and workload-dependent. A flat collection is one tree with an entry per document, and every write to the collection rewrites that whole tree; the rough heuristic is that flat layouts stop scaling at a few thousand documents per collection — past that, tree-update cost begins to dominate write latency. `BenchmarkPutFlat` and `BenchmarkPutSharded` (`bench/writes_test.go`) measure both layouts on your hardware.

You cannot change layout in-place. The choice is at init time, and a downstream `ledgerdb backup` + fresh `ledgerdb init --layout <other>` + replay is the only way to migrate. There is no `ledgerdb relayout` command, and there is no plan to add one — the layout function is part of the deterministic-path contract and changing it would invalidate every clone simultaneously.

## What git's object model does and does not give you

Git's content-addressed storage gives LedgerDB three properties for free:

1. **Deduplication**: identical bytes become one object. Every state `HEAD` file holds the same line (`tx/current.txpb`), so they are all one blob; unchanged subtrees are shared between commits; and a put's or delete's state entry is the stream transaction's own blob. Transactions themselves never repeat, since each carries its own `tx_id` and timestamp: setting a document to the same value twice stores two transaction blobs, which `git repack` (run by `ledgerdb maintenance run`) delta-compresses.
2. **Verifiable transport**: `git fetch` validates SHA-1 on receive; corruption in transit is caught by git, not LedgerDB. The integrity verifier checks SHA-256 of the *content* against the parent-hash chain — orthogonal to git's own check.
3. **Atomic refs**: git's lock-file protocol for refs (`<ref>.lock` created exclusively, then renamed over the ref) gives compare-and-swap on `refs/heads/main`. LedgerDB moves the ref with that same protocol, plus an fsync of the new value and a reflog entry (`updateRefCAS` and `beginRefUpdate` in `internal/infra/gitrepo/refupdate.go`), so it interoperates with git processes working on the same repository. This CAS is the only primitive writers coordinate through; they also hold `ledgerdb.lock` shared, but only to keep maintenance, which takes it exclusively, away from objects of a write in flight. The CAS is the foundation of the conflict-resolution story in [Conflict Resolution](Concepts-Conflict-Resolution).

It does not give you:

- **Multi-writer-on-one-repo isolation**: two processes opening the same bare repo and writing concurrently are racing at the ref level; LedgerDB's CAS retries handle this but the design assumes a single primary writer per repo in steady state. Multi-node writing is via separate clones and `ledgerdb sync` (fetch, replay local transactions on top of origin, push), not via shared filesystem access.
- **Sub-tree garbage collection**: deleting a document writes a tombstone and frees nothing. In append mode the history tree still points at every old tx; in amend mode the earlier versions stay in the object database until the old commits are unreachable (their reflog entries expired) and pruned. `ledgerdb maintenance run` is the recommended periodic operation: under the exclusive repository lock, it packs refs, expires old reflog entries, repacks, and prunes unreachable objects older than two weeks. `ledgerdb maintenance gc` runs `git gc` under the same lock, with git's default two-week prune expiry; `--prune=now` prunes every unreachable object at once. See [Maintenance Runbook](Ops-Maintenance-Runbook).
- **A query engine**: git can find blobs by content hash, but not by `WHERE name = 'Alice'`. That is what the SQLite sidecar exists for.

## See also

- [Documents and Collections](Concepts-Documents-And-Collections) for the data model on top of this layout
- [Transactions and TxV3](Concepts-Transactions-And-TxV3) for what is inside each `*.txpb` blob
- [History Modes](Concepts-History-Modes) for what makes the `tx/` directory grow
- [Versioning and Causality](Concepts-Versioning-And-Causality) for how HEAD and parent_hash work together
- [Indexing](Concepts-Indexing) for the SQLite sidecar that complements this layout
- [Replication](Concepts-Replication) for how the trees propagate via git
