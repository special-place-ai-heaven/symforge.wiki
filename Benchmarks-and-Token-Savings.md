# Benchmarks and Token Savings

**Written for 11.7.0.** This page lists the token and speed measurements the
SymForge repository records, each with its method, version and date, and says
plainly what has not been measured.

> **Read this first**
>
> Almost nothing measured here was taken on 11.x. The only token evidence from
> the 11.x line is one five-pair cohort, dated 2026-10-05, that is
> **inconclusive**: 603,609 fewer tokens in total with SymForge available, but a
> negative paired median, so its predeclared rule returns `NO_WIN`. The only
> positive end-to-end result, 24.8% fewer tokens, was measured on 8.14.1 and its
> own report limits what it proves. No file in the repository supports a general
> percentage, and this page does not state one. An earlier version of this wiki
> claimed "often around 90%+ token reduction"; it had no committed artifact
> behind it and was removed.

SymForge's product is being trustworthy about what it knows. That applies to its
own numbers first.

## What is recorded

| Measurement | Result | Version | Date | Source |
|---|---|---|---|---|
| Ripgrep feature cohort, five alternating pairs, ordinary tools vs stock 40-tool SymForge | Total 603,609 fewer tokens with SymForge available (3,198,434 against 2,594,825, about 18.9%), but paired median **-40,011** and three of five pairs cost more; the predeclared rule (positive total and positive median) returns `NO_WIN` | 11.x line, no release recorded (see below) | 2026-10-05 | [`docs/research/token-optimization-2026-10-05.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/research/token-optimization-2026-10-05.md) |
| End-to-end feature, two paired trials, SymForge enabled and indexed vs disabled | **24.8%** fewer tokens (641,496 per run), 36.2% and 17.1% in the two trials | 8.14.1 | 2026-07-13 | [`research/token-cost/end-to-end-feature-benchmark-2026-07-13.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/research/token-cost/end-to-end-feature-benchmark-2026-07-13.md) |
| Full-versus-compact shakedown, 20 runs | No token or speed comparison: every run failed at least one frozen oracle criterion | 8.14.1 | 2026-07-13 | [`research/token-cost/token-surface-shakedown-report-a019.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/research/token-cost/token-surface-shakedown-report-a019.md) |
| SFBENCH-1.0 full-surface benchmark: schema cost, per-tool correctness, latency | See below | 8.14.0 | 2026-07-12 | [`docs/dogfood/2026-07-12-symforge-8.14.0-full-surface-benchmark-report.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/dogfood/2026-07-12-symforge-8.14.0-full-surface-benchmark-report.md) |
| Cold `symforge serve` startup phases | About 9.9 s to listening on this repository | pre-11.x | 2026-08-04 | [`specs/026-serve-snapshot-restore/spec.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/specs/026-serve-snapshot-restore/spec.md) |

Anything not in that table is not a recorded measurement.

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
- **Schema bytes.** Inert `$schema` and `"default": null` fields are stripped from
  `tools/list` (changelog entry for #510); a unit test fails if they return to the
  compact surface, and the compact-3 payload is pinned at or under 5,000 bytes
  (`src/stel/surface_list.rs`).
- **11.x retrieval work.** The 2026-10-05 file describes byte-verified caller
  declarations, explicit ambiguity and incomplete-coverage reporting, compact
  references that omit declaration bodies, and shortened parameter descriptions
  with no parameter, type or default changes. It states these do not establish a
  net percentage. Other 11.x changes that affect cost are listed in the changelog
  without measurements: a repeat-call notice (11.1.0), a persisted trigram index
  in snapshots, and a knowledge bridge deferred off the restart-restore path
  (11.5.2).
- **Startup.** The 9.9 s cold `serve` figure (parse 4.60 s, runtime 3.59 s,
  publication 2.67 s, trigram 0.61 s) predates the 11.x startup work and was not
  repeated. A snapshot-restored start skips the parse phase and reconciles against
  disk in the background; the spec records the design and that cold figure, and
  describes the stdio restore only as "well under a second".
- **Default surface.** The 8.14.0 report recommended compact as the fresh default.
  The default is still the full surface (`surface_profile_from_env` in
  `src/protocol/surface_probe.rs`); `SYMFORGE_SURFACE=compact` is the opt-in. The
  shakedown above is the only evidence on compact versus full since, and it could
  not compare their cost. `symforge init` pins `full` for most clients and
  `compact` for Claude Desktop; see [[Install-and-Client-Setup]].

## Where the evidence says it does not help

- Tasks where the answer is already one obvious line. The end-to-end report notes
  that indiscriminate full-surface use can lose on tiny tasks, and the 8.14.0
  report found only `get_symbol` saving direct payload before schema cost.
- Prose, specifications and Markdown. The end-to-end report states the benchmark
  covered Rust feature work and does not support using SymForge for prose. Use
  exact reads for docs and config text.
- Sessions where the agent never calls the tools. The 2026-10-05 cohort observed no
  native SymForge call in any session and its result is `NO_WIN`; the file says
  the difference cannot be attributed to native tool use.

## Reproducing

The SFBENCH-1.0 protocol, cases, corpus lock, adjudication spec and executable
adjudicator are in `research/full-surface-benchmark/`; start from its `README.md`.
`case_complete` means capture completed, not that the result was correct or
economical. Only adjudicated, correctness-valid evidence may enter a token-savings
total.

For a directional read on your own repository, compare the total tokens of your
normal read, grep and edit workflow against the equivalent SymForge workflow on
the same task and model, count every turn, and say which tokenizer you used.
