# Tool Reference

**Verified against SymForge 10.0.0 on 2026-08-07.**

SymForge advertises **39 MCP tools** on its default full surface. Forty are
registered; the fortieth is the compact-surface `symforge` facade, which the full
profile filters out of `tools/list` because `symforge_retrieve` is its
full-surface equivalent. A client reporting 39 tools is correct — do not treat it
as a bug.

Tools are grouped by the job an agent is trying to do.

> **Use this page for**
>
> picking the right tool after SymForge is installed and connected.

## Orientation

| Tool | Purpose |
|---|---|
| `health` | Full index, watcher, parse, admission, runtime identity, sidecar, capability, git-temporal, knowledge, and routing status |
| `health_compact` | Essential index, identity, watcher, admission, and token-savings fields only — for tight context budgets |
| `status` | Trust-envelope and index-health summary with honest economics; also resets STEL calibration on request |
| `get_repo_map` | Bounded repository map with language, file, and symbol summaries |
| `explore` | Concept-driven exploration across symbols, files, and patterns when you have a topic but not a name. `depth=2` adds signatures and callers; `depth=3` adds implementations and type-dependency chains |
| `ask` | Natural-language question routed to the right tool, returning the result plus the route taken, its confidence, and the rationale |
| `conventions` | Detect local coding, test, naming, and error-handling conventions |
| `context_inventory` | What symbols and files have been fetched this session, with token counts |
| `investigation_suggest` | Referenced-but-not-loaded symbols — the gaps in the current investigation |

## Reading

| Tool | Purpose |
|---|---|
| `get_file_context` | Start here for source files: outline, imports, references, consumers, git activity, and knowledge backlinks |
| `get_file_content` | Exact raw content — full file, line ranges, chunks, match excerpts, or symbol excerpts |
| `get_symbol` | Full source of one or more symbols (batch mode supported) |
| `get_symbol_context` | Symbol body plus callers, callees, type dependencies, and edit-prep bundles |
| `inspect_match` | Deep-dive one search match in enclosing symbol context |

Read tools accept `max_tokens` budgets and `estimate=true` for a cost preview
before you spend it. Budget-limited output always discloses the actual versus
requested token count.

## Search

| Tool | Purpose |
|---|---|
| `search_symbols` | Find symbols by name, kind, language, or path prefix; omit the query to browse |
| `search_text` | Text search with enclosing symbol context — literal, OR terms, regex, or structural AST patterns |
| `search_files` | Find and rank paths, resolve ambiguous paths, and optionally rank by frecency or co-change |
| `symforge_retrieve` | Retrieve full output that CCR compressed, by the hash printed in a search or discovery footer |

## Repository knowledge

Repository prose — docs, specs, plans, ADRs, runbooks, agent instructions, and
safe configs — is a **query scope separate from code**. These tools never surface
prose in code symbol or reference results, never bump frecency, and are read-only
except for `curate_knowledge` in apply mode, which writes only a policy ledger.

| Tool | Purpose |
|---|---|
| `search_knowledge` | Exact knowledge evidence with captured source, version, and generation provenance, deterministic authority filtering, bounded bridge previews, and explicit coverage |
| `review_knowledge` | Authority-and-hygiene dossiers in summary, exact-document, or remediation mode: aggregate evidence, bridge records, temporal provenance, eligibility blockers, stable per-source hashes |
| `curate_knowledge` | Preview or apply approved policy mutations for exactly one current worktree. Apply requires fresh review, manifest, policy, and target guards plus durable idempotency and atomic file durability |

`source_scope` selects `current` (default), `worktrees`, `local_refs`, or `all`,
composed from one captured source set.

> **What `curate_knowledge` cannot do**
>
> It only ever writes the repo-owned `.symforge-knowledge.toml` ledger. It never
> edits, moves, or deletes a repository document.

## Impact and change inspection

| Tool | Purpose |
|---|---|
| `find_references` | Call sites, imports, type usages, implementations, and qualified usages |
| `find_dependents` | File-level dependency graph — what imports this file |
| `what_changed` | Changed files by git ref, timestamp, or working tree; optionally with a symbol-level diff |
| `diff_symbols` | Symbol-level diff between git refs |
| `analyze_file_impact` | Reindex one file and report changed symbols and affected dependents |
| `detect_impact` | Merge a base-ref diff with uncommitted changes, then walk the call graph to a bounded hop depth (default 2, max 5). Blast entries are tiered by hop distance; `scope=files` aggregates, `scope=symbols` is the default |
| `validate_file_syntax` | Syntax diagnostics with line and column locations for supported code and config files |

