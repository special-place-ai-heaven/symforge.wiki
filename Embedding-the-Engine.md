# Embedding the Engine

**Verified against SymForge 10.0.0 on 2026-08-07.**

SymForge is a product *and* a library. This page is for the second case: a
platform that wants SymForge's code intelligence **in-process**, with no MCP
transport and no subprocess.

> **Use this page for**
>
> integrating the SymForge engine into another Rust application.

## The build

```toml
symforge = { version = "10", default-features = false, features = ["embed"] }
```

`default-features = false` drops the `server` feature. That is not a cosmetic
switch: the daemon, sidecar, protocol server, CLI, watcher, analytics, and
version registry are not compiled, and neither are their dependencies — axum,
rmcp, clap, reqwest, socket2, notify, tracing-subscriber, and `tokio/net`. Server
modules live under `#[cfg(feature = "server")]`, so a defect in one is
**structurally unreachable** from an embed build rather than merely unused.

The crate denies `unsafe_code` and compiles with `warnings = "deny"`.

CI builds and tests the engine-only feature on every PR, for **glibc and musl**:

```bash
cargo build --no-default-features --features embed
cargo test  --no-default-features --features embed --lib -- --test-threads=1
```

## The semver contract

`symforge::embed` is the **sole** semver-public coupling surface. Anything
reachable through it is a public API promise; anything else in the crate is
internal and may change without notice.

- A breaking change to any `symforge::embed::*` name — removal, rename, signature
  change, or an incompatible change to a re-exported type — is a **MAJOR** bump.
- Additive changes (new re-exports) are MINOR.

This is enforced at compile time, not by convention. A `contract` test module in
`src/embed.rs` names every contracted type and binds every contracted function to
its **full signature** as an `fn`-pointer. A rename, a removal, or a changed
parameter or return type becomes a compile failure in SymForge's own embed test
suite — before a downstream integrator ever sees it.

`CHANGELOG.md` carries a hand-maintained **Embedder API** section above the
release entries, tracking changes to this facade specifically so an integrator
can see what moved without reading every release note.

> **Two things are deliberately outside the contract**
>
> The base-plus-overlay multi-project primitive in `live_index::view::*` is
> reachable through the deep-path module re-export but is **opt-in and unstable**;
> its overlay-invalidation internals may churn at MINOR, and it is intentionally
> absent from the contract test. `SearchFilesView` and `SearchFilesHit` are public
> with public fields and are **not** `#[non_exhaustive]`; adding a variant or field
> there is breaking. That is a known, recorded surface decision rather than an
> oversight.

## What the facade gives you

### Index and search

`LiveIndex`, `SharedIndex`, `IndexedFile`, `process_file`, `search_symbols`,
`search_text`, plus the domain types (`LanguageId`, `SymbolKind`, `SymbolRecord`,
`ReferenceKind`, `FileClassification`, `FileProcessingResult`) and `GitRepo` for
ref reads and changed-path diffs.

### Snapshot restore — the warm-start fast path

`load_snapshot_for_root`, the explicit-placement `load_snapshot`,
`project_local_state_placement`, `snapshot_compatible`, and
`snapshot_to_live_index`.

The loader **fails soft**. A missing, corrupt, version-mismatched, or foreign
snapshot returns `None`, never a panic and never a wrong index, so the fallback is
always a cold `LiveIndex::load`. `snapshot_compatible` is a readiness probe; a
caller that is *about* to restore should just call `load_snapshot_for_root` once
rather than probing first.

### Portable snapshots — restoring at a different root

A raw snapshot stays bound to the canonical absolute root it was written from.
That is the anti-foreign-state identity check and it is not weakened.

`import_portable_snapshot(root, placement, PortableSnapshotProvenance::HostBakedImageLayer)`
is the sanctioned explicit crossing, for the case where an artifact is baked
host-side into an immutable image layer and restored once at boot. Bake it with
`live_index::persist::export_artifact`.

Everything **content-derived** stays enforced: artifact integrity (zstd, sidecar
content hash, postcard, format and secret-policy versions), canonical
manifest-digest reconstruction, indexed content digest, and the git fingerprint
(object format, tip, and reachable history) checked against the **restoring**
workspace. A stale bake, a diverged history, or a missing repository refuses. Only
the **path-derived** identities are rebound.

