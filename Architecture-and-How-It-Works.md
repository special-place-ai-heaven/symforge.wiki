# Architecture and How It Works

SymForge is a local-first MCP server for code intelligence. It serves an agent
from a live repository index instead of making the agent assemble context by
reading broad chunks of files.

> **Use this page for**
>
> understanding what SymForge owns, how a request travels from the client to the
> index and back, and what makes the answers trustworthy. For how the process
> behaves while it runs (startup, snapshots, stores, recovery), see
> [[Runtime-Model]].

## What SymForge owns

First stop for repository orientation, file outlines, symbol lookup and source
reads, text search with enclosing symbol context, structural AST search,
reference and dependent tracing, changed-file and symbol-diff inspection,
blast-radius analysis, syntax diagnostics, repository-knowledge search and
hygiene review, edit planning, symbol-scoped source edits, and post-edit impact
analysis.

It does not replace `cargo`, `npm`, test runners, package managers, Docker,
process control, runtime debugging, OS diagnostics, or literal document reads
where exact prose is the target.

## How it works

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 400}}}%%
flowchart TD
    accTitle: SymForge architecture
    accDescr: MCP clients reach the server over stdio or HTTP, embedders call the engine in-process. Startup restores a current-format snapshot or treats an older file as an untrusted seed, then the preventive lifecycle and admission scout feed the live index, which backs the tool, read-gate, and edit lanes.

    subgraph Clients["Clients"]
        MCP["MCP clients\nClaude · Codex · Gemini\nCursor · Grok · Kilo"]
        CLI["Shell agents\nsymforge code / symforge q"]
        LIB["Embedding platforms\nsymforge::embed, no MCP"]
    end

    subgraph Surfaces["Server + CLI surfaces"]
        STDIO["stdio MCP server"]
        HTTP["symforge serve\nStreamable HTTP\n/mcp + /admin"]
        DAEMON["optional shared daemon\nloopback, token auth\n/v1/sessions/id/code-query"]
    end

    subgraph Startup["Index startup"]
        SNAP["format-11 snapshot\nSHA-256 verified, or seed"]
        SCOUT["metadata-first scout\none disposition per file"]
        PARSE["tree-sitter, 19 grammars\n+ 6 text/config parsers"]
        KNOW["knowledge lane\ndocs, specs, safe configs"]
        LIFE["preventive lifecycle\ncandidates, leases, verify"]
    end

    subgraph Core["Live index"]
        IDX["LiveIndex (ArcSwap)\nsymbols, refs, content"]
        SIG["ranking signals\nfrecency, co-change"]
        VERIFY["background verify\nreconcile vs disk"]
    end

    subgraph Lanes["Answer + write lanes"]
        TOOLS["43 registered tools\nfull 40 · core 13 · code 4 · compact 3\ntrust envelopes"]
        CODEMODE["Monty VM (100% Rust, zero egress)\nPython 3.14-subset bytecode\n15 typed read ops"]
        GATE["read_gate\nadmit_disk_read"]
        EDITS["structural edit engine"]
    end

    MCP --> STDIO
    MCP --> HTTP
    STDIO --> DAEMON
    CLI --> DAEMON
    CLI --> CODEMODE
    DAEMON --> IDX
    HTTP --> IDX
    STDIO --> IDX
    LIB --> IDX

    SNAP --> LIFE --> IDX
    SCOUT --> PARSE --> IDX
    SCOUT --> KNOW --> IDX
    SIG --> IDX
    IDX --> VERIFY --> IDX
    IDX --> SNAP

    IDX --> TOOLS
    IDX --> CODEMODE
    TOOLS --> CODEMODE
    CODEMODE --> GATE
    TOOLS --> GATE
    TOOLS --> EDITS
    EDITS --> IDX
