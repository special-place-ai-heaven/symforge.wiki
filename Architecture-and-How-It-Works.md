# Architecture and How It Works

**Verified against SymForge 10.0.0 on 2026-08-07.**

SymForge is a local-first MCP server for code intelligence. It serves an agent
from a live repository index instead of making the agent assemble context by
reading broad chunks of files.

> **Use this page for**
>
> understanding what SymForge owns, how admission and the index work, and where
> the boundary sits between SymForge, the shell, and the client.

## Runtime diagram

```mermaid
flowchart TD
    accTitle: SymForge runtime architecture
    accDescr: Clients reach SymForge over stdio, HTTP, or in-process. Startup restores a snapshot or cold-loads through the admission scout. The live index backs the tool, read-gate, and edit lanes.

    subgraph Entry["Entry points"]
        MCPC["MCP clients<br/>stdio"]
        HTTPC["MCP clients<br/>Streamable HTTP"]
        EMB["Embedding platform<br/>symforge::embed"]
    end

    subgraph Serving["Serving"]
        STDIO["stdio server<br/>src/protocol"]
        SERVE["symforge serve<br/>src/server — /mcp, /admin"]
        DMN["shared daemon<br/>src/daemon.rs"]
    end

    subgraph Admission["Admission and parsing"]
        SCOUT["metadata-first scout<br/>one disposition per file"]
        SECRET["content policy<br/>src/knowledge"]
        TS["tree-sitter<br/>src/parsing — 25 grammars"]
        KB["knowledge bridge<br/>docs, specs, safe configs"]
    end

    subgraph Index["Live index — src/live_index"]
        LI["LiveIndex<br/>symbols, refs, content, manifest"]
        SIGS["git signals<br/>frecency, co-change, hotspots"]
        SNAPB[".symforge/index.bin"]
        BV["background verify"]
    end

    subgraph Out["Answer and write lanes"]
        TOOLS["tools, resources, prompts<br/>trust envelopes — src/stel"]
        RG["read_gate<br/>admit_disk_read"]
        ED["structural edits<br/>tee, atomic write, reindex"]
    end

    MCPC --> STDIO
    HTTPC --> SERVE
    STDIO --> DMN
    DMN --> LI
    STDIO --> LI
    SERVE --> LI
    EMB --> LI

    SCOUT --> SECRET
    SECRET --> TS --> LI
    SECRET --> KB --> LI
    SIGS --> LI
    SNAPB --> LI
    LI --> SNAPB
    LI --> BV --> LI

    LI --> TOOLS
    TOOLS --> RG
    TOOLS --> ED
    ED --> LI
```

## What SymForge owns

First stop for repository orientation, file outlines, symbol lookup and source
reads, text search with enclosing symbol context, structural AST search, reference
and dependent tracing, changed-file and symbol-diff inspection, blast-radius
analysis, syntax diagnostics, repository-knowledge search and hygiene review, edit
planning, symbol-scoped source edits, and post-edit impact analysis.

It does not replace `cargo`, `npm`, test runners, package managers, Docker,
process control, runtime debugging, OS diagnostics, or literal document reads
where exact prose is the target.

## Core data flow

1. Startup discovers the workspace root and binds it (unless auto-indexing is
   off).
2. **Snapshot fast path**: the persisted `.symforge/index.bin` is offered to a
   single staleness-gated loader. If it is usable, the index rehydrates without
   re-parsing and a background verification reconciles it against disk. If it is
   absent, stale, corrupt, version-mismatched, or bound to a different root, the
   loader returns nothing and the cold path runs unchanged.
3. **Cold path**: a metadata-first scout gives every in-scope file exactly one
   terminal disposition. A multi-gigabyte model or dataset is cataloged by
   metadata and never read.
4. Admitted content crosses the content policy. Secret-bearing files fail closed
   to metadata-only under a versioned detector and are withheld from every
   response, snapshot, and log.
5. Source files parse with tree-sitter extractors; config and document files use
   dedicated extractors; repository prose enters the knowledge lane.
6. Symbols, references, file text, parse diagnostics, and the coverage manifest
   are published into `LiveIndex`.
7. Query tools read from the in-process index. Raw-disk reads route through the
   admission gate.
8. The watcher, `analyze_file_impact`, and reconciliation keep changed files
   fresh.

## The single raw-read gate

Any protocol lane that reopens a repository file *from disk* — rather than
serving bytes already held in the index — routes through `admit_disk_read` in
`src/protocol/read_gate.rs`.