Two further properties: the import is **restore-once** — any second in-process
attempt is refused, so there is no mid-life re-import lane — and a portable
refusal never quarantines, because the artifact may live on a shared read-only
layer.

### Per-file update and remove

`update_file_from_disk(&SharedIndex, &Path, &str) -> ReindexResult` and
`remove_file(&SharedIndex, &str) -> bool`.

These route one file through the **same admission seam** the watcher and the bulk
load use: scope exclusions, metadata-first scout, secret-content demotion,
hash-gated parse, generation-fenced publication. No sleeps, no retries.

This matters beyond convenience. A hand-rolled reindex built from `process_file`
plus `IndexedFile::from_parse_result` plus store pokes **bypasses admission** — an
agent editing a credential into a file re-enters it into the index unscanned.
Through the seam it is demoted exactly as a watcher event would demote it.

`ReindexResult` distinguishes `HashSkip`, `Reindexed`, `Skipped` (admission
demoted it — any prior Tier-1 entry was removed), `NotFound`, `Removed`, and
`ReadError`. Do not discard it.

### Engine identity

```rust
let info = symforge::embed::engine_info();
// info.version, info.snapshot_format_version,
// info.secret_policy_version, info.grammars  (all 25)
```

Compile-time constants, one call, no I/O. `EngineInfo` is `#[non_exhaustive]`.

### Durable economics ledger

`StelLedgerStore::open(project_root, session_id)`, then `.record(&event)`,
`.recent(limit)`, `.summary()`. Events are built from the POD enums
`IntentBucket`, `AdmissionDecision`, and `RouteConfidence`. `record` degrades
silently and never panics. `summarize_calibration` and `format_calibration_section`
give the calibration view. All protocol-free.

## Runtime guarantees

These are the documented properties an embedder can rely on.

**No implicit background machinery.** Constructing or loading an index under the
embed feature spawns no watchers, timers, or async runtimes — the file watcher is
server-only and caller-started, never started by `LiveIndex::load`. The one lazily
created resource is the rayon indexing pool: persistent compute workers, created
on first parse.

Cap it with **`SYMFORGE_INDEXING_THREADS`** for tight-RAM or PID-1 embedders.
Invalid or zero values fall back to the rayon default with a logged warning.

**Search bounds.** `search_symbols` and `search_text` results are bounded by their
limit parameters. The scan itself is bounded by the in-memory candidate set —
trigram-prefiltered for literal text queries — with a worst case linear in indexed
files.

**There is no in-engine cancellation token today.** An embedder enforcing a
`timeout_ms` must wrap the call. A budget parameter is a compatible future
addition and will land here if a real workload needs it. This is stated as a
limitation rather than papered over.

## Non-exhaustive enums

`SkipReason` and `MetadataOnlyReason` are `#[non_exhaustive]`, so a downstream
crate cannot match them exhaustively. This was a deliberate breaking change in
9.0.0, taken once so that later additions are additive: these enums describe *why*
admission demoted a file, and they gain variants every time that story gets more
honest. Match with a wildcard arm.

## Back-compat module paths

The facade also re-exports the `domain`, `git`, `live_index`, and `parsing`
**modules**, so deep paths such as `symforge::embed::parsing::process_file`
continue to resolve. Prefer the flat items — they are the contracted surface.

## A minimal integration shape

```rust
use std::path::Path;
use symforge::embed;

let root = Path::new("/path/to/repo");

// Warm start if a snapshot is usable, else cold load.
let index = match embed::load_snapshot_for_root(root) {
    Some(snapshot) => {
        let live = embed::snapshot_to_live_index(snapshot, root);
        // publish `live` through your own SharedIndex handle
        live
    }
    None => return cold_load(root),
};

let hits = embed::search_symbols(&index, "parse_config", None, 20);
```

Keep incremental updates on the seam:

```rust
match embed::update_file_from_disk(&shared, root, "src/lib.rs") {
    embed::ReindexResult::Reindexed | embed::ReindexResult::HashSkip => {}
    embed::ReindexResult::Skipped => { /* admission demoted it — do not assume symbols */ }
    other => tracing::warn!(?other, "reindex did not refresh"),
}
```

Exact signatures are pinned in the `contract` module of
[`src/embed.rs`](https://github.com/special-place-ai-heaven/symforge/blob/main/src/embed.rs);
that file is the authoritative reference for this surface.
