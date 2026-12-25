# Stability: v1.0 Contract

LedgerDB is currently in the **0.3.x** series (the current release is v0.3.2). Some surfaces are already widely used in tests, demos, and downstream prototypes; others are expected to keep evolving. This page is the explicit, contract-style statement of **what v1.0 will freeze** and **what remains free to change** after v1.0. It is the document that every change touching a frozen surface must be reconciled against.

The page is intentionally narrow. Anything not listed here as frozen should be assumed mutable, and the burden of proof for "but I expected this to be stable" sits with the caller, not with the project.

## What v1.0 freezes

The following surfaces are the LedgerDB **stable contract**. Once v1.0 ships, breaking changes to any of these require either a new major version, or a documented forward-compatible extension (see the extension points below). Pre-v1.0 they still go through the deprecation flow wherever feasible — see [Deprecation Policy](Stability-Deprecation).

### TxV3 wire format

- **Location**: `internal/infra/txv3/`.
- **Scope**: the Protobuf message definitions, field numbers, and the canonical byte-level serialisation used to compute transaction hashes (see [TxV3 Format](IO-TxV3-Format)).
- **Why**: existing ledgers must remain readable and verifiable forever. Changing the wire format would invalidate every hash chain in existence.

After v1.0, the on-disk bytes of every TxV3 blob produced by v1.0 must remain valid for all subsequent v1.x readers. The verifier in `internal/app/integrity/verify_service.go` is the last-line check that this property holds.

### CLI command surface

- **Location**: `internal/cli/`, surfaced through `cmd/ledgerdb`.
- **Scope**: the names and semantics of top-level commands (`init`, `collection`, `doc`, `index`, `integrity`, `inspect`, `maintenance`), their subcommands, the names of their flags, and the meaning of their exit codes.

What v1.0 guarantees:

- A command or flag will not be **renamed** or **removed** without going through the [Deprecation Policy](Stability-Deprecation).
- Flag *additions* are allowed and considered non-breaking, provided defaults preserve existing behaviour.
- The structured payloads printed with `--json` are part of the contract; the default human-readable text output is **not** — it may be reformatted for clarity at any time.

The exit-code taxonomy follows the mapping in `internal/cli/errors.go`: `1` internal, `2` validation, `3` not found, `4` conflict. Scripts that branch on those codes are reading a contracted surface. Since v0.3.2 `2` also covers a payload or patch that is not JSON, a JSON Patch that does not apply, and usage mistakes such as an unknown subcommand or an argument a command does not take, which earlier releases reported with `1` or not at all (the [Storage Contract](Stability-Storage-Contract) has the details). `doctor` is the exception: its exit code is the health it reports, `0` ok, `1` warn, `2` critical. Since v0.3.2 its `remote` check warns for a repository in the amend history mode that has a remote tracking ref, so such a repository reports `warn` (exit `1`) or worse.

The `--json` payloads that consumers already read, the error JSON and the exit codes are frozen now, ahead of v1.0, by the [Storage Contract](Stability-Storage-Contract), and the contract tests in `internal/cli/contract_test.go` fail CI when one of them breaks.

### Public Go SDK types

- **Location**: `pkg/ledgerdbsdk/`.
- **Scope**: every exported (`PascalCase`) type, function, method, and constant in `pkg/ledgerdbsdk/...`. This is the surface that downstream Go consumers import.

What v1.0 guarantees:

- Exported signatures are stable — adding parameters, removing methods, or changing return types requires a deprecation cycle.
- New exported APIs may be added freely.
- Behavioural contracts documented in the package GoDoc are honoured; silent behaviour drift is treated as a bug.

Anything that the SDK re-exports from `internal/` is considered part of the public surface for stability purposes. The page [Go SDK](SDK-Go-SDK) walks the current shape.

### Manifest schema

- **Scope**: the on-disk manifest, `db.yaml` in the repository directory, written by `ledgerdb init`, `ledgerdb clone` and `ledgerdb repair manifest` and read on every load — its versioning field (`version`), `name`, `created_at`, the layout (`stream_layout`), the history mode (`history_mode`) and `applied_migrations`. Collection definitions are not part of it: they live next to it in `collections/<name>/` (`schema.json`, `indexes.json`, `policy.json`).
- **Why**: the manifest is the entry point that maps a Git repo to a LedgerDB instance. Existing repos must continue to open with the latest v1.x CLI.

Git does not version `db.yaml`, so a repository copied with plain `git clone` has none. The binary then detects the layout and history mode from the tree, a rule the [Storage Contract](Stability-Storage-Contract) already freezes, and asks for `ledgerdb repair manifest` when collections disagree.

Schema *extensions* are allowed (new optional fields, new layout values behind a feature flag); removals and renames are not. The manifest's version field carries its own additive-vs-breaking semantics; see the extension points below.

## What remains unstable after v1.0

The following are **explicitly not part of the stability contract** and may change in any release, including patch releases:

- **`internal/*` packages.** By Go convention these are private. Anything importing them does so at its own risk and should be migrated onto the public SDK in `pkg/ledgerdbsdk/`.
- **Sidecar SQLite schema, beyond the contracted minimum.** The per-collection tables, indexes, and metadata rows produced by `ledgerdb index sync` / `ledgerdb index watch`. The sidecar is a *projection* of the canonical Git state and is fully rebuildable; the project reserves the right to add tables, columns, and indexes, or to rebuild from scratch when it improves query performance. The minimum that direct readers rely on (state row, collection registry, and the per-collection columns) is frozen in [Storage Contract](Stability-Storage-Contract).
- **Benchmark harness.** Bench commands, output schemas, and harness flags exist to drive performance work; they are not a stable interface.
- **Local web console.** When it ships under Epic [#3](https://github.com/osvaldoandrade/ledgerdb/issues/3), the HTML/JS, the URL routes, and any private JSON it returns are not stable.
- **Logging output.** Both human-readable text and the precise structure of slog JSON events. Log *level* names are stable; log *messages* are not. The field-name conventions on [Observability Logging](Observability-Logging) are best-effort.
- **Error message strings.** Error *types* and *codes* are stable, but the human-readable strings attached to them may improve over time. Scripts that match on error strings are reading an unstable surface; scripts that branch on the exit-code taxonomy, on `kind` and `retryable` in the error JSON, or on `errors.Is` against the SDK's sentinel set (`pkg/ledgerdbsdk/errors.go`) are reading a stable one.

## Forward-compatibility hooks

The v1.0 frozen surfaces have been designed with extension points so the project can grow without breaking.

### TxV3 versioning field

The TxV3 message has no version field today: the version is in the format's name and in its protobuf package, `ledgerdb.v3` (`internal/infra/txv3/tx.proto`). Fields added with new field numbers are already backward compatible, because protobuf readers skip fields they do not know and hashes are computed over the stored bytes. The plan for v1.0 is an explicit **version** field, which v1.0 readers must handle as follows:

1. Accept any TxV3 blob whose version is equal to the writer's version.
2. Reject blobs whose major version is higher than they understand, with a clear error.
3. Treat minor-version increments as additive: new fields may appear and must be preserved on round-trip.

This lets the format evolve additively post-v1.0 without breaking existing chains. A true wire-format break would require v2.0.

### Manifest version

The manifest carries its own version field. It is a single integer (2 today), not a major.minor pair; the intended rule is the same as for TxV3: additive changes keep existing readers working, and a breaking change needs a new manifest version and a major release. The default sharded layout introduced in manifest version 2 (`internal/domain/manifest.go:5`) is the prototype for how a layout change lands: the older layout remains readable and writable; the newer layout becomes the default for fresh repos.

### SDK feature flags

The Go SDK config supports forward-compatible booleans and option structs. New behaviours land behind a flag that defaults to the legacy behaviour, then flip the default in a later minor release after a deprecation cycle. The `Index` substruct on `ledgerdbsdk.Config` is the canonical example: every flag is optional, with documented defaults applied at `normalizeConfig` time.

## Pre-v1.0 caveat

LedgerDB is not yet at v1.0. Until v1.0 ships:

- **Minor releases (0.x → 0.(x+1)) may include breaking changes.** When they do, the release notes (the release's section of `CHANGELOG.md`) call them out explicitly and link migration guidance.
- **Patch releases (0.x.y → 0.x.(y+1)) must not break compatibility.**
- The [Deprecation Policy](Stability-Deprecation) still applies *whenever feasible*; the project will phase removals through warnings when it can, but reserves the right to ship larger pre-v1.0 breakage on a shorter cycle if it materially improves the v1.0 contract.

Once v1.0 is tagged, LedgerDB adopts **strict semantic versioning**:

- **MAJOR** for any change to a frozen surface listed above.
- **MINOR** for backward-compatible additions.
- **PATCH** for bug fixes that do not change behaviour for compliant callers.

A version exists as a `vX.Y.Z` git tag. Pushing the tag cuts the release, and so does a manual run of the release workflow on `main`, which tags the next patch; merging to `main` releases nothing. Every release since v0.3.1 carries signed SLSA build provenance that names its tag, so a download can be checked against the version it claims (README, "Release cadence" and "Verifying a release").

## Open questions before v1.0

These are surfaced rather than hidden. They must be resolved in writing — captured as wiki pages under the relevant section — before v1.0 can be tagged:

1. Final shape of the conflict-resolution API (Epic [#88](https://github.com/osvaldoandrade/ledgerdb/issues/88)).
2. Stable error code taxonomy across CLI and SDK.
3. Long-term policy for signed releases. Since v0.3.1 every release file carries SLSA build provenance signed through Sigstore with the identity of the release workflow, not with a long-lived key (README, "Verifying a release").
4. Whether the sidecar SQLite schema, beyond the minimum the [Storage Contract](Stability-Storage-Contract) already freezes, becomes a stable *read-only* contract for downstream BI tooling, or remains a pure projection.

Each open question will be answered with a wiki page under the relevant section; the answer becomes part of the v1.0 freeze when it merges.

## See also

- [Deprecation Policy](Stability-Deprecation) — the warning-then-removal flow that backs every change to a frozen surface.
- [Storage Contract](Stability-Storage-Contract) — the storage and output surfaces that are frozen now, ahead of v1.0.
- [Go SDK](SDK-Go-SDK) — the current shape of the public Go surface.
- [CLI Reference](SDK-CLI-Reference) — the current shape of the public CLI surface.
- [TxV3 Format](IO-TxV3-Format) — the on-disk format that v1.0 freezes byte-for-byte.
- [SQLite Schema](IO-SQLite-Schema) — the sidecar projection that v1.0 does **not** freeze beyond the minimum in the Storage Contract.
- `internal/infra/txv3/` — the protobuf definitions and encoder.
- `internal/domain/manifest.go` — the manifest type and its version field.
- `pkg/ledgerdbsdk/` — the public Go SDK surface.
