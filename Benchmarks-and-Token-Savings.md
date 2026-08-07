# Benchmarks and Token Savings

**Rewritten 2026-08-07 against SymForge 10.0.0.**

> **Read this first**
>
> An earlier version of this page claimed "often around 90%+ token reduction" for
> outline and edit-preparation workflows. **That claim had no committed artifact
> behind it and has been removed.** The only rigorous, reproducible measurement
> this project has published found the opposite for its full surface at the
> version it tested. That measurement is below, with its method, its version, and
> what has changed since.

SymForge's product is being trustworthy about what it knows. That applies to its
own numbers first.

## What is actually measured, and where

| Claim | Artifact | Version | Date |
|---|---|---|---|
| Full-surface tool economics and correctness | [`docs/dogfood/2026-07-12-symforge-8.14.0-full-surface-benchmark-report.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/dogfood/2026-07-12-symforge-8.14.0-full-surface-benchmark-report.md) | 8.14.0 | 2026-07-12 |
| `tools/list` payload size | PR [#510](https://github.com/special-place-ai-heaven/symforge/pull/510), pinned by `compact_surface_carries_no_inert_schema_bytes` | 8.22.x | 2026-08-05 |
| Cold `serve` startup phases | [`specs/026-serve-snapshot-restore/spec.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/specs/026-serve-snapshot-restore/spec.md) | 8.22.x | 2026-08-04 |
| CI dependency caching | `CLAUDE.md`, CI gates section | 8.22.x | 2026-08-05 |

Anything not in that table is not a measurement.

## The full-surface benchmark (8.14.0, SFBENCH-1.0)

Ten pinned public repositories outside the SymForge checkout — ripgrep, Flask,
Zod, Cobra, Gson, fmt, Mojo, TypeScript, p-map, and the JSON Schema Test Suite —
totalling 83,909 tracked files and about 410 MB, plus a deterministic fixture
overlay. Tokenized with `tiktoken 0.13.0` / `cl100k_base`. Every input frozen by
hash; the executable identified by SHA-256.

**Schema tax.** The full 36-tool surface measured **17,894 cl100k tokens** of
schema; the compact-3 surface measured **1,163**.

**Correctness-adjusted direct economics.** Across the six happy scenarios that
had both a passing tool result and an information-equivalent, independently
accepted baseline:

| | SymForge | Baseline | Delta |
|---|---:|---:|---|
| Median sum, six equivalent scenarios | 4,032 | 2,262 | **+1,770 (1.78×)** |

Only `get_symbol` saved direct payload in that set (184 versus 490). No tool
demonstrated a verified net saving once the schema was amortized over 20 tasks.

**Correctness.** Of 36 full-surface tools plus the compact facade: 16 pass, 18
fail, 3 unassignable. The most serious was `batch_rename` rewriting nine sites
across four files including three unrelated ones — a fail-closed P0.

**Latency was, and remains, the clear strength.** Read RPCs roughly 0.5–25 ms,
structural mutations roughly 29–43 ms, checkpointing roughly 17 ms, a fresh
`index_folder` roughly 220 ms on the principal fixture overlays.

## What has changed since 8.14.0 — and what has not been re-measured

Twenty-five releases have shipped since that report. Several of its specific
findings have been addressed in code:

- **`batch_rename` fail-closed on ambiguity.** When the index holds two or more
  definitions of a name, bare references are surfaced as uncertain rather than
  written; a qualified reference stays writable only when its immediate qualifier
  matches the resolved target's `impl` owner *and* that owner is unique among the
  candidates. Implemented in `src/protocol/edit.rs`, not merely documented.
- **`edit_plan` no longer degrades a path-shaped target into fuzzy symbol
  matching** — the defect that pointed edits at unrelated files.
- **Schema tax reduced.** Inert `$schema` declarations and `"default": null`
  fields are stripped from both surfaces. Measured over real JSON-RPC stdio:

  | surface | before | after | saved |
  |---|---:|---:|---|
  | full (39 tools) | 90,476 B | 85,349 B | −5,127 B (−5.7%) |
  | compact-3 | 4,971 B | 4,800 B | −171 B (−3.4%) |

- **Admission reasons split**, so a demoted file names its real cause instead of
  reporting eleven unrelated causes as "unsupported language".

> **The honest position**
>
> **SFBENCH-1.0 has not been re-run against 10.0.0.** The fixes above are real
> and independently verified in code, but "the defects the benchmark found were
> fixed" is not the same claim as "the economics reversed". Nobody has measured
> the second. Until someone re-runs the frozen protocol, treat the 8.14.0
> economics as the last measured word on the full surface and the fixes as
> uncounted improvements.

One recommendation from that report was **not** taken: it advised making compact
the installed default. The default is still the full surface, deliberately —
compact's routing overhead and reduced expressiveness cost agents more in
practice than its schema saves. That is a judgement, not a measurement, and it is
stated here as one.

## Startup

Cold `symforge serve` on the SymForge repository itself, release build: about
**9.9 s to listening** — parse 4.60 s, runtime 3.59 s, publication 2.67 s,
trigram 0.61 s. A snapshot restore of the same 916-file / 20 MB index skips the
parse phase entirely and reconciles against disk in the background, serving
immediately with `SnapshotRestore` / `Pending` trust labels. Method and numbers
in `specs/026-serve-snapshot-restore/spec.md`.

## A worked example of re-measuring and reversing

In August 2026 a four-key `Swatinem/rust-cache` configuration was added to CI on
the reasonable theory that caching dependencies would speed up a compile-dominated
job. It was measured and it was **slower**: `rust` 24m57s → 25m36s,
`darwin-serve-port` 2m59s → 4m13s, `embed-build` 2m43s → 2m52s, `embed-musl`
flat. Four jobs, all neutral-to-worse. It was reverted, and the measurement is
recorded so it is not re-attempted from the same theory.

The first explanation written for that result was also wrong and had to be
corrected. The measurement stood; the story about it did not.

That is the standard this page is held to.

## Where SymForge helps, stated without numbers

These are structural properties of the design, not measured savings:

- Symbol lookup and reference tracing happen **in the server**, over an index,
  instead of as a chain of client-side reads.
- A response omits unrelated file content by construction — an outline is not a
  truncated file, it is a different artifact.
- Truncation is disclosed with the real numbers, so an agent never silently acts
  on a partial answer.
- `estimate=true` and `max_tokens` let a caller price a read before paying for it.

## Where it does not help

- Small files. The overhead does not amortize.
- Exact config or document reads, where the literal bytes are the point — use a
  raw read.
- Tasks already narrowed to exact line ranges.
- Prose-only work. The tool surface is a fixed cost paid whether or not you use it.

## Reproducing

The frozen protocol, cases, corpus lock, adjudication spec, and executable
adjudicator live in
[`research/full-surface-benchmark/`](https://github.com/special-place-ai-heaven/symforge/tree/main/research/full-surface-benchmark).
The runbook is `research/full-surface-benchmark/README.md`. `case_complete` means
capture completed — not that the result was correct or economical. Only
adjudicated, correctness-valid evidence may enter a token-savings total.

If you only want a directional read for your own repository, compare total output
sizes for your normal read/grep workflow against the equivalent SymForge workflow
on the same target and task, and say which model tokenized it.
