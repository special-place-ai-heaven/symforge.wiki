# Tool Reference

Parameters, output shapes, and a worked call for every SymForge MCP tool, plus the resources, resource templates, and prompts that ship beside them.

**Written against the schemas of the SymForge 12.0.0 binary** (`tools/list`, `resources/list`, `resources/templates/list`, `prompts/list`); descriptions are paraphrased and examples curated. Counts are as of 12.0.0.

> **Use this page for**
>
> the exact parameters and output of a tool you already know you want. To pick a surface or tool, start from [The tool surface](#the-tool-surface) or [Code Mode and CLI](#code-mode-and-cli).
## Reading this page

**Parameters.** `name`* is required. Types are JSON types (`integer`, `boolean`, `string`, `array`). A default appears only where the schema or its description states one. Every optional parameter may be omitted or `null`.

**Examples** are the `arguments` object of a `tools/call`. Placeholders are in `<angle brackets>`.

**Parameters shared by many tools** are listed here once and not repeated per tool unless the tool treats them specially:

| Parameter | Meaning |
|---|---|
| `project` | Open-project ID or unique alias (`symforge serve --project ALIAS=PATH`). Omit for the active or single served project; required when `symforge serve` serves several repositories (except server-wide `status`, `health`, `health_compact`). Local and embedded single-repo servers refuse a non-matching selector. Never a path |
| `projects` | `search_symbols`, `search_text`, `search_files`, `find_references`, `search_knowledge`, `review_knowledge`: an array of project IDs/aliases, or `["*"]` for every open project. Exclusive with `project`; an empty array is rejected. Supported on the shared daemon, and for `search_symbols`, `search_text`, `search_files`, and `find_references` on multi-repo `symforge serve` |
| `max_tokens` | Response token budget. Output truncates at a line boundary; budget-limited output discloses actual versus requested tokens |
| `force_refresh` | `get_file_context`, `get_file_content`, `get_symbol`: bypass the session cache. A repeat read on the same connection can return a cache notice carrying a `symforge_retrieve` hash instead of the bytes |
| `dry_run` | Edit tools: validate and preview, write nothing |
| `idempotency_key` | Edit tools, `index_folder`, `secret_remediate`: same key plus same request replays the stored result; same key plus a different request is a deterministic conflict. Dry runs do not reserve a key |
| `working_directory` | The seven structural edit tools (`replace_symbol_body`, `edit_within_symbol`, `insert_symbol`, `delete_symbol`, `batch_edit`, `batch_insert`, `batch_rename`): absolute path of a sibling git worktree to write into. See [Worktree routing](#worktree-routing) |
| `symbol_line`, `kind` | Disambiguate when several symbols share a name |

### The trust envelope

Read, search, and trace answers open with a header stating how far to trust them:

```text
Trust: constrained (literal) | current index | parsed | full for indexed scope
Scope: repo-wide; tests filter active; generated filter active; vendor filter active
Evidence: line anchors `src/auth.rs:2`, `src/auth.rs:7`, `src/lib.rs:4`
```

Match type (`exact`, `constrained`, `heuristic`), source authority, parse state, completeness, the scope searched, and `file:line` anchors. Some tools print the longer form (`Match type:`, `Source authority:`, `Parse state:`, `Completeness:`, `Scope:`, `Evidence:`) on separate lines. When SymForge cannot answer exhaustively it says so; read the `Completeness` field before concluding that something does not exist.

### Result metadata

Every response also carries MCP `_meta`:

- `symforge/project_evidence`: `canonical_root`, `project_id`, `project_name`, `generation`, `index_state`, `index_files`, `index_symbols`, `load_source`. It lets a client verify which project and index generation answered.
- `symforge/result_status` (tools that report it): `contract_version`, `outcome_class`, and for edits a `status` such as `dry_run_success`. `outcome_class` is one of `found`, `not_found`, `ambiguous`, `invalid_request`, `empty_result`, `internal_failure`. Prefer it to parsing the text when deciding whether a step succeeded.
- `symforge/withheld`: present when a file was refused, for example because its contents could not be inspected. Detected secrets are not refused; `secret_findings` lists them.

## The tool surface

SymForge registers **43 tools** as of 12.0.0 (`33` in `tools.rs`, `7` in `edit_tools.rs`, `1` in `secret_remediate.rs`, and `2` in `code_mode_tools.rs`) and exposes four MCP surface profiles via `SYMFORGE_SURFACE` or `symforge serve --surface`:

| Profile | Advertised tools | `tools/list` size | Dispatch & resource behavior |
|---|---|---|---|
| `full` (default) | **40** | ~66.2 KB (~16.5k tokens) | Filters out `symforge`, `code_search`, and `code_execute`. Serves 6 static resources, 4 resource templates, and 8 prompts |
| `core` (`SYMFORGE_SURFACE=core`) | **13** | ~28.2 KB | Lists `status`, `get_repo_map`, `get_file_context`, `get_file_content`, `search_text`, `search_symbols`, `get_symbol`, `find_references`, `replace_symbol_body`, `edit_within_symbol`, `batch_edit`, `index_folder`, `symforge_retrieve`. Unlisted full-surface tools stay callable by name. Serves 6 resources, 4 templates, 8 prompts |
| `code` (`SYMFORGE_SURFACE=code`) | **4** | 3,980 B (~995 tokens, −94.0% vs `full`) | Lists `code_search`, `code_execute`, `symforge_edit`, `status`. Rejects calls to any other tool at dispatch. Serves 2 static resources (`symforge://tools/catalog`, `symforge://glossary`), 0 resource templates, and 8 prompts. See [Code Mode and CLI](#code-mode-and-cli) |
| `compact` (`SYMFORGE_SURFACE=compact`) | **3** | ~4.55 KB (pinned ≤ 5,000 B) | Lists `symforge`, `symforge_edit`, `status`. Rejects calls to any other tool at dispatch. Serves 6 resources, 4 templates, 8 prompts. See [Compact surface](#compact-surface) |


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/special-place-ai-heaven/symforge/images/symforge-surface-scale-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/special-place-ai-heaven/symforge/images/symforge-surface-scale-light.svg">
    <img alt="SymForge Upfront Schema Cost by Surface Profile" src="https://raw.githubusercontent.com/wiki/special-place-ai-heaven/symforge/images/symforge-surface-scale-dark.svg" width="100%">
  </picture>
</p>

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 280}}}%%
flowchart TD
    accTitle: SymForge 12.0.0 MCP surface profiles and SYMFORGE_TOOLS filter
    accDescr: From 43 registered tools, SYMFORGE_SURFACE selects full (40 tools, 66.2 KB), core (13 tools, 28.2 KB), code (4 tools, 3,980 B), or compact (3 tools, 4,552 B), while SYMFORGE_TOOLS filters the 40 full-surface tools by name or 5 topic groups.

    REG["SymForgeServer\n43 registered tools"] --> SEL{"Surface / allow-list"}

    SEL -- "SYMFORGE_SURFACE=full\n(default)" --> FULL["full: 40 tools (~66.2 KB)\n6 resources · 4 templates · 8 prompts"]
    SEL -- "SYMFORGE_SURFACE=core" --> CORE["core: 13 tools (~28.2 KB)\nunlisted full tools stay callable"]
    SEL -- "SYMFORGE_SURFACE=code" --> CODE["code: 4 tools (3,980 B, -94%)\ncode_search · code_execute\nsymforge_edit · status\nMonty VM (100% Rust)"]
    SEL -- "SYMFORGE_SURFACE=compact" --> COMPACT["compact: 3 tools (4,552 B)\nsymforge · symforge_edit · status"]
    SEL -- "SYMFORGE_TOOLS / --tools\n(overrides SYMFORGE_SURFACE)" --> ALLOW["Per-process allow-list\non the 40 full-surface tools\n5 groups: read · edit · knowledge\nimpact · service"]
```

**Per-process allow-lists (`SYMFORGE_TOOLS` / `symforge serve --tools`).** An operator can filter the 40 full-surface tools with comma-separated tool names or topic groups (`read`, `edit`, `knowledge`, `impact`, `service`). Calls and resources outside the allow-list are refused at dispatch. Setting `SYMFORGE_TOOLS` overrides `SYMFORGE_SURFACE` (`core`, `code`, `compact`, `meta`) and reports the conflict in `status`. Topic groups cut context cost rather than capability boundaries (`index_folder` and `secret_remediate` live in `service`, and `curate_knowledge` lives in `knowledge`).

**Multi-repository `symforge serve --project ALIAS=PATH`.** Repeating `--project ALIAS=PATH` mounts several fixed, non-overlapping repositories on one HTTP server. Calls and resource URIs (`?project=ALIAS`) select a repository by alias; `index_folder` is refused unless `--allow-index-folder` was passed (allowed only with at most one `--project`), and prompts are omitted when serving more than one repository.

Full-surface tools by workflow group (40 tools):

| Group | Tools |
|---|---|
| **Orient** | `health` · `health_compact` · `status` · `get_repo_map` · `explore` · `ask` · `conventions` · `context_inventory` · `investigation_suggest` |
| **Read** | `get_file_context` · `get_file_content` · `get_symbol` · `get_symbol_context` · `inspect_match` |
| **Search** | `search_symbols` · `search_text` · `search_files` · `symforge_retrieve` |
| **Knowledge** | `search_knowledge` · `review_knowledge` · `curate_knowledge` |
| **Trace impact** | `find_references` · `find_dependents` · `what_changed` · `diff_symbols` · `analyze_file_impact` · `detect_impact` · `validate_file_syntax` |
| **Edit** | `edit_plan` · `replace_symbol_body` · `edit_within_symbol` · `insert_symbol` · `delete_symbol` · `batch_edit` · `batch_insert` · `batch_rename` · `symforge_edit` · `secret_remediate` |
| **Index** | `index_folder` · `checkpoint_now` |

## Code Mode and CLI

V12 adds **Code Mode**: an in-process, zero-egress Python 3.14-subset sandbox powered by pure-Rust `monty` (`src/codemode/`), available both as a 4-tool MCP surface (`SYMFORGE_SURFACE=code` or `symforge serve --surface code`) and as zero-schema shell CLI commands (`symforge code` and `symforge q`).

Instead of paying ~16.5k tokens of upfront tool schemas and burning one full-context model round trip per step (`search_symbols` -> `find_references` -> `get_symbol`), the agent inspects typed stubs on demand and chains discovery, filtering, and targeted body reads inside one stateless script.

```mermaid
sequenceDiagram
    accTitle: Single-turn Code Mode execution in Monty Bytecode VM
    accDescr: One stateless script runs inside the pure-Rust Monty bytecode VM with zero OS access, chaining search_symbols, find_references, and get_symbol against LiveIndex and admit_disk_read in Rust RAM before returning one compact JSON result.
    autonumber
    participant Agent as Coding Agent
    participant VM as Monty Bytecode VM (100% Rust, NoOs)
    participant Core as LiveIndex + admit_disk_read (Rust RAM)

    Agent->>VM: code_execute or symforge code run (Python-subset script)
    VM->>Core: search_symbols(query="check_token", kind="fn")
    Core-->>VM: matching SymbolHit list in Rust RAM
    VM->>Core: find_references(name="check_token", kind="call")
    Core-->>VM: RefHit call sites filtered in VM loop
    VM->>Core: get_symbol(targets=top_3) via admit_disk_read
    Core-->>VM: permitted SymbolBody slices (detected secrets masked)
    VM-->>Agent: single compact JSON payload in 1 turn
```

### MCP surface (`SYMFORGE_SURFACE=code`)

Advertises **4 tools** (`3,980 B` `tools/list`, ~995 tokens), **2 static resources** (`symforge://tools/catalog`, `symforge://glossary`), **0 resource templates**, and **8 prompts**. Any `tools/call` naming a tool outside these four is refused at dispatch with `invalid_request`.

| Tool | Purpose | Parameters |
|---|---|---|
| `code_search` | Discover Python read functions and `TypedDict` return types. Omit `query` for a 1-line signature index of all 15 functions | `query` (optional topic or function name), `limit` (integer, default 5 when `query` is set) |
| `code_execute` | Execute one stateless Python 3.14-subset script chaining read-only index queries; returns the final expression as JSON | `code`* (non-empty Python script), `project` (optional open-project ID/alias), `timeout_ms` (integer, default `10000`, clamped `1..=30000`) |
| `symforge_edit` | Structural single-symbol edit facade (preview by default, `apply: true` to write) | Same schema as [`symforge_edit`](#symforge_edit) |
| `status` | Index health and trust-envelope summary | Same schema as [`status`](#status) |

```json
{
  "code": "refs = find_references(name=\"check_token\", kind=\"call\")\ntargets = [{\"path\": r[\"path\"], \"name\": r[\"enclosing_symbol\"]} for r in refs[:3] if r[\"enclosing_symbol\"]]\n{\"call_count\": len(refs), \"callers\": get_symbol(targets=targets)}"
}
```

### The 15 `CodeReadOp` functions

Every host function inside `code_execute` and `symforge code run` is **read-only** and **keyword-only** (`fn(key=value)`; positional arguments raise `TypeError`). Mutating operations cannot be represented in `CodeReadOp`.

| Function | Returns | Purpose |
|---|---|---|
| `search_symbols` | `list[SymbolHit]` | Find symbols by `query`, `kind`, `path_prefix`, `language`, `limit`, `include_tests` (discovery: never bumps frecency) |
| `get_symbol` | `list[SymbolBody]` | Read exact symbol source bodies (`path` + `name`, or batch `targets=[...]`) |
| `find_references` | `list[RefHit]` | Call sites, imports, type usages, or trait implementations (`name`, `kind`, `path`, `symbol_kind`, `symbol_line`, `mode`, `limit`) |
| `find_dependents` | `list[DependentHit]` | Files that import or depend on `path` (`name`, `limit`) |
| `file_context` | `FileContextOut` | File outline, imports, and consumers (`path`, `sections`, `include_tests`, `max_tokens`) |
| `file_content` | `FileContentOut` | Exact UTF-8 lines or slices (`path`, `start_line`, `end_line`, `around_symbol`, `show_line_numbers`, `max_tokens`) |
| `search_text` | `list[TextHit]` | Literal, `regex`, or `structural` AST search (`query`, `path_prefix`, `language`, `include_tests`, `case_sensitive`, `limit`; never bumps frecency) |
| `search_files` | `list[FileHit]` | Ranked file path lookup (`query`, `path_prefix`, `limit`, `resolve`; never bumps frecency) |
| `repo_map` | `RepoMapOut` | Directory and symbol layout (`path`, `detail`, `depth`, `max_files`; never bumps frecency) |
| `symbol_context` | `SymbolContextOut` | Symbol body, callers, callees, type usages, and optional `bundle=True` type definitions |
| `inspect_match` | `InspectMatchOut` | Enclosing symbol, parent chain, and siblings around `path` + 1-based `line` (`context`) |
| `what_changed` | `WhatChangedOut` | Changed files by `uncommitted`, `git_ref`, or `since`, with optional `include_symbol_diff` |
| `diff_symbols` | `DiffSymbolsOut` | Added, removed, and modified symbols between `base` and `target` (`path_prefix`) |
| `detect_impact` | `DetectImpactOut` | Call-graph blast radius from git and working-tree symbol changes (`base_branch`, `depth`, `paths`) |
| `search_knowledge` | `SearchKnowledgeOut` | Admitted Markdown and doc evidence with authority metadata (`query`, `path_prefix`, `authority_scope`, `limit`, `include_archived`) |

### Sandbox isolation, bounds, and admission

- **Zero egress.** `monty` runs a pure-Rust Python 3.14 subset (`for`/`if`/`while`, comprehensions, `def`, slicing, `json`, `re`, `math`) with **no filesystem, network, environment, or subprocess access**. `open(...)` or `import os; os.listdir('.')` fails immediately with `PermissionError` / `ModuleNotFoundError`.
- **Resource bounds (`CodeModeLimits`).** Default `10s` feed duration (hard ceiling `30s`), `64 MiB` heap memory (ceiling `256 MiB`), recursion depth `150` (ceiling `200`), `64` host calls (ceiling `256`), and `16,000` inline UTF-8 output characters (ceiling `256 Ki` chars).
- **Spill-file truncation.** On the CLI and local stdio MCP (`allow_spill_files = true`), outputs exceeding `max_output_chars` truncate cleanly inline and write the full lossless JSON payload to a local temp file named in `spill_path` (with `truncated: true` and `total_bytes`). On shared HTTP `symforge serve`, `allow_spill_files` is `false` so remote calls never write temp files on the host.
- **Admission and daemon routing.** Discovery functions never bump frecency. Every file or symbol read still passes through `admit_disk_read`, and detected secret values are shown as `*`. When attached to the shared daemon, queries execute over `/v1/sessions/{id}/code-query`, preserving `ProjectEvidence` receipts on `_meta`; otherwise they fall back to a read-only local `LiveIndex`.

### Non-MCP CLI (`symforge code` and `symforge q`)

Shell-capable coding agents (Claude Code, Codex, OMP) can skip MCP schemas entirely and call the same read engine from the shell. Install the companion skill with `symforge init --code-skill` (or `--skill-only`; see [[Install-and-Client-Setup]]).

- `symforge code stubs [QUERY] [--limit N]`: print the 1-line signature index of all 15 functions, or full `TypedDict` definitions and docstrings matching `QUERY`.
- `symforge code idioms`: print concise one-turn chaining patterns and Monty subset rules.
- `symforge code run (-c <CODE> | <FILE> | -)`: execute a Python script (`--root <PATH>`, `--project <ID>`, `--timeout-ms <MS>`, `--max-calls <N>`, `--max-output-chars <N>`). On Windows, prefer stdin (`symforge code run -`) or a script file for multi-line scripts, because npm's `symforge.cmd` batch shim truncates raw newlines inside `-c`.
- `symforge q <OP> [ARGS_JSON] [-a KEY=VALUE ...] [--args-file <PATH>] [--root <PATH>] [--project <ID>]` (alias `symforge query`): single-shot structured query without Python overhead. `-a key=val` parses JSON numbers, booleans, arrays, and objects or falls back to a plain string for quote-free PowerShell, `cmd.exe`, and bash calls. Also accepts MCP aliases `get_file_context`, `get_file_content`, `get_repo_map`, and `get_symbol_context`.

Both `symforge code run` and `symforge q` emit pure single-line JSON on `stdout`, keep `stderr` empty on structured errors, and exit with code **`1`** whenever `"status": "error"` so shell pipelines and `set -e` never mask failures.

## Orient

**Output shape.** Plain text. `health` and `health_compact` print `Key: value` lines (index status and counts, watcher, admission tiers, runtime identity, sidecar, git-temporal, capabilities, knowledge, curation). `status` prints a `stel status` block (surface, version, wired layers, project root, index readiness). `get_repo_map` prints index counts, a per-directory table, a completeness line, and an opt-in repository-knowledge section (`include_knowledge=true`). These tools do not carry the per-answer trust header; `get_repo_map` states its own completeness (the map is ranked and truncated, so absence from it is not absence from the repo).

### `health`

Full index diagnostic: counts, watcher, parse, admission, runtime identity, sidecar, capabilities, knowledge, and a paged quarantine list. Parameters: `quarantine_limit` (integer, default 10, capped at 1000), `quarantine_offset` (integer, default 0).

```json
{ "quarantine_limit": 25 }
```

### `health_compact`

The essential index, identity, watcher, admission, and token-savings fields only, for tight context budgets. No parameters.

```json
{}
```

### `status`

Trust-envelope and index-health summary. Parameters: `detail` (`compact` | `full` | `projects`; `projects` lists every open project with identity, root, counts, index state, and the home marker), `reset_calibration` (boolean; clears tuned economics constants and estimator samples only, never rebuilds the index).

```json
{ "detail": "projects" }
```

### `get_repo_map`

Orient in an unfamiliar repository. Parameters: `detail` (`compact` default, typically 1-2k tokens; `full` for every-file outlines; `tree` for a browsable tree with per-file stats), `depth` (integer, compact or tree, default 2, max 5), `path` (subtree, default root), `max_files` (full only, default 200), `include_knowledge` (boolean, default false; appends repository knowledge digests).

```json
{ "detail": "tree", "path": "src", "depth": 2 }
```

### `explore`

Concept-driven exploration when you have a topic but not a name. Parameters: `query`*, `depth` (1 default: symbol names, text patterns, files; 2 adds signatures and one hop of dependents; 3 adds call chains and type-dependency edges), `limit` (per category, default 10), `language`, `path_prefix`, `include_noise`, `include_vendor`, `include_personal_tooling` (all default false).

```json
{ "query": "error handling", "depth": 2, "path_prefix": "src/" }
```

### `ask`

A natural-language question routed internally; the answer names the tool it chose, so call that tool directly next time. Parameters: `query`*.

```json
{ "query": "who calls check_token" }
```

### `conventions`

Detect the repository's coding conventions (errors, naming, tests, imports, layout) before writing new code. No parameters.

```json
{}
```

### `context_inventory`

What symbols and files this session has already fetched, with token counts, to avoid re-fetching. No parameters.

```json
{}
```

### `investigation_suggest`

Symbols and files referenced in the session but not yet loaded: the gaps in the current investigation. Parameters: `focus` (string filter).

```json
{ "focus": "authentication" }
```

## Read

**Output shape.** The trust envelope, then content. `get_file_context` returns the outline (`fn check_token L2-4`), the sections you asked for, and a knowledge-evidence block. `get_symbol` returns the source and a footer such as `[fn, lines 2-4, 129 bytes]`. `get_symbol_context` returns the body, then `Callers (n)`, `Callees (n)`, `Type usages (n)`, and the file-level dependency graph. `get_file_content` returns raw bytes.

### `get_file_context`

Start here for any source file: outline, imports, consumers, references, git activity, and knowledge backlinks, before a raw read. Parameters: `path`*, `sections` (array of `outline`, `imports`, `consumers`, `references`, `git`, `knowledge`; omit or empty for all), `include_tests` (boolean, default false), `max_tokens`.

```json
{ "path": "src/auth.rs", "sections": ["outline", "consumers"] }
```

### `get_file_content`

Exact raw content, for docs, config, and whitespace. Select with one of: `start_line` / `end_line` (1-indexed, inclusive), `around_line` or `around_match` with `context_lines` (and `match_occurrence`), `around_symbol` (with `symbol_line`), or `chunk_index` with `max_lines`. `mode` (`lines` | `symbol` | `match` | `chunk`) makes the selection explicit and rejects cross-mode flags. `offset` (0-based count of lines to skip; `start_line = offset + 1`) and `limit` (number of lines; `end_line = offset + limit`) are Read-tool-style aliases and cannot be combined with the other selectors. `show_line_numbers` and `header` (booleans) shape the output. Parameters: `path`*.

```json
{ "path": "docs/design.md", "around_match": "Decision", "context_lines": 5 }
```

### `get_symbol`

Full source and docs of one symbol, or several in one call. Parameters: `name` and `path` (`path` optional: a name alone resolves by exact index search), `kind`, `symbol_line`, `line_numbers` (boolean; prefix body lines with `N: `, default on for bodies over 20 lines), `targets` (array of `{path, name, kind, symbol_line}` or `{path, start_byte, end_byte}`; batch mode, refused with `name` / `path`), `max_tokens` (about 1,000 when unset).

```json
{ "path": "src/auth.rs", "name": "check_token" }
```

### `get_symbol_context`

A symbol's callers, callees, and type usages. Parameters: `name`*, `path` (required with `bundle` or `sections`), `bundle` (boolean; adds the full definitions of every referenced custom type, recursively, for edit preparation), `sections` (array of `dependents`, `siblings`, `implementations`, `git`, `knowledge`; switches to trace mode; an empty array selects all), `verbosity` (`summary` | `signature` | `compact` | `full` default), `file`, `include_tests`, `max_tokens` (bundle budget).

```json
{ "name": "check_token", "path": "src/auth.rs", "bundle": true }
```

### `inspect_match`

Deep-dive one search hit: enclosing symbol, parent, siblings. Parameters: `path`*, `line`* (1-based), `context` (lines, default 3), `sibling_limit` (default 10; `0` hides siblings).

```json
{ "path": "src/lib.rs", "line": 4, "context": 3 }
```

## Search

**Output shape.** The trust envelope, then a count line (`3 matches in 2 files`), then results: `search_text` groups by file or enclosing symbol (`fn check_token (lines 2-4): 1 match`); `search_symbols` lists ranked `kind name (path) [score]` rows in tiers; `search_files` lists ranked paths with scores. A footer may carry a 12-hex CCR hash when output was compressed; redeem it with `symforge_retrieve`.

### `search_symbols`

Find functions and types by name. Omit `query` and pass `kind` or `path_prefix` to browse. Parameters: `query` (case-insensitive substring), `kind` (`fn`, `class`, `interface`, ...), `language`, `path_prefix`, `limit` (default 50, capped at 100), `include_tests`, `include_generated`, `include_vendor`, `include_personal_tooling` (all default false).

```json
{ "query": "check", "kind": "fn", "path_prefix": "src/" }
```

### `search_text`

Code-scoped text search with enclosing-symbol context. Tests and `#[cfg(test)]` modules are excluded unless `include_tests=true` (a hint reports how many were suppressed). Parameters: `query`, `terms` (array, OR semantics), `regex` (regex defaults to case-sensitive), `structural` (ast-grep pattern; see [Structural search](#structural-search)), `case_sensitive`, `whole_word` (literal only), `group_by` (`file` default, `symbol`, `usage`, `names`, or `count` for exact per-file counts plus total), `include_body` (with `group_by="symbol"`, inline enclosing symbol bodies up to budget), `follow_refs` and `follow_refs_limit` (default 3; callers of each enclosing symbol), `ranked`, `context`, `glob`, `exclude_glob`, `path_prefix`, `language`, `limit` (default 50), `max_per_file` (default 5), plus the `include_*` switches.

```json
{ "query": "check_token", "group_by": "symbol", "follow_refs": true }
```

### `search_files`

Locate files by path or filename, ranked. Parameters: `query`, `resolve` (boolean; resolve an ambiguous name to one exact path), `rank_by` (`frecency` or `path+cochange`; see [Ranking](#ranking)), `anchor_path` (co-change pivot), `current_file` (boost local results), `path_prefix`, `limit` (default 20, capped at 50), `debug_ranking`, `include_vendor`, `include_personal_tooling`. `changed_with` is deprecated; use `rank_by="path+cochange"` with `anchor_path`.

```json
{ "query": "routes", "rank_by": "path+cochange", "anchor_path": "src/auth/routes.rs" }
```

### `symforge_retrieve`

Redeem a 12-hex CCR footer hash from a `search_text` or `search_symbols` result to restore truncated output. Not a search. Parameters: `hash`*.

```json
{ "hash": "981a4ebe11f9" }
```

## Knowledge

Repository prose (docs, specs, plans, ADRs, runbooks, agent instructions, safe configs) is a query scope **separate from code**. These tools never surface prose in symbol or reference results and are read-only, except `curate_knowledge` in apply mode, which writes only the repo-owned `.symforge-knowledge.toml` policy ledger. It never edits, moves, or deletes a document.

`source_scope` (`search_knowledge`, `review_knowledge`) selects `current` (default), `worktrees`, `local_refs`, or `all`, composed from one captured source set.

**Output shape.** `search_knowledge` opens with `Trust: exact repository knowledge evidence | publication=... | content=... | source=current | coverage=complete`, then `Source:` and `Derived:` provenance lines, then numbered hits with heading path, quoted text, `content_hash`, `line_range`, and an `authority:` line (lifecycle, domain, code, voice, coverage). `review_knowledge` returns a `review_hash` and dossiers. `curate_knowledge` returns a preview of the ledger mutation, or the apply receipt.

### `search_knowledge`

Search the admitted knowledge corpus with provenance and explicit coverage. Parameters: `query`*, `authority_scope` (`default` | `current` | `intent` | `history` | `all`), `source_scope`, `path_prefix`, `limit`, `max_tokens`.

```json
{ "query": "bearer tokens", "authority_scope": "current", "path_prefix": "docs/" }
```

### `review_knowledge`

Read-only authority-and-hygiene audit. Parameters: `mode`* (`summary` aggregate, `document` one exact document, `remediation` ranked proposals), `path` (required by `document`), `path_prefix`, `source_scope`, `limit` (complete dossiers; default ten, server-bounded), `max_tokens`.

```json
{ "mode": "summary", "path_prefix": "docs/" }
```

### `curate_knowledge`

Preview or apply approved policy mutations for exactly one worktree. Parameters (all five guards required): `project`*, `actions`* (array of `{action_id, mutation}`; a mutation is an `upsert` of a complete entry or a `remove` with `expected_target`, each guarded by the target's `path` and `content_hash`), `if_manifest_digest`*, `if_policy_digest`*, `if_source_review_hash`* (take these from a fresh `review_knowledge`), `apply` (boolean, default `false`, so the default is a preview), `idempotency_key`.

```json
{ "project": "<project-id>", "actions": [{ "action_id": "<from review>", "mutation": { "operation": "remove", "entry_id": "<entry>", "expected_target": { "path": "docs/adr-001.md", "content_hash": "<hash>" } } }], "if_manifest_digest": "<digest>", "if_policy_digest": "<digest>", "if_source_review_hash": "<hash>" }
```

## Trace impact

**Output shape.** `find_references` prints the trust envelope, a reference count, the target-definition candidates, then per-file sites with the enclosing caller (`:7 [AST caller function_item definition L6-8 ...]`); `compact=true` reduces each site to `file:line [kind] in symbol`. `find_dependents` prints `path (N refs: M call, K type_usage, J import)` per file. `what_changed` prints the long-form envelope and the file list. `detect_impact` prints a one-line summary followed by a JSON payload (`changed_files`, `changed_symbols`, `blast_radius` tiered by hop distance, `risk_summary`, `pagination`, `source_filter`).

### `find_references`

Call sites, imports, and type usages of a symbol; best-effort, so dynamic dispatch, macro-generated, and cross-language usages may be missed (the envelope says so). Parameters: `name`*, `path` and `symbol_kind` and `symbol_line` (scope a same-name ambiguity), `kind` (`call` | `import` | `type_usage` | `all` default), `mode` (`references` default | `implementations`), `direction` (implementations only: `trait` | `type` | `auto` default), `compact`, `limit` (files; default 20 and capped at 100 for references, 200 and 500 for implementations), `max_per_file` (default 10, capped at 50).

```json
{ "name": "check_token", "path": "src/auth.rs", "compact": true }
```

### `find_dependents`

File-level graph: which files import this file. Parameters: `path`*, `compact`, `format` (`text` default | `mermaid` | `dot`), `limit` (default 20, capped at 100), `max_per_file` (default 5, capped at 50). Passing `name` with `path` redirects to `find_references`.

```json
{ "path": "src/auth.rs", "format": "mermaid" }
```

### `what_changed`

Changed files by working tree, git ref, or timestamp. Parameters: `uncommitted` (defaults to true when no other mode is given and a repo root exists), `git_ref` (for example `HEAD~5` or `branch:main`), `since` (integer Unix seconds), `include_symbol_diff` (adds a symbol-level diff in ref and uncommitted modes), `code_only`, `language`, `path_prefix`.

```json
{ "git_ref": "HEAD~5", "include_symbol_diff": true, "code_only": true }
```

### `diff_symbols`

Symbols added, removed, or modified between two git refs. Parameters: `base` (default `main`), `target` (default `HEAD`), `compact` (per-file counts), `summary_only` (one aggregate line), `code_only`, `language`, `path_prefix`.

```json
{ "base": "main", "target": "HEAD", "compact": true }
```

### `analyze_file_impact`

After editing a file: re-read it from disk, update the index, report symbol churn and dependents. Parameters: `path`*, `new_file` (index a newly created file), `include_co_changes` (git temporal co-change data), `co_changes_limit` (default 10).

```json
{ "path": "src/auth.rs", "include_co_changes": true }
```

### `detect_impact`

Git blast radius: a base-ref diff merged with uncommitted changes, then call-graph hops from the changed symbols. Requires a git repository. Parameters: `since` (ref to diff against HEAD; the literal `WORKTREE` diffs tracked working-tree changes against HEAD), `base_branch` (default `main`; on a repo without `main`, pass this or `since`), `depth` (default 2; above 5 is clamped to 5 with a footer), `scope` (`symbols` default | `files`), `include_untracked` (default true), `include_data` (JSON/YAML/TOML in the seed; default false).

```json
{ "since": "WORKTREE", "scope": "symbols", "depth": 3 }
```

### `validate_file_syntax`

Syntax diagnostics with line and column locations for supported code and config files. Parameters: `path`*.

```json
{ "path": "Cargo.toml" }
```

## Edit

**Output shape.** Edits validate against indexed structure before anything is written: an unknown symbol, ambiguous selector, or unsupported-language target fails closed with an error naming the problem. A successful or dry-run response is an envelope plus a result line:

```text
Edit safety: structural-edit-safe
Path authority: repository-bound
Source authority: current index
Write semantics: dry run (no writes)
Evidence: symbol anchor `src/auth.rs:6`
[DRY RUN] Would replace `rotate` in src/auth.rs (old: 53 bytes -> new: 47 bytes)
```

`Write semantics` is `dry run (no writes)`, `atomic write + reindex`, or `transactional write + rollback + reindex`. See [Edit behavior](#edit-behavior).

### `edit_plan`

Plan before mutating: finds the symbol or file, counts references, and recommends replace, insert, or batch. Read-only. Parameters: `target`* (a symbol name or file path).

```json
{ "target": "check_token" }
```

### `replace_symbol_body`

Replace a symbol's entire definition; the index resolves the range, no prior read needed. Parameters: `path`*, `name`*, `new_body`*, `if_match` (guard against outdated text; up to 13.1.15 it is not checked when the edit runs through the shared daemon), `dry_run`, `idempotency_key`, `working_directory`, `kind`, `symbol_line`.

```json
{ "path": "src/auth.rs", "name": "rotate", "new_body": "pub fn rotate() -> u32 {\n    check_token(\"x\")\n}", "dry_run": true }
```

### `edit_within_symbol`

Find-and-replace inside one symbol's byte range. Parameters: `path`*, `name`*, `old_text`* (literal), `new_text`*, `replace_all` (default false: first match only), `occurrence` (Nth match, 1-based), `near_line` (match closest to this file line); `replace_all`, `occurrence`, and `near_line` are mutually exclusive.

```json
{ "path": "src/auth.rs", "name": "rotate", "old_text": "\"new\"", "new_text": "\"next\"", "near_line": 7 }
```

### `insert_symbol`

Insert code before or after a named symbol; pass unindented code. Parameters: `path`*, `name`* (the anchor symbol), `content`*, `position` (`before` | `after`, default `after`).

```json
{ "path": "src/auth.rs", "name": "rotate", "position": "after", "content": "pub fn revoke() {}" }
```

### `delete_symbol`

Delete a symbol's definition and nearby blank lines. Parameters: `path`*, `name`*.

```json
{ "path": "src/auth.rs", "name": "revoke", "dry_run": true }
```

### `batch_edit`

Many symbol-addressed edits, across files, atomically: all resolve or none are written. Parameters: `edits`* (array of `{path, name, operation, kind, symbol_line, working_directory}`; `operation` is `{type: "replace", new_body}`, `{type: "insert_before" | "insert_after", content}`, `{type: "delete"}`, or `{type: "edit_within", old_text, new_text}`), plus `dry_run`, `idempotency_key`, `working_directory`.

```json
{ "dry_run": true, "edits": [{ "path": "src/auth.rs", "name": "rotate", "operation": { "type": "edit_within", "old_text": "\"new\"", "new_text": "\"next\"" } }] }
```

### `batch_insert`

Insert the same snippet before or after many symbols. Parameters: `content`*, `position`* (`before` | `after`), `targets`* (array of `{path, name, kind, symbol_line, working_directory}`), `dry_run`, `idempotency_key`, `working_directory`.

```json
{ "position": "before", "content": "// audited", "targets": [{ "path": "src/auth.rs", "name": "check_token" }, { "path": "src/auth.rs", "name": "rotate" }], "dry_run": true }
```

### `batch_rename`

Rename a symbol and update confident references project-wide; uncertain matches are listed for review rather than written. See [Ambiguous renames](#ambiguous-renames). Parameters: `path`*, `name`*, `new_name`*, `code_only` (skip docs and configs), `dry_run`, `idempotency_key`, `working_directory`, `kind`, `symbol_line`.

```json
{ "path": "src/auth.rs", "name": "check_token", "new_name": "verify_token", "dry_run": true }
```

### `symforge_edit`

Single-symbol edit facade: previews by default, commits with `apply: true`. The response names the chosen legacy tool, route confidence, and an economics line, then the usual edit envelope. Parameters: `path`*, `symbol`, `op` (`replace` | `insert_before` | `insert_after` | `edit_within`; insert and edit_within use `symbol` as anchor or scope), `body` (the FULL new item for `replace`, flush-left), `old_text` / `new_text` / `replace_all` (for `edit_within`), `apply` (boolean; omitted or false previews), `if_match` (the current text of the symbol, as a guard against outdated edits; up to 13.1.15 it is not checked when the edit runs through the shared daemon), `idempotency_key`, `intent` (`edit`). `project` and `working_directory` are also accepted but left out of the advertised schema to keep the compact surface small; `working_directory` is forwarded to the edit it routes to.

```json
{ "path": "src/auth.rs", "symbol": "rotate", "op": "replace", "body": "pub fn rotate() -> u32 {\n    check_token(\"x\")\n}", "apply": true }
```

### `secret_remediate`

Preview or apply remediation of a secret that SymForge detected. The answer does not show the detected value. Parameters: `action`* (`externalize` | `encrypt` | `dismiss`), `finding_ids`* (non-empty array of the `id` values that `secret_findings` lists), `scope`* (one path, a list of paths, or the string `"repo"`), `preview` (boolean, default `true`; `false` applies and needs write permission), `idempotency_key`.

```json
{ "action": "externalize", "finding_ids": ["<finding-id>"], "scope": "config/app.env", "preview": true }
```

## Index

### `index_folder`

Open or refresh a directory and make it the active project for this connection. Parameters: `path`* (absolute or relative), `add` (boolean; open without switching; multi-project needs the daemon, and stdio or embed refuses `add: true`), `allow_protected_root` (accepted for compatibility, grants nothing; a protected folder is opened with `SYMFORGE_ALLOW_PROTECTED_ROOT`, see [[Environment-Setup-Scripts]]), `idempotency_key`.

```json
{ "path": "C:/work/other-repo", "add": true }
```

### `checkpoint_now`

Write the in-memory index to `.symforge/index.bin` now, using the same atomic snapshot as shutdown. Parameters: `verify_after_write` (boolean; deserialize the snapshot and fail if it cannot be read back), `export_artifact` (boolean; also export the team bootstrap `.symforge/index.bin.zst` plus `artifact.json`, and add a `*.zst merge=ours` `.gitattributes` hint).

```json
{ "verify_after_write": true }
```

## Resources

Six static resources on `full`, `core`, and `compact` (`symforge://tools/catalog` and `symforge://glossary` only on `code`), all `text/markdown`, as of 12.0.0. `resources/read` returns the same text the matching tool would.

| URI | Returns |
|---|---|
| `symforge://repo/health` | Live health report for the current project runtime (what `health` prints) |
| `symforge://repo/outline` | Compact file-level outline |
| `symforge://repo/map` | Compact directory and symbol map |
| `symforge://repo/changes/uncommitted` | Changed files in the current worktree |
| `symforge://tools/catalog` | Workflow-grouped index of SymForge's tools |
| `symforge://glossary` | Definitions of the surface's own vocabulary: project-target versus within-project filter, intents, base plus overlay, that economy figures are estimates, and status fields |

## Resource templates

Four templates on `full`, `core`, and `compact` (none advertised on `code`), all `text/markdown`. Parameters are query-string variables; omit the ones you do not need.

| URI template | Parameters | Returns |
|---|---|---|
| `symforge://file/context?path={path}&max_tokens={max_tokens}` | `path`, `max_tokens` | File outline plus key external references |
| `symforge://file/content?path={path}&start_line={start_line}&end_line={end_line}&around_line={around_line}&around_match={around_match}&match_occurrence={match_occurrence}&context_lines={context_lines}&show_line_numbers={show_line_numbers}&header={header}` | `path`, `start_line`, `end_line`, `around_line`, `around_match`, `match_occurrence`, `context_lines`, `show_line_numbers`, `header` | Cached file content with an optional line range or contextual excerpt; same selectors as `get_file_content` |
| `symforge://symbol/detail?path={path}&name={name}&kind={kind}` | `path`, `name`, `kind` | Definition body of a symbol in a file |
| `symforge://symbol/context?name={name}&file={file}` | `name`, `file` | Grouped references for a symbol with enclosing annotations |

## Prompts

Eight prompts as of 12.0.0 (omitted when `symforge serve` serves multiple `--project` repositories). Each returns one user message of procedure-oriented instructions naming the SymForge tools to call next, with the project name filled in. On the compact surface the message maps each step onto `symforge` / `symforge_edit` / `status`.

| Prompt | Arguments | Purpose |
|---|---|---|
| `symforge-admin` | none | The running operator dashboard URL, or how to start it with `symforge admin` |
| `symforge-architecture` | `area` | Architecture mapping plan from repo context |
| `symforge-debug` | `error`*, `path` | Debugging plan using call tracing and change analysis |
| `symforge-knowledge-hygiene` | `path_prefix` | Review knowledge evidence and prepare advisory remediation proposals without mutating files |
| `symforge-onboard` | `area` | Codebase onboarding plan for guided exploration |
| `symforge-refactor` | `goal`*, `target` | Refactoring plan with impact analysis |
| `symforge-review` | `focus`, `path` | Code review plan from SymForge context surfaces |
| `symforge-triage` | `symptom`*, `path` | Failure-triage plan from SymForge state |

`*` required.

## Protocol

SymForge is built on `rmcp 3.10.0`, vendored with a lifecycle patch (`vendor/rmcp/SYMFORGE-PATCH.md`), and speaks MCP over **stdio** and over **Streamable HTTP** (`symforge serve`, default `[IP_ADDRESS]:8787`, MCP at `/mcp`, operator dashboard at `/admin`).

- **Revisions.** MCP **2026-07-28** is served alongside every legacy revision back to 2024-11-05 (2024-11-05, 2025-03-26, 2025-06-18, 2025-11-25, 2026-07-28). The advertised set is a frozen allow-list in `supported_protocol_versions()`, so protocol exposure changes only by deliberate edit, never by a dependency bump. Revision 2026-07-28 has no `initialize` handshake. An `initialize` that names 2026-07-28 is answered with `2025-11-25`: rmcp echoes a requested version only when it has a handshake, otherwise it falls back to the server's own version, which SymForge leaves at rmcp's default 2026-07-28 and which also has no handshake, so it picks the newest allow-listed version that has one. `tests/rmcp3_protocol.rs` pins this.
- **Caching.** Static list surfaces carry SEP-2549 cache hints (one hour, `Public`). `resources/read` is pinned uncacheable and `Private`.
- **Mixed-surface deployments.** The `Public` hint on `tools/list` assumes one surface configuration per HTTP origin. If you front SymForge instances with different `SYMFORGE_SURFACE` or `SYMFORGE_TOOLS` settings under a single origin, do not let them share a public cache: one surface's tool schemas would leak to another's clients. The dispatch gate still blocks unauthorized calls; it does not undo the schema disclosure.
- **Vendored lifecycle patch.** Upstream `rmcp` 3.5.1+ handles `server/discover` -> `initialize` natively; the 3.10.0 patch in `vendor/rmcp` ignores pre-lifecycle client notifications (`notifications/cancelled` after a timed-out `discover`), clears `Peer::inline_protocol_version` when `initialize` follows a `2026-07-28` `_meta` opener, records the negotiated protocol version on `initialize`, and keeps `build.rs` from touching the host git repo. It lives in `[patch.crates-io]`, which crates.io installs (`cargo install symforge`) ignore; npm binaries, GitHub Release binaries, and git-checkout builds carry it.

## Compact surface

Setting `SYMFORGE_SURFACE=compact` collapses `tools/list` to three tools. It is a documented escape hatch for token-sensitive setups, **not the default and not recommended for general agent use**. The six resources, four templates, and eight prompts are unchanged.

| Tool | Purpose | Parameters |
|---|---|---|
| `symforge` | Read, search, and navigate through one natural-language request | `query` (the phrase to route; an empty query is rejected as an invalid request), `intent` (optional hint: `orient` `find` `read` `trace` `impact` `edit` `meta` `auto`), `path`, `symbol`, `max_tokens`, `preview`, `project`, `projects` |
| `symforge_edit` | Structural edits behind an economics gate | Same schema as [`symforge_edit`](#symforge_edit) |
| `status` | Index health and trust envelope; names the active surface | Same schema as [`status`](#status) |

```json
{ "query": "who calls check_token", "intent": "trace" }
```

The gate is real enforcement, not hiding: on the compact profile a `tools/call` naming any tool outside these three is rejected at dispatch with an `invalid_request` error. For scale, a test pins the compact `tools/list` payload at or under 5,000 bytes; the full 40-tool payload carries every schema and is not byte-pinned. The repeat-call notice described below is inert on the compact surface.

## Retired names

`trace_symbol` is **retired**. The daemon still routes it and returns an explicit deprecation warning, but generated client allow-lists do not grant it. Use `get_symbol_context` with `sections=[...]` for multi-hop symbol context, or `find_references` for callers, imports, type usages, and implementations.

`detect_changes` is a CBM-compatibility alias: the daemon routes it to `detect_impact` and prepends a deprecation warning.

`repair_index` is intentionally retired, and `get_index_run` and `cancel_index_run` remain retired. No durable run IDs are exposed. The replacement recovery workflow is `health` or `health_compact`, then inspecting `.symforge/quarantine/index-snapshots/`, then an `index_folder` reset when a rebuild is required; see [[Runtime-Model]].

## Ranking

`search_files` ranks path matches by default.

```json
{ "query": "cache", "rank_by": "frecency" }
```

Frecency favors files recently and repeatedly touched, decaying on a 7-day half-life. It is bumped by the commitment read tools (`get_file_context`, `get_file_content`, `get_symbol`, `get_symbol_context`) and never by discovery tools (`search_files`, `search_text`, `search_symbols`), which avoids a feedback loop where searched-but-ignored files drift upward. `SYMFORGE_FRECENCY` unset keeps history in memory for the session; a truthy value persists it to `.symforge/frecency.db`; other values turn collection off (full list on [[Environment-Setup-Scripts]]).

Co-change ranking mines git history and is computed lazily on first request (`SYMFORGE_COUPLING` controls warm-up). When a capability is unavailable, stale, disabled, or still preparing, the response says so with the reason and falls back to path ranking. Use `debug_ranking=true` for the scoring rationale, or set `SYMFORGE_DEBUG_RANKING=1` to default it on.

## Structural search

`search_text` matches AST shapes when `structural=true`: `$NAME` captures one node and `$$$` captures zero or more.

```json
{ "query": "fn $NAME($$$) { $$$ }", "structural": true, "language": "Rust" }
```

## Edit behavior

- Symbol-addressed range resolution, doc-comment aware, with automatic indentation where supported.
- **Tee snapshots.** The pre-write file is preserved under `.symforge/tee/` before an edit lands. Retention is 200 snapshots and 7 days by default (`SYMFORGE_TEE_MAX_COUNT`, `SYMFORGE_TEE_MAX_AGE_DAYS`; `0` disables that pruning).
- **Atomic writes** where the receipt says `atomic write + reindex`.
- **Reindex from disk.** After the write the index is rebuilt from the bytes that landed on disk, never from the in-memory buffer, and those bytes are re-scanned by content admission, so later answers show a detected secret that an edit brought in as `*`.
- **Idempotency.** An optional `idempotency_key` replays the stored result for the same canonical request and conflicts deterministically for a different one.
- **Result status** metadata (`symforge/result_status`, for example `dry_run_success`) where the tool reports it.
- **`edit_plan` does not guess.** A path-shaped target that does not exist, or exists only as metadata, is reported as such rather than degrading into fuzzy symbol matching.

### Ambiguous renames

`batch_rename` never rewrites a same-named symbol it cannot prove belongs to the target. When the index holds two or more definitions of a name, bare and unqualified references are surfaced as *uncertain* rather than written, and a dry run lists confident and uncertain matches in separate sections. A qualified reference stays writable only when its immediate qualifier matches the resolved target's `impl` owner and that owner name is unique among the ambiguous definitions. This is syntactic qualifier matching, not type inference. Names inside string literals, dynamic imports, and macro-generated code can still need a manual search.

### Worktree routing

The seven structural edit tools accept an optional `working_directory` naming a sibling git worktree (`batch_edit` and `batch_insert` also per edit or target; `symforge_edit` accepts and forwards it unadvertised). Supplying it is explicit call-time routing consent: SymForge validates the worktree, maps the indexed path into it, writes there, and appends target evidence to the response (the requested workspace, the actual write target, the indexed path, and whether the edit was rerouted). `SYMFORGE_WORKTREE_AWARE` set to anything other than empty, `1`, `true`, `yes`, `on`, or `explicit` blocks requested routing before any write.

- **Routed edits compound.** When the worktree target has diverged from the indexed copy, the single-symbol edit tools re-read and re-parse the target bytes as the edit base, and the envelope reports `Source authority: worktree target (rebased)`.
- **The index stays truthful.** A routed write never replaces the index entry for the indexed copy with worktree bytes.
- **Batch tools fail closed on divergence.** `batch_edit`, `batch_insert`, and `batch_rename` splice index-resolved byte ranges, so a rerouted batch onto a diverged target refuses, naming the divergence, instead of overwriting earlier routed edits.

## Repeat-call notice

On the stdio session, the third identical serve of `search_symbols`, `search_text`, `get_repo_map`, `find_references`, or `find_dependents` with an unchanged rendered body appends a notice and sets `_meta["symforge/repeat_notice"]`. It reports the repetition and stops; it does not predict that the result cannot change. The Streamable HTTP lane is stateless and never accumulates.

## Practical defaults

- `get_file_context` before reading source files.
- `search_symbols`, `search_text`, or `search_files` before a broad raw scan.
- `get_file_content` for exact docs and config prose.
- `search_knowledge` to recover a past decision from repository prose.
- `edit_plan` before a non-trivial edit, `analyze_file_impact` after it.
- `index_folder` after broad multi-file work or a root change.
