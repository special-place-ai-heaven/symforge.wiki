# Benchmarks and Token Savings

**Written for 12.0.0.** This page lists the token and speed measurements the
SymForge repository records, each with its method, version and date, and says
plainly what has not been measured.

> **Read this first**
>
> No live end-to-end cohort has yet been run on 12.0.0's new Code Mode surfaces
> (`SYMFORGE_SURFACE=code` and `symforge code` / `symforge q`), so no general V12
> net-savings percentage is claimed. On the 40-tool `full` surface, the
> **2026-11-09 product audit** (36 paired runs on 11.11.0 across Sonnet and
> Haiku) showed **39 to 76% less retrieved content and up to 4x fewer calls** on
> caller/reference tracing and symbol lookup, offset by **32 to 535% more
> content** on literal counting and nearby-region reads, for a small
> confound-adjusted mixed-task difference of **2 to 12%** that was not
> distinguishable from run-to-run noise. Earlier measurements are a five-pair
> 11.x cohort (`NO_WIN`, 2026-10-05) and a two-pair 8.14.1 trial (24.8% fewer
> tokens, 2026-07-13). Those findings directly motivated V12's **3,980 B**
> `code` surface (-94.0% upfront schema vs `full`) and single-turn script
> chaining, alongside the standing 5-arm `035-token-benchmark` harness in
> `research/token-benchmark/`.

SymForge's product is being trustworthy about what it knows. That applies to its
own numbers first.

## What is recorded

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/special-place-ai-heaven/symforge/images/symforge-v12-token-savings-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/special-place-ai-heaven/symforge/images/symforge-v12-token-savings-light.svg">
    <img alt="SymForge 12.0.0 Measured Context and Token Savings" src="https://raw.githubusercontent.com/wiki/special-place-ai-heaven/symforge/images/symforge-v12-token-savings-dark.svg" width="100%">
  </picture>
</p>

| Measurement | Result | Version | Date | Source |
|---|---|---|---|---|
| Product audit paired pilot, 36 read-only runs across Sonnet and Haiku, native `Read`/`Grep`/`Glob` vs 40-tool SymForge | **39-76% less content** and up to **4x fewer calls** on caller tracing and symbol fetch; **32-535% more content** on literal counting and multi-region file reads; confound-adjusted price-weighted net **-12% (Sonnet)** and **-2% (Haiku)** (within noise); fixed 40-tool schema measured at **69,295 B (~17.3k tokens)** then (**66,181 B / ~16.5k tokens** in 12.0.0 `full` vs **3,980 B / ~995 tokens** in 12.0.0 `code`) | 11.11.0 (`a7a39c85`) | 2026-11-09 | [`docs/reviews/2026-11-09-product-audit/AUDIT.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/reviews/2026-11-09-product-audit/AUDIT.md) |
| Standing 5-arm `035-token-benchmark` harness (`native`, `mcp_full`, `mcp_compact`, `mcp_code`, `cli_skill`) | Harness and dry-run self-tests run in CI; **no paid live V12 cohort has been committed yet** | 12.0.0 | 2026-11 | [`research/token-benchmark/`](https://github.com/special-place-ai-heaven/symforge/tree/main/research/token-benchmark) |
| Ripgrep feature cohort, five alternating pairs, ordinary tools vs stock 40-tool SymForge | Total 603,609 fewer tokens with SymForge available (3,198,434 against 2,594,825, about 18.9%), but paired median **-40,011** and three of five pairs cost more; the predeclared rule (positive total and positive median) returns `NO_WIN` | 11.x line, no release recorded (see below) | 2026-10-05 | [`docs/research/token-optimization-2026-10-05.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/research/token-optimization-2026-10-05.md) |
| End-to-end feature, two paired trials, SymForge enabled and indexed vs disabled | **24.8%** fewer tokens (641,496 per run), 36.2% and 17.1% in the two trials | 8.14.1 | 2026-07-13 | [`research/token-cost/end-to-end-feature-benchmark-2026-07-13.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/research/token-cost/end-to-end-feature-benchmark-2026-07-13.md) |
| Full-versus-compact shakedown, 20 runs | No token or speed comparison: every run failed at least one frozen oracle criterion | 8.14.1 | 2026-07-13 | [`research/token-cost/token-surface-shakedown-report-a019.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/research/token-cost/token-surface-shakedown-report-a019.md) |
| SFBENCH-1.0 full-surface benchmark: schema cost, per-tool correctness, latency | See below | 8.14.0 | 2026-07-12 | [`docs/dogfood/2026-07-12-symforge-8.14.0-full-surface-benchmark-report.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/dogfood/2026-07-12-symforge-8.14.0-full-surface-benchmark-report.md) |
| Cold `symforge serve` startup phases | About 9.9 s to listening on this repository | pre-11.x | 2026-08-04 | [`specs/026-serve-snapshot-restore/spec.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/specs/026-serve-snapshot-restore/spec.md) |