## Editing

| Tool | Purpose |
|---|---|
| `edit_plan` | Inspect impact and recommend an edit sequence before modifying code |
| `replace_symbol_body` | Replace an entire symbol body by name |
| `edit_within_symbol` | Scoped find/replace inside one symbol |
| `insert_symbol` | Insert code before or after a named symbol |
| `delete_symbol` | Delete a symbol and its attached docs |
| `batch_edit` | Apply multiple symbol-scoped edits atomically across files |
| `batch_insert` | Insert before or after multiple symbols |
| `batch_rename` | Rename a symbol and update references project-wide, failing closed on ambiguity |
| `symforge_edit` | Structural edit facade: replace a whole symbol's source by name, previewing by default and committing with `apply:true`; `if_match` guards against a concurrent edit |

`edit_plan` is guarded against a specific failure it used to have: a path-shaped
target that does not exist, or exists only as metadata, no longer degrades into
fuzzy symbol matching. It says so instead of handing back a confident mutation
menu aimed at an unrelated symbol in an unrelated file.

## Indexing and checkpointing

| Tool | Purpose |
|---|---|
| `index_folder` | Reindex a repository from scratch, with an optional `idempotency_key` for safe retries; `add:true` opens an additional project alongside the current one |
| `checkpoint_now` | Atomically write the in-memory index to `.symforge/index.bin`, optionally verifying it reads back. In daemon-proxy mode the checkpoint runs against the daemon's authoritative index, and a degraded local fallback discloses itself in the receipt |

## The compact surface

Setting `SYMFORGE_SURFACE=compact` collapses `tools/list` to three tools:

| Tool | Purpose |
|---|---|
| `symforge` | Read, search, and navigate through one natural-language `intent` parameter |
| `symforge_edit` | Structural edits behind an economics gate |
| `status` | Index health and trust envelope |

This is a documented escape hatch for token-sensitive setups, **not the default
and not recommended for general agent use**. The gate is real enforcement, not
just hiding: on the compact profile, a `tools/call` naming any tool outside the
compact three is rejected at dispatch.

## Retired names

`trace_symbol` is **retired**. The daemon still routes it and returns an explicit
deprecation warning, but generated client allow-lists do not grant it. Use
`get_symbol_context` with `sections=[...]` for multi-hop symbol context, or
`find_references` for callers, imports, type usages, and implementations.

`repair_index`, `get_index_run`, and `cancel_index_run` remain retired. No
durable run IDs are exposed. The replacement recovery workflow is on
[[Runtime-Model]].

## Result status metadata

Tool responses carry machine-readable status metadata where the transport can
carry it, so an agent can distinguish found, not found, ambiguous, invalid
request, empty result, and internal failure. The human-readable text remains,
but prefer the stable status metadata when deciding whether a step succeeded.

## Ranking options

`search_files` ranks path matches by default.

```json
{ "query": "cache", "rank_by": "frecency" }
```

```json
{ "query": "routes", "rank_by": "path+cochange", "anchor_path": "src/auth/routes.rs" }
```

Frecency favors files recently and repeatedly touched through *commitment* tools,
decaying on a 7-day half-life. Discovery tools — `search_symbols`, `search_text`,
`search_files`, `ask`, `explore`, `investigation_suggest` — never bump it, and
`search_files(rank_by="frecency")` reads the signal without creating it. That
avoids a feedback loop where searched-but-ignored files drift upward as if they
had been used.

Co-change ranking mines git history. An anchor must clear a path-confidence floor
before promotion applies, and chore files (lockfiles, changelogs, workflows)
never act as anchors. When a capability is unavailable, stale, disabled, or still
preparing, the response says so with the precise reason and falls back to path
ranking.

Use `debug_ranking=true` for the full scoring rationale, or set
`SYMFORGE_DEBUG_RANKING=1` to default it on.

## Structural search

`search_text` matches AST shapes when `structural=true`.