The gate **owns the read**. It classifies the exact buffer it just read and hands
that buffer back only on a permit verdict, so no caller can classify one set of
bytes and then render another. It refuses on:

- the current sensitive-path rule, before reading anything;
- a recorded content demotion on the publication that produced the miss;
- bytes that exceed the scan limit or fail text decoding — these are refused
  *before* content classification so the refusal message can be honest;
- a content-detector verdict on the bytes just read.

Two refusal messages exist, not one, because the recovery action differs:
"withheld by admission" (a policy verdict — reindexing will not change it in the
way you hope) versus "withheld unscanned" (the detector could not inspect these
bytes at all). A missing manifest entry is **not** authorization: it means the
manifest has nothing to say, and the current-bytes classification still applies.

`disk_read_would_refuse` is the no-read prediction used to key advice text, so no
message ever points a caller at a read the gate is certain to refuse. It is
deliberately conservative — a `false` is advice, not authorization.

## Admission reasons that do not lie

A file demoted to metadata-only reports a specific reason. `SkipReason` carries
`SizeCeiling`, `DenylistedExtension`, `SizeThreshold`, `BinaryContent`,
`DependencyLockfile`, `Untracked`, `UnsupportedLanguage`, `GeneratedOutput`,
`PolicyWithheld`, `UnsupportedTextEncoding`, `UnsupportedPath`, `LfsPointer`, and
`Unreadable`.

That list is the fix for a real defect: eleven unrelated dispositions used to
collapse into `UnsupportedLanguage`, so a secret-detector verdict on perfectly
valid TypeScript was surfaced as a positive, wrong claim about the file's
language, and an I/O error looked like a grammar SymForge does not support.

`PolicyWithheld` is deliberately neutral about *which* rule fired. It discloses
that the demotion was a policy one rather than a technical one — a bit the read
gate already answers on request — while keeping path-rule versus content-detector
hidden. Withholding a reason and asserting a false one are not the same thing.

`SkipReason` and `MetadataOnlyReason` are both `#[non_exhaustive]`, because they
are reachable from the semver-public embed facade and will keep gaining variants
as admission gets more honest.

## Main code areas

| Area | Role |
|---|---|
| `src/protocol/` | MCP surface: tool handlers, edit tools, prompts, resources, result metadata, formatting, surface profiles, and the raw-read gate |
| `src/live_index/` | In-memory file/symbol/reference store, queries, search, snapshots and portable artifacts, single-file reindex seam, knowledge bridge, rank signals |
| `src/knowledge/` | Content admission policy, secret detection, knowledge classification, scan limits |
| `src/parsing/` | Tree-sitter integration, language and config extractors, cross-references, diagnostics |
| `src/stel/`, `src/stel_core/` | Token-economics layer: planner, controller, executor, trust envelope, durable ledger, calibration |
| `src/server/` | `symforge serve`: Streamable HTTP `/mcp`, operator dashboard `/admin`, auth and API keys |
| `src/daemon.rs` | Shared local daemon, session routing, backward-compat tool aliases |
| `src/sidecar/` | Local sidecar state, token stats, HTTP handler surfaces |
| `src/cli/` | `init`, `daemon`, `serve`, `setup`, `admin`, `hook`, `trust`, `analytics`, `update` |
| `src/watcher/` | Filesystem watching and reconciliation |
| `src/discovery/` | Project-root discovery, root binding, state placement |
| `src/edit_safety/` | Tee snapshots and edit trust |
| `src/embed.rs` | The semver-public facade for library embedders |
| `src/analytics/` | Local SQLite analytics store and bounded background writer |
| `npm/` | JavaScript launcher and npm packaging tests |

## Design decisions

- **Local-first index.** Source spans depend on exact local bytes, so query
  serving stays in process whenever possible.
- **Snapshots are acceleration, not authority.** `.symforge/index.bin` warms
  startup; current files, watcher events, and reindexing remain the source of
  truth, and a restored index carries `SnapshotRestore` / `Pending` labels until
  background verification finishes.
- **One decision point per policy.** Snapshot staleness is decided solely inside
  the loader, shared by stdio, daemon, and serve. Raw-disk admission is decided
  solely inside the read gate. Content classification happens on the same
  allocation that gets published.
- **Explicit recovery.** Bad parses and stale state surface in `health`. Recovery
  is `validate_file_syntax`, `analyze_file_impact`, `checkpoint_now`, and — when
  the evidence says the snapshot should not be reused — an explicit
  `index_folder` reset.
- **Capability evidence.** Optional ranking and routing features report whether
  they were applied, unavailable, disabled by policy, stale, or falling back.