```

The read path is deliberately local. Symbol spans depend on the exact bytes in
the current workspace, so SymForge serves from an in-process index whenever it
can. Two consequences matter most:

- **Every raw-disk read goes through one gate.** Any lane that reopens a file
  from disk, rather than serving bytes already in the index, routes through
  `admit_disk_read`. See [The single raw-read gate](#the-single-raw-read-gate).
- **Warm start skips the parse phase only for a current-format snapshot.** The
  stdio path, the daemon, and `symforge serve` consult the persisted snapshot
  through the same loader. A matching format skips the parse and reconciles
  against disk in the background while already serving. Any older format is an
  untrusted seed and confers no authority. See Index lifecycle (V11) on [[Runtime-Model]].

## Surfaces

| Surface | How it is reached | Notes |
|---|---|---|
| stdio MCP server | `symforge` with no subcommand, launched by the client | Answers the handshake at once; the project runtime is built behind it |
| Shared daemon | Started automatically by the stdio server, or `symforge daemon` | One index shared by several sessions; loopback-only by default, bearer token always required (generated when none is configured) |
| Operator server | `symforge serve` | Streamable HTTP at `/mcp`, operator dashboard at `/admin`, default `127.0.0.1:8787` |
| Embedded engine | `symforge::embed` in-process | No MCP, no server modules in the build. See [[Embedding-the-Engine]] |
| Non-MCP CLI query lanes | `symforge code {stubs,idioms,run}` and `symforge q` | Zero upfront MCP schema tokens; pure single-line JSON on `stdout`, attaches to a warm daemon or opens a read-only local index |

All three MCP server surfaces run the same tool, resource, and prompt handlers.
As of 12.0.0, **43 tools** are registered across four advertised profiles:
`full` (default, **40** tools, 6 resources, 4 resource templates, 8 prompts),
`core` (**13** advertised tools with unlisted full-surface tools still callable),
`code` (**4** tools: `code_search`, `code_execute`, `symforge_edit`, `status`;
3,980 B `tools/list`, 2 static resources, 0 templates, 8 prompts), and `compact`
(**3** tools: `symforge`, `symforge_edit`, `status`). When `code_execute`,
`symforge code run`, or `symforge q` runs over the shared daemon, each host read
routes through `/v1/sessions/{id}/code-query`, preserving `ProjectEvidence`
receipts on `_meta`. Tool parameters and Code Mode details are on
[[Tool-Reference]].

When the stdio server finds a project root it opens a daemon session for it,
unless `SYMFORGE_NO_DAEMON` is set to something other than `0` or empty. If
the daemon cannot be reached it falls back to a local in-process index. Mode
details are in Serving modes on [[Runtime-Model]].

## Index startup

The 12.0.0 binary runs the **preventive index lifecycle** introduced in V11:
incomplete observations cannot publish as current, candidates promote only when
complete, and queries run under a lease. There is no switch back to V10
behavior.

1. **Bind a root.** `SYMFORGE_WORKSPACE_ROOT` wins when set and safe; otherwise
   the `.git` walk starts at `CLAUDE_PROJECT_DIR` (when Claude Code exports it)
   or the process working directory. Forbidden or overly broad roots are
   refused, and the server starts unbound. `index_folder` binds later.
2. **Offer the snapshot.** `.symforge/index.bin` goes to one loader shared by
   stdio, daemon, and serve. It restores only a **format-11** snapshot whose
   SHA-256 checksum, secret policy, project identity, source identity, and
   secret-dismissal digest all match. Snapshots below format 11 are peeked from
   the leading varint and refused before full decode, and the cold path runs. A
   V10 format-7 snapshot is copied as an untrusted seed under `.symforge/v11/`
   and left in place until the first snapshot write moves it into
   `.symforge/quarantine/` (see Index lifecycle (V11) on [[Runtime-Model]]);
   other mismatches are quarantined. When `index.bin` is missing, a team
   artifact at `.symforge/index.bin.zst` is tried first.
3. **Cold path: admission scout.** A metadata-first scout gives every in-scope
   file exactly one terminal disposition before anything is read. A
   multi-gigabyte model or dataset is cataloged by metadata and never read.
4. **Content policy.** Admitted bytes cross a versioned secret detector.
   Since 13.0.0 a file with a detected secret stays indexed and searchable:
   answers show the detected value as `*` of the same length and name its line
   and shape. The local snapshot keeps the real contents. The detector knows
   many forms of secrets, but not every one, so an answer without `*` is no
   proof that a file holds no secret.
   text files through 6 dedicated parsers. See
   [[Supported-Languages-and-Config-Formats]].
6. **Knowledge lane.** Docs, specs, plans, ADRs, and safe configs are indexed as
   a scope separate from code, so prose never contaminates symbol or reference
   results.
7. **Publish.** Symbols, references, file text, parse diagnostics, and the
   coverage manifest are published into `LiveIndex` as one generation.

## The live index and ranking signals

`LiveIndex` holds symbols, references, file contents, the trigram index, and the
admission manifest in memory. Query tools read it in process; nothing is
re-parsed per request. The watcher, `analyze_file_impact`, and the edit tools
keep changed files current.

Two ranking signals feed ranking:

- **Frecency** favors files your tool calls actually read, on a 7-day
  half-life. Only the read tools `get_file_context`, `get_file_content`,
  `get_symbol`, and `get_symbol_context` bump it; it does not come from git,
  which only resets it when `HEAD` changes. Discovery tools deliberately never
  bump it: searching for a file is not
  working on it, and self-bumping searches would corrupt the ranking through a
  feedback loop.
- **Co-change coupling** is mined from git history, gated behind an
  anchor-confidence floor, with chore files excluded as anchors.

When a signal is unavailable, stale, or disabled, the response names the reason
and falls back visibly.

## Background verify

A restored snapshot is served immediately but labeled: its load source is
`SnapshotRestore` and its verify state is `Pending` until a background pass
reconciles it against disk. While verification runs, envelopes read
`index (verifying against disk)` instead of `current index`. A path the verify
withheld is refused with an unverified-since-restore notice rather than served
from the snapshot. `checkpoint_now` refuses to persist a restored index whose
verify is pending, running, or failed, because writing it would stamp unverified
rows with current disk mtimes.

## The single raw-read gate

Any protocol lane that fetches repository bytes from outside the in-memory index
routes through [`src/protocol/read_gate.rs`](https://github.com/special-place-ai-heaven/symforge/blob/main/src/protocol/read_gate.rs).
Two object stores are covered, not one:

| Store | Entry points |
|---|---|
| Working tree | `admit_disk_read`, `admit_worktree_text` |
| Git objects | `admit_git_text` |

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 280}}}%%
flowchart LR
    accTitle: Single raw-read gate (admit_disk_read)
    accDescr: Every disk-touching lane—cold index, watcher delta, get_file_content and get_symbol, code_execute and symforge q, and structural edits—routes through admit_disk_read, branching into Permitted bytes, in which detected secret values are shown as asterisks, versus Refused for paths outside the workspace and bytes that cannot be inspected.

    subgraph Callers["Every disk-touching lane"]
        L1["Cold index &\nwatcher deltas"]
        L2["get_file_content &\nget_symbol"]
        L3["code_execute &\nsymforge q\nMonty VM (100% Rust)"]
        L4["Structural edits &\nworktree reads"]
    end

    GATE["admit_disk_read\nowns fetch + root confinement\n+ path & secret detector"]

    PERM["Permitted bytes\ndetected secret values\nshown as *"]
    WITH["Refused\npath outside the workspace\nor bytes that cannot be inspected"]

    L1 --> GATE
    L2 --> GATE
    L3 --> GATE
    L4 --> GATE
    GATE -- "Permit" --> PERM
    GATE -- "Refuse" --> WITH
```