```text
search_text(query="fn $NAME($$$) { $$$ }", structural=true, language="Rust")
```

`$NAME` captures one AST node. `$$$` captures zero or more nodes.

## Edit behavior

- symbol-addressed range resolution, doc-comment aware
- automatic indentation where supported
- **tee snapshots**: the pre-write file is preserved under `.symforge/tee/`
  before every edit lands
- **atomic writes**: temp file in the same directory, fsync, then rename over
  the target
- **reindex from disk**: after the write, the index is rebuilt from the persisted
  on-disk bytes, never the in-memory buffer, and those bytes are re-classified
  through content admission — an edit that introduces a credential is withheld
  from the index rather than silently published
- optional `idempotency_key`: same key plus same canonical request replays the
  stored result; same key plus a different request is a deterministic conflict.
  Dry runs do not reserve replay state
- result-status metadata and per-operation batch statuses

### Ambiguous renames

`batch_rename` never rewrites a same-named symbol it cannot prove belongs to the
target. When the index holds two or more definitions of a name, bare and
unqualified references are surfaced as *uncertain* rather than written. A
qualified reference stays writable only when its immediate qualifier matches the
resolved target's `impl` owner and that owner name is unique among the ambiguous
definitions. This is Tier-0 syntactic qualifier matching, not type inference.

### Worktree routing

Every edit tool accepts an optional `working_directory` naming a sibling git
worktree. Supplying it is explicit call-time routing consent: SymForge validates
the worktree, maps the indexed path into it, writes there, and the response
self-describes with `wrote_to`, `indexed_path`, and `rerouted`.

- **Routed edits compound.** When the worktree target has diverged from the
  indexed copy, the single-symbol edit tools re-read and re-parse the target
  bytes as the edit base, and the envelope reports
  `Source authority: worktree target (rebased)`.
- **The index stays truthful.** A routed write never replaces the index entry
  for the indexed copy with worktree bytes.
- **Batch tools fail closed on divergence.** `batch_edit`, `batch_insert`, and
  `batch_rename` splice index-resolved byte ranges, so a rerouted batch onto a
  diverged target refuses, naming the divergence, rather than overwriting
  earlier routed edits.

## Prompts

- `symforge-review` — code review planning
- `symforge-architecture` — architecture mapping
- `symforge-triage` — failure triage
- `symforge-onboard` — codebase onboarding
- `symforge-refactor` — refactor planning
- `symforge-debug` — debugging plan
- `symforge-knowledge-hygiene` — review knowledge evidence and prepare advisory
  remediation proposals without mutating files

Each returns procedure-oriented instructions and resource links telling the agent
which SymForge tools to call next.

## Resources

Static resources:

- `symforge://repo/health`
- `symforge://repo/outline`
- `symforge://repo/map`
- `symforge://repo/changes/uncommitted`
- `symforge://tools/catalog` — workflow-grouped index of SymForge's tools
- `symforge://glossary` — legend for the surface's own vocabulary (trust
  envelopes, dispositions, capability states)

Resource templates:

- `symforge://file/context?path={path}&max_tokens={max_tokens}`
- `symforge://file/content?path={path}&start_line=...&end_line=...&around_line=...`
- `symforge://symbol/detail?path={path}&name={name}&kind={kind}`
- `symforge://symbol/context?name={name}&file={file}`

Static list surfaces carry SEP-2549 cache hints (1 hour, `Public`).
`resources/read` is pinned uncacheable and `Private`.

> **Mixed-surface deployments**
>
> The `Public` cache hint on `tools/list` assumes one surface configuration per
> HTTP origin. If you front a full-surface and a compact-surface SymForge under a
> single origin, do not let them share a public cache: full-surface tool schemas
> would leak to compact-deployment clients. The dispatch gate still blocks those
> calls — but it does not undo the schema disclosure.

## Practical defaults

- Use `get_file_context` before reading source files.
- Use `search_symbols`, `search_text`, or `search_files` before broad raw scans.
- Use `get_file_content` for exact docs and config prose.
- Use `search_knowledge` to recover a past decision or rule from repository prose.
- Use `edit_plan` before non-trivial edits.
- Use `analyze_file_impact` after targeted edits.
- Use `index_folder` after broad multi-file work or a root change.