- **No fake success.** Result metadata distinguishes found, empty, ambiguous,
  invalid, and failure states separately from the human-readable text.

## The reporting invariant

A component may not report success for an operation whose completion it did not
observe. Not "attempted", not "usually works", not "the code path that does it
was called" — observed.

This is a binding rule in this repository, and it exists because six defects
fixed on 2026-08-06 were one defect wearing different clothes, and every one of
them shipped green:

- daemon cleanup deleted a live daemon's discovery records on branches where the
  safety gate *refused* to terminate it, leaving an orphan that kept serving its
  own index while being neither discoverable nor stoppable;
- both re-parse loops discarded a result that can be `Skipped` / `ReadError` /
  `NotFound`, then asserted in a comment that those files had been re-parsed;
- the trust envelope chose its compact form by string comparison against a
  literal every code-navigation caller passed, asserting a currency it never
  measured;
- `index_folder(add:true)` advertised a project name no selector could resolve.

The recurring shape is that **the thing that reports is not the thing that
knows**. When adding any status line, banner, envelope, or success return, the
question to answer is: what did this observe, and what does it emit when the
observation fails?

## Trust envelopes

Query responses open with a machine-readable header so the agent knows how much
to believe the result:

- **Match type** — exact, constrained, or heuristic.
- **Source authority** — current index, disk-refreshed, or worktree target
  (rebased) for routed edits.
- **Parse state** — parsed, partial, or metadata-only for the files involved.
  Metadata-only says exactly that, rather than the misleading "parsed".
- **Completeness** — full, budget-limited, or truncated by a result cap, always
  with the actual numbers.
- **Scope** — what was searched, and which noise classes (vendor, generated,
  tests, personal tooling) were filtered.
- **Evidence anchors** — `file:line` references the agent can jump to.

As of 10.0.0 the compact-versus-loud form of that header is derived from a
measured freshness status at every envelope site.

Truncation is never silent. `ask` extends the same idea to routing: it reports
route confidence (`exact` versus `inferred`), its rationale, and a suggested next
step, and downgrades its own confidence on compound questions rather than
returning a confident false negative.

## Expected-partial parse quarantine

Some valid code trips upstream tree-sitter grammar limitations — for example
TypeScript `import('rxjs').Subscription[]`, or Angular `@if (a > b)` control flow
inside `.html` templates. SymForge separates these *expected* partials from
genuine repository defects in `health`, but only after a proof:

1. Neutralize **only** the suspected construct, token-preservingly (a space
   replaces the offending characters, so adjacent tokens can never fuse).
2. Re-parse the **whole** file.
3. Excuse the file **if and only if** the re-parse is completely clean.

A genuinely broken file that merely contains the known construct stays classified
as an unexpected partial, so real defects cannot hide behind grammar limitations.
Verdicts are memoized by content hash, so repeated `health` calls and render paths
do not re-pay the parse cost.

## Protocol

Built on **rmcp 3.1.0**. `supported_protocol_versions()` is an explicit frozen
allow-list — 2024-11-05, 2025-03-26, 2025-06-18, 2025-11-25, and **2026-07-28** —
so protocol exposure changes only by deliberate edit, never by a dependency bump.

The endpoint is deliberately mixed: a modern strict-metadata half and a legacy
HTTP-200 JSON-RPC half. Static list surfaces (tools, prompts, resources,
templates) carry SEP-2549 cache hints at 1 hour and `Public`; `resources/read` is
pinned `ttl_ms=0` and `Private`.

Evidence attachment happens centrally at the `call_tool` / `read_resource` seam,
so plain-string tools and resource reads disclose the project binding — including
an explicit unbound disclosure when nothing is bound.

Legacy roots binding is on a deletion clock: when rmcp removes the deprecated
Roots API, that path is deleted and clients are directed to `index_folder`.

## Typical agent workflow

1. `health` to confirm index and runtime state.
2. `get_repo_map`, `explore`, or `ask` to orient.
3. `search_symbols`, `search_text`, or `search_files` to narrow.
4. `get_file_context`, `get_symbol`, or `get_symbol_context` to inspect.
5. `search_knowledge` when the answer is a past decision rather than code.
6. `edit_plan` before non-trivial edits.
7. A structural edit tool for source changes.
8. `analyze_file_impact` for touched files, or `index_folder` after broad work.

## Boundary with the shell

SymForge answers "where is the code, what does it reference, and how do I edit
this symbol?" The shell answers "does the project build, do tests pass, what
process is running, and what did the OS do?"