The gate **owns the fetch**. It classifies the exact buffer it just obtained and
hands that buffer back only on a permit, so no caller can classify one set of
bytes and render another. Lanes also state which authority they ride on:
`resolve_generation_bytes` serves only what the index published and never
touches disk, while `observe_disk_beneath` always reads disk, confined beneath
the workspace root.

It refuses on:

- a file that a restored index could not check against the disk yet;
- a path that escapes the root (absolute, `..`, or a symlink resolving outside);
- bytes that exceed the scan limit or fail text decoding, refused before
  content classification so the message stays honest.

A detected secret is not a reason to refuse: the file is answered with that
value shown as `*`.

"Withheld by policy" and "withheld unscanned" are separate messages because the
recovery differs. A missing manifest entry is **not** authorization; the
current-bytes classification still applies. `disk_read_would_refuse` predicts a
refusal without reading, so advice text never points at a read the gate is
certain to refuse; a `false` from it is advice, not authorization.

## Admission reasons that do not lie

A file demoted to metadata-only reports a specific `SkipReason`: `SizeCeiling`,
`DenylistedExtension`, `SizeThreshold`, `BinaryContent`, `DependencyLockfile`,
`Untracked`, `UnsupportedLanguage`, `GeneratedOutput`, `PolicyWithheld`,
`UnsupportedTextEncoding`, `UnsupportedPath`, `LfsPointer`, or `Unreadable`.