Anything not in that table is not a recorded measurement.

## The 2026-11-09 product audit

Source: [`docs/reviews/2026-11-09-product-audit/AUDIT.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/reviews/2026-11-09-product-audit/AUDIT.md) and [`evidence/`](https://github.com/special-place-ai-heaven/symforge/tree/main/docs/reviews/2026-11-09-product-audit/evidence), audited on `symforge 11.11.0` (`a7a39c85`).


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/special-place-ai-heaven/symforge/images/symforge-benchmark-audit-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/special-place-ai-heaven/symforge/images/symforge-benchmark-audit-light.svg">
    <img alt="SymForge 2026-11-09 Paired Benchmark Breakdown" src="https://raw.githubusercontent.com/wiki/special-place-ai-heaven/symforge/images/symforge-benchmark-audit-dark.svg" width="100%">
  </picture>
</p>

- **Design.** 36 paired read-only runs on the SymForge repository itself (1,604 indexed files): six tasks, two repetitions per arm on Sonnet and one on Haiku. Arm A used native `Read`/`Grep`/`Glob` only; Arm B used SymForge's 40-tool MCP surface only.
- **Fixed schema overhead.** The 40-tool `tools/list` payload measured **69,295 B (~17,300 tokens at bytes/4)**, 83% of it parameter schema. After schema slimming (#857) and V12's surface split, 12.0.0 measures **66,181 B (~16.5k tokens)** on `full`, **28.2 KB** on `core`, **4.55 KB** on `compact`, **3,980 B (~995 tokens, -94.0% vs `full`)** on `SYMFORGE_SURFACE=code`, and **0 MCP schema bytes** on the `cli_skill` shell lane (`symforge code` / `symforge q`).
- **Where SymForge won.** Caller and reference tracing (`find_references`) and named symbol lookup (`get_symbol`, `search_symbols`) retrieved **39 to 76% less content** and needed **up to 4x fewer tool calls** (on Sonnet T2 caller tracing: 2.0 calls and 3,972 chars vs 8.5 calls and 16,636 chars).
- **Confound-adjusted net.** Native `Read` calls triggered client injection of path-scoped `.claude/rules/*.md` files (~4,165 tokens per run), whereas MCP reads did not. With that confound removed on a price-weighted basis, the SymForge arm was **12% cheaper on Sonnet** and **2% cheaper on Haiku** across the six tasks: a directional difference not distinguishable from noise at this sample size.
- **Why `health`'s "competent-manual equivalent" is an assumed model, not a measurement.** During the audit session `health` printed `"Efficiency: 2.5x (60% reduction)"` while the paired benchmark runs actually retrieved 32% less content overall (8% on Sonnet, 52% on Haiku). `health`'s figure compares served tokens against an assumed 50-line by 80-character windowed file read per hit (`src/index_lifecycle/guidance/file_read.rs`, `src/protocol/format.rs`), whereas the real native alternative to a search is often a narrow `Grep`. Treat `health` efficiency numbers as a heuristic against that fixed window assumption, never as an observed A/B saving.
- **How the audit shaped V12.** Four findings drove 12.0.0 directly: cutting upfront schema by 94% via `SYMFORGE_SURFACE=code` (4 tools, 3,980 B) and 100% via `symforge code` / `symforge q`, collapsing multi-call `search -> references -> bodies` chains into one round trip via the embedded pure-Rust `monty` bytecode VM (zero Python runtime), adding `group_by="count"` on `search_text` and default line numbers on `get_symbol`, and moving `get_repo_map`'s knowledge digest behind `include_knowledge=true`.

## The 11.x-line cohort (2026-10-05)

Source: `docs/research/token-optimization-2026-10-05.md`. The file carries its date
in its name.

- **Task.** Add size sorting to ripgrep, frozen at one upstream commit. Ordinary
  tools and a stock full 40-tool SymForge build got identical instructions, model
  settings (`gpt-6-luna`, high reasoning), source, offline dependency seed,
  independent test suite and an 18-check oracle.
- **Score.** Provider input plus output tokens across every response, attempt
  and feedback turn. Cached-input and reasoning subsets are not added twice.
  Missing usage is treated as unknown.
- **Design.** Two pilots (excluded), then five alternating pairs. All 12 sessions
  passed acceptance.
- **Result.** Total 3,198,434 tokens for ordinary tools against 2,594,825 with
  SymForge available: 603,609 fewer, about 18.9%. Paired median saving -40,011
  tokens, unscaled median absolute deviation 64,463, range -104,474 to
  584,779. Three of five pairs cost more with
  SymForge available. The predeclared rule (positive total *and* positive
  median) returns `NO_WIN`.
- **What it does not show.** No native SymForge invocation was observed in any
  of the 12 sessions' MCP lifecycle captures, so this measures the cost of
  *availability* under that workflow, not symbol retrieval. Exact provider-visible
  schema bytes were not captured. The stock arm was not the release candidate.
- **Version.** The file does not record a release number; it is dated
  2026-10-05, during the 11.x line. That date falls between the `v11.5.3` tag
  (2026-10-02) and the `v11.5.4` tag (2026-10-06), and the file names the full
  40-tool surface, which first shipped in 11.4.0 per the changelog. Which build
  the stock arm ran is not recorded.

The same file reports an earlier Dapper candidate that used 1,127,134 tokens
against ordinary tools' 911,108, and states that neither result establishes a
net saving against ordinary tools. Its release work is described as correctness
and retrieval improvements "without a NET-saving claim", and a guided feature
cohort is recorded as unlaunched.

## The end-to-end benchmark (8.14.1, 2026-07-13)

Source: `research/token-cost/end-to-end-feature-benchmark-2026-07-13.md`.

- **Setup.** One feature in the Agent Army Professionals repository (per-plan-item
  research linkage in a pre-coding gate), Codex CLI 0.144.2, `gpt-5.6-sol`, high
  reasoning, SymForge 8.14.1 with its then-36-tool surface. The two arms differed
  only in whether the SymForge MCP server was enabled. Trial order was reversed
  between trials.
- **Score.** `input_tokens + output_tokens` from the host's usage event, with
  cached and reasoning subsets not added twice.
- **Result.** 5,177,394 tokens without SymForge against 3,894,403 with it:
  1,282,991 fewer across two trials, 641,496 per run, 24.8%. Per trial: 36.2% and
  17.1%.
- **Limits, stated by the report.** Two trials and a 19.1-point spread establish
  an observed result for this setup, not a population estimate. Both SymForge arms
  called `index_folder` and then kept using native command and file events, so
  this is "enabled and indexed versus disabled", not proof that explicit
  symbol-aware retrieval caused the saving. A stricter third arm made zero MCP
  calls and was excluded. The data does not support claiming the same figure for
  other projects, features or models.
- **Fixed surface cost, same report.** The real `tools/list` payload measured
  72,757 bytes for the 36-tool surface and 4,581 bytes for compact-3. These were
  not added to session totals; the host counter already includes the context it
  sent.

Read next to the 2026-10-05 cohort, the evidence is mixed: one positive result
with a causal caveat, one inconclusive result (`NO_WIN`) with a different caveat, on different
tasks, hosts, models and versions. Neither supersedes the other.

## The 20-run shakedown (8.14.1, 2026-07-13)

Source: `research/token-cost/token-surface-shakedown-report-a019.md`. The series
was reconnaissance. All 20 runs failed at least one frozen oracle criterion
(the report traces this to oracle design, not only to answer quality), so no
token or speed comparison is drawn from it. What it did record:

| | Full surface | Compact surface |
|---|---:|---:|
| SymForge call failures | 0 | 17 |
| Native read/search fallbacks | 65 | 232 |

The report also records 12 immediate retries across the compact cells and 219
completed SymForge calls in the full cells. It recommends redesigning and
independently validating both task oracles before any confirmatory pilot.

## SFBENCH-1.0 (8.14.0, 2026-07-12)

Source: the 8.14.0 report above, with the frozen protocol, cases, corpus lock and
adjudicator under
[`research/full-surface-benchmark/`](https://github.com/special-place-ai-heaven/symforge/tree/main/research/full-surface-benchmark).
**This was not re-run on 11.x.** The version it tested no longer exists in the
shipped surface: it measured 36 tools, and the default surface is now 40.

- **Corpus.** Ten pinned public repositories (ripgrep, Flask, Zod, Cobra, Gson,
  fmt, Mojo, TypeScript, p-map, the JSON Schema Test Suite) outside the SymForge
  checkout: 83,909 tracked files, 410,204,240 bytes, plus a deterministic fixture
  overlay. Tokenizer `tiktoken 0.13.0`, `cl100k_base`. Inputs frozen by hash.
- **Schema tax.** The full 36-tool surface measured 17,894 cl100k tokens of
  schema; compact-3 measured 1,163.
- **Direct economics.** Across the six happy scenarios that had both a passing
  tool result and an independently accepted baseline, the median sum was 4,032
  tokens for SymForge against 2,262 for the baseline. Only `get_symbol` saved
  direct payload (184 against 490). No tool showed a verified net saving once the
  schema was amortized over 20 tasks.
- **Correctness.** Of the 36 full-surface tools plus the compact facade: 16 pass,
  18 fail, 3 could not be assigned. The most serious failure was `batch_rename`
  rewriting nine sites across four files, three of them unrelated.
- **Latency was the strength.** Most read RPCs took roughly 0.5 to 25 ms,
  structural mutations roughly 29 to 43 ms, checkpointing roughly 17 ms, and a
  fresh `index_folder` roughly 220 ms on the principal fixture overlays.

## What changed since 8.14.0, and what was not re-measured

Several benchmark findings were fixed in code. Fixing a defect is not the same
claim as reversing the economics, and nobody has measured the second.

- **8.14.1 (2026-07-12), per the changelog:** `batch_rename` fails closed on
  ambiguous names; `detect_impact` seeds from body deltas instead of whole files;
  Python relative imports resolve; a matching local selector is accepted; the
  daemon's `reset_calibration` clears its store; the watcher re-syncs its
  generation fence so cold-start indexing self-heals; `validate_file_syntax`
  accepts BOM-prefixed JSON.
- **Today's `batch_rename`.** When the index holds several definitions of a
  name, references it cannot prove belong to the target are listed under
  "Uncertain matches (NOT applied — review manually)" and not written (`src/protocol/edit.rs`).
- **Schema bytes and V12 surfaces.** Inert `$schema` and `"default": null` fields are stripped from `tools/list` (#510), compact-3 is pinned at or under 5,000 B (`src/stel/surface_list.rs`), #857 slimmed `full` from 69,295 B to 66,181 B (~16.5k tokens), and V12 added `SYMFORGE_SURFACE=code` at **3,980 B (~995 tokens, -94.0%)** plus the zero-schema `symforge code` / `symforge q` CLI lanes.
- **11.x and 12.0.0 retrieval work.** Byte-verified caller declarations, explicit ambiguity and incomplete-coverage reporting, compact references, `search_text(group_by="count")`, line numbers on `get_symbol`, opt-in `include_knowledge` on `get_repo_map`, a repeat-call notice (11.1.0), persisted trigram snapshots, and V12's single-turn `code_execute` / `symforge code run` chaining all target the round-trip and per-call overhead measured in the 2026-11-09 audit. None of those fixes by itself is a measured whole-task net percentage on 12.0.0.
- **Startup.** The 9.9 s cold `serve` figure (parse 4.60 s, runtime 3.59 s, publication 2.67 s, trigram 0.61 s) predates the 11.x/12.x startup work and was not repeated. A format-11 snapshot restore skips the parse phase and reconciles against disk in the background.
- **Default surface.** The default MCP surface remains `full` (40 tools); `SYMFORGE_SURFACE=code` (4 tools), `SYMFORGE_SURFACE=core` (13 tools), and `SYMFORGE_SURFACE=compact` (3 tools) are opt-in, and shell-capable agents can install `symforge-code/SKILL.md` with `symforge init --code-skill`. `symforge init` pins `full` for most MCP clients and `compact` for Claude Desktop; see [[Install-and-Client-Setup]].

## Where the evidence says it does not help

- **Literal occurrence counts and nearby windows in one file.** In the 2026-11-09 audit, native `Grep` count mode and a single bounded `Read` beat multiple symbol/search calls by 32 to 535% on content (V12 added `search_text(group_by="count")` and single-turn `code_execute` chaining to narrow this, unmeasured in a fresh cohort).
- **Tasks where the answer is already one obvious line.** Indiscriminate full-surface use loses when upfront schema or extra turns dominate a tiny payload.
- **Prose, specifications and Markdown.** Use `search_knowledge` only when recovering unknown doc evidence across a repo; use exact file reads when literal wording of a known doc or config is the target.
- **Sessions where the agent never calls the tools.** The 2026-10-05 cohort observed no native SymForge call in any session and returned `NO_WIN`; paying a 40-tool upfront schema without calling the server is pure overhead.
- **Path-scoped client rules.** Reads and edits through SymForge MCP tools do not trigger path-scoped client rule globs (such as `.claude/rules/*.md` with `paths:`); keep project-wide invariants in root `CLAUDE.md` / `AGENTS.md` or open at least one file natively.

## Reproducing

### Standing 5-arm benchmark (`research/token-benchmark/`)

`research/token-benchmark/` (`specs/035-token-benchmark/spec.md`) is the standing CI-tested harness built after the 2026-11-09 audit. It evaluates 24 tasks across four pinned repositories (`ripgrep`, `flask`, `cobra`, `zod`) with executable oracles, rule-sentinel tracking, and a predeclared acceptance gate across five arms (evaluated across Anthropic and OpenAI model configurations in `config.json`):

1. **`native`** (arm `a`): native `Read`/`Grep`/`Glob`/shell tools only.
2. **`mcp_full`** (arms `b` steered / `c` unsteered): 40-tool MCP surface.
3. **`mcp_compact`**: 3-tool `SYMFORGE_SURFACE=compact` surface.
4. **`mcp_code`** (arm `d`): 4-tool `SYMFORGE_SURFACE=code` surface (`code_search`, `code_execute`, `symforge_edit`, `status`).
5. **`cli_skill`** (arm `e`): zero-MCP shell skill (`symforge code` and `symforge q` via `symforge init --code-skill --skill-only`).

CI runs the harness's unit and dry-run self-tests on every pull request (`python -m unittest discover -s research/token-benchmark/tests -p 'test_*.py'`). Live V12 5-arm paid runs have not yet been committed, so `samples/dry-run-report.md` remains a synthetic format check only.

### Historical SFBENCH-1.0 (`research/full-surface-benchmark/`)

The 8.14.0 SFBENCH-1.0 protocol, cases, corpus lock, adjudication spec and executable adjudicator remain in `research/full-surface-benchmark/`. `case_complete` means capture completed, not that the result was correct or economical; only adjudicated, correctness-valid evidence may enter a token-savings total.

For a directional read on your own repository, compare the total tokens of your
normal read, grep and edit workflow against the equivalent SymForge workflow on
the same task and model, count every turn, and say which tokenizer you used.