That list fixed a real defect: eleven unrelated dispositions used to collapse
into `UnsupportedLanguage`, so a secret-detector verdict on valid TypeScript
surfaced as a wrong claim about the file's language, and an I/O error looked
like a missing grammar. In aggregate catalog counts `PolicyWithheld` stays
neutral. Withholding content and asserting a false language
reason are not the same thing.

## Trust envelopes

Query responses open with a header so the agent knows how much to believe the
result:

| Line | Values |
|---|---|
| `Match type` | exact, constrained, or heuristic |
| `Source authority` | `current index`, `index (verifying against disk)`, `index (UNVERIFIED against disk)`, `disk-refreshed`, or `worktree target (rebased)` for routed edits |
| `Parse state` | parsed, partial, or metadata-only for the files involved |
| `Completeness` | full, budget-limited, or truncated by a result cap, with the real numbers |
| `Scope` | what was searched, and which noise classes (vendor, generated, tests, personal tooling) were filtered |
| `Evidence` | `file:line` anchors the agent can jump to |

On a fully trusted result the first four lines collapse into one `Trust:` line;
`Scope` and `Evidence` always stay. The collapse is decided from the index's own
measured freshness, not from a label the caller passes. It used to be a string
comparison every code-navigation caller satisfied with a literal, which made the
loud form unreachable on the lane agents navigate by. Now a `Verifying` or
`Degraded` index always renders the full header.

Answers say when rows were cut. They do not yet say in every case that files or
uses were left out, so also run a plain text search before you delete code that
looks unused. `ask` reports route confidence (`exact`,
`inferred`, or `fallback`), its rationale, and a next step, and lowers its own confidence on
compound questions instead of returning a confident false negative.

## Machine-readable result status

Alongside the text, tool results carry `_meta` that a client can branch on
without parsing prose. Keys are defined in
[`src/protocol/result_status.rs`](https://github.com/special-place-ai-heaven/symforge/blob/main/src/protocol/result_status.rs):

| `_meta` key | Carries |
|---|---|
| `symforge/result_status` | `outcome_class`: `found`, `not_found`, `ambiguous`, `invalid_request`, `empty_result`, or `internal_failure` |
| `symforge/project_evidence` | Which project served the call: id, name, canonical root, index generation, index state, load source, file and symbol counts |
| `symforge/repeat_notice` | Present only when the repeat-call notice fires. See Repeat-call notice on [[Runtime-Model]] |
| `symforge/withheld` | Present when a file was refused, for example because its contents could not be inspected. Detected secrets are not refused; `secret_findings` lists them with the IDs that `secret_remediate` accepts |

Reads set the MCP error flag only for `invalid_request` and
`internal_failure`; an empty or not-found read is a successful query. Mutations
(the edit tools and `secret_remediate`) set it for every outcome except
`found`, so an edit that changed nothing is never reported as success. Evidence
attaches centrally at the `call_tool` and `read_resource` seam, so plain-string
tools and resource reads disclose the project binding too, including an explicit
unbound disclosure.

## The life of an edit

What happens between "replace this function" and a trustworthy receipt:

```mermaid
sequenceDiagram
    accTitle: Structural edit flow
    accDescr: The agent plans, SymForge resolves and validates the target, snapshots the file, writes atomically, re-reads from disk, re-classifies the bytes, and returns a receipt.
    autonumber
    participant A as Agent
    participant S as SymForge
    participant I as LiveIndex
    participant FS as Workspace or worktree

    A->>S: edit_plan(target)
    S->>I: resolve target, blast radius
    I-->>A: impact + suggested tool sequence

    A->>S: replace_symbol_body(..., [working_directory])
    S->>S: route path (explicit worktree consent)
    S->>I: resolve symbol, validate capability
    S->>FS: tee snapshot under .symforge/tee/
    S->>FS: atomic write (temp, fsync, rename)
    S->>FS: re-read the persisted bytes
    S->>S: look for secrets again
    alt bytes cannot be admitted
        S->>I: evict path from the index
    else admitted, detected values masked
        S->>I: reparse, publish on-disk bytes
    end
    S-->>A: receipt: safety mode, source authority, wrote_to, indexed_path, rerouted
```

- **Validated before disk.** Unknown symbols, ambiguous selectors, and
  unsupported-language targets fail closed with an error naming the problem.
- **Atomic.** The new bytes go to a unique temp file in the same directory, are
  `fsync`ed, and renamed over the target. `if_match` is meant to refuse an edit
  that is based on outdated text. Up to 13.1.15 it does not do so when the edit
  runs through the shared daemon, so read the symbol again right before you
  apply an edit and keep one writer per file.
- **Rebuilt from disk.** The index is rebuilt from the bytes that actually
  landed, never from the in-memory buffer, and those bytes are re-scanned. An
  edit that introduces a detected secret is written as given, and later answers
  show that value as `*`.
- **Worktree routing** is opt-in per call. See
  Worktree-aware editing on [[Runtime-Model]].

## Expected-partial parse quarantine

Some valid code trips upstream tree-sitter grammar limits, for example
TypeScript `import('rxjs').Subscription[]` or Angular `@if (a > b)` control flow
in `.html` templates. `health` separates these *expected* partials from real
defects only after a proof:

1. Neutralize **only** the suspected construct, token-preservingly (a space
   replaces the offending characters, so adjacent tokens cannot fuse).
2. Re-parse the **whole** file.
3. Excuse the file **if and only if** the re-parse is completely clean.

A broken file that merely contains the known construct stays an unexpected
partial. Verdicts are memoized by content hash.

## What makes it different

The decisions that separate SymForge from "grep over MCP". Several have their
own section above; the rest are here.

- **A preventive lifecycle behind the MCP tools.** The agent still calls
  `search_symbols` and `get_file_context`. Incomplete observations cannot
  become current, and an answer not obtained through a current selection is not
  served as a hit. See [Index startup](#index-startup).
- **Trust envelopes on every answer**, with the compact form earned by measured
  freshness. See [Trust envelopes](#trust-envelopes).
- **A gate that owns its read.** See [The single raw-read gate](#the-single-raw-read-gate).
- **Admission reasons that do not lie.** See
  [Admission reasons that do not lie](#admission-reasons-that-do-not-lie).
- **Sound parse quarantine.** See
  [Expected-partial parse quarantine](#expected-partial-parse-quarantine).
- **Ranking signals that cannot inflate themselves.** See
  [The live index and ranking signals](#the-live-index-and-ranking-signals).
- **Worktree-aware edits.** The seven structural edit tools accept an optional
  `working_directory` naming a sibling git worktree (see Worktree-aware editing
  on [[Runtime-Model]] for the list). Supplying it is explicit
  routing consent; SymForge validates the worktree, maps the indexed path into
  it, writes there, and reports `wrote_to`, `indexed_path`, and `rerouted`.
  Parallel agent sessions each edit their own worktree against one shared index.
- **Renames that stay sound on ambiguous names.** `batch_rename` never rewrites
  a same-named symbol it cannot prove belongs to the target. When the index
  holds several definitions of a name, bare references are reported as
  uncertain instead of written. A qualified reference stays writable only when
  its qualifier matches the resolved target's owner and that owner is unique
  among the candidates. This is syntactic qualifier matching, not type
  inference.
- **A daemon that fails closed.** It binds loopback-only by default, requires
  an explicit opt-in plus a warning for anything else, and requires a bearer
  token on every route except `/health`, generating one when none is
  configured. Stale-daemon cleanup refuses to kill what it cannot positively identify
  as its own, and refuses to delete the discovery records of a daemon it
  declined or failed to kill. See Serving modes on [[Runtime-Model]].
- **Repository knowledge as a separate, trust-labeled scope.** Knowledge units
  carry separate lifecycle, authority, code-evidence, and retrieval axes.
  `review_knowledge` calls a current-implementation claim diverged only on
  exact proof (a missing path or symbol, or a structured-value mismatch); age
  and mtime are review signals, never staleness proof; a declared proposal or
  ADR stays labeled intent. Curation is preview-first and writes only the
  `.symforge-knowledge.toml` policy ledger, never your documents.

## Crate doors

The crate has exactly two public doors. Everything the lifecycle knows
(supervisor, candidate pipeline, observer, verification, query leases) sits
behind them.

| Door | Feature | What it is |
|---|---|---|
| `symforge::embed` | `embed` (with `default-features = false`) | Open one `EmbeddedSourceHandle` through `ProcessIndexRuntime`; typed search returns `Claim`s with provenance, refresh returns an `OperationReceipt`, refusals are `SourceRefusalKind`. `symforge::embed::parity` holds additive query contracts versioned separately from the frozen V11 core |
| `symforge::server_api` | `server` (the default) | `run(argv) -> Result<ServerExit, ServerBootstrapError>`. The `symforge` binary is a shim over this door |

The engine-only build compiles parsing, indexing, search, and git without the
daemon, sidecar, protocol server, or CLI. The V10 crate-root modules
(`symforge::live_index`, `::parsing`, authorityless search, snapshot loaders)
are gone. Parameter-level reference: [[Embedding-the-Engine]]. Migration crib:
[docs/migrations/v11-index-lifecycle.md](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/migrations/v11-index-lifecycle.md).

## Protocol

Built on `rmcp 3.10.0`, vendored with a small lifecycle patch
([vendor/rmcp/SYMFORGE-PATCH.md](https://github.com/special-place-ai-heaven/symforge/blob/main/vendor/rmcp/SYMFORGE-PATCH.md)).
Upstream 3.5.1+ handles `server/discover` followed by `initialize` natively; the
vendored 3.10.0 patch fixes three remaining edge cases plus a build-script
issue: pre-lifecycle client notifications (such as `notifications/cancelled`
after a timed-out `discover`) are ignored instead of aborting the server, a
successful `initialize` clears an `inline_protocol_version` latch set by an
earlier `2026-07-28` `_meta` request, `initialize` records the negotiated
protocol version rather than the requested one, and `build.rs` is neutered so
building the dependency never rewrites the host repo's `core.hooksPath`.
`supported_protocol_versions()` is a frozen allow-list (2024-11-05, 2025-03-26,
2025-06-18, 2025-11-25, and 2026-07-28), so protocol exposure changes only by
deliberate edit, never by a dependency bump.

Static list surfaces (tools, prompts, resources, templates) carry SEP-2549 cache
hints at 1 hour and `Public`; `resources/read` is pinned `ttl_ms=0` and
`Private`. Because `tools/list` is `Public`, do not put SymForge instances with
different `SYMFORGE_SURFACE` or `SYMFORGE_TOOLS` settings behind one HTTP origin
with a shared cache.

Binding from client roots (`bind_workspace_from_client_roots`) is on a deletion
clock: when rmcp removes its deprecated Roots API, that path goes and clients
bind with `index_folder`.

## Main code areas

| Area | Role |
|---|---|
| `src/protocol/` | MCP surface: tool handlers, edit tools, prompts, resources, result metadata, formatting, the raw-read gate, the repeat-call tracker |
| `src/codemode/` | Pure-Rust `monty` Python 3.14-subset zero-egress sandbox, 15 typed read operations, stub and idioms renderers, daemon/local read backends |
| `src/index_lifecycle/` | V11 preventive lifecycle: authority, candidates, observer, verification, query leases, the embed handle |
| `src/live_index/` | In-memory store, queries, search, snapshots and team artifacts, rank signals, knowledge bridge |
| `src/knowledge/` | Content admission policy, secret detection and dismissals, knowledge classification and curation |
| `src/parsing/` | Tree-sitter integration, language and config extractors, cross-references, diagnostics |
| `src/stel/`, `src/stel_core/` | Token-economics layer: planner, trust envelope, durable ledger, calibration |
| `src/server/` | `symforge serve`: Streamable HTTP `/mcp`, dashboard `/admin`, auth and API keys |
| `src/daemon.rs` | Shared local daemon, session routing, backward-compat tool aliases |
| `src/sidecar/` | Loopback HTTP sidecar that answers `symforge hook` |
| `src/watcher/` | Filesystem watching and reconciliation |
| `src/discovery/` | Project-root discovery, root binding, admission scout |
| `src/edit_safety/` | Tee snapshots, atomic writes, project-config trust |
| `src/worktree.rs` | Worktree routing for edit tools |
| `src/cli/` | Subcommands; see Commands on [[Install-and-Client-Setup]] |
| `src/embed.rs`, `src/server_api.rs` | The two public crate doors |
| `npm/` | JavaScript launcher and npm packaging |

## Design decisions

- **Local-first index.** Source spans depend on exact local bytes, so query
  serving stays in process whenever possible.
- **Snapshots are acceleration, not authority.** `.symforge/index.bin` warms
  startup; current files, watcher events, and reindexing stay the source of
  truth.
- **One decision point per policy.** Snapshot admission is decided only inside
  the loader, shared by stdio, daemon, and serve. Raw-disk admission is decided
  only inside the read gate. Content is classified on the same allocation that
  gets published.
- **Explicit recovery.** There is no background repair job. Recovery is a
  sequence the operator drives; see Recovery on [[Runtime-Model]].
- **No fake success.** Result metadata separates found, not found, empty,
  ambiguous, invalid, and failure states from the human-readable text.

### The reporting invariant

A component may not report success for an operation whose completion it did not
observe. Not "attempted", not "the code path was called": observed.

The rule exists because six defects fixed on 2026-08-06 were one defect in
different clothes, and every one shipped green: daemon cleanup deleted a live
daemon's discovery records on branches where it had *refused* to terminate it;
two re-parse loops discarded a result that can be `Skipped`, `ReadError`, or
`NotFound` and then called those files re-parsed; the trust envelope chose its
compact form from a literal every caller passed; and `index_folder(add:true)`
advertised a project name no selector could resolve. The shared shape: **the
thing that reports is not the thing that knows.**

## Typical agent workflow

1. `health` or `status` to confirm index and runtime state.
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
