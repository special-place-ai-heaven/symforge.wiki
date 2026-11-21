# Development

> **Use this page for**
>
> building SymForge from source, running the same checks CI runs, and
> understanding how a change reaches a release. Audience: human contributors.

## Toolchain

The toolchain is pinned by
[`rust-toolchain.toml`](https://github.com/special-place-ai-heaven/symforge/blob/main/rust-toolchain.toml):
Rust 1.100.0 with `rustfmt` and `clippy` (as of 12.0.0). `rustup` resolves the pin
automatically on first `cargo` use. The crate is edition 2024. The npm wrapper in
`npm/` needs Node.js 18+; CI runs its tests on Node 20.

A cold build compiles 19 tree-sitter C grammars, bundled SQLite, and a vendored
libgit2 (built with CMake), so the first build is long. Later builds are
incremental.

## Build

```bash
cargo build --release          # target/release/symforge
```

Cargo features:

| Feature | Meaning |
|---|---|
| `server` (default) | The MCP server, Code Mode sandbox (`monty`), daemon, sidecar, watcher, and CLI |
| `embed` | The engine-only build for library embedders: parsing, live index, query, and git, with no daemon, sidecar, server, Code Mode sandbox, or CLI. See [[Embedding-the-Engine]] |
| `cbm-spike` | Internal falsifier spike (the resolver under `src/parsing/resolver/`). Not a supported configuration |
| `__test-internals` | Repository-internal test door. Not a supported configuration |

## Test

Run these from the repository root. They are the commands CI runs on every pull
request.

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --lib --bins --tests -- --test-threads=1
cargo test --no-default-features --features embed --lib --tests -- --test-threads=1
cargo bench --bench observed_refresh_gate_v1 -- --test
cargo build --release

cd npm && npm test
```

Two points that are easy to get wrong:

- **Use `--test-threads=1`.** The suite is run serially on purpose.
- **Do not use `cargo test --all-targets` with `--test-threads=1`.** The trailing
  libtest flag is forwarded to every selected binary, and the criterion bench
  target (`observed_refresh_gate_v1`, `harness = false`) rejects it. Select
  `--lib --bins --tests` for the suite and smoke the bench separately with
  `-- --test`, as above.

The golden-replay integration tests read corpora that are not checked in. CI
fetches them with `bash execution/clone_phase0_corpora.sh`; without them those
tests skip.

### Embed builds

The engine-only build is a separate feature set. Run it in its own pass, never
interleaved with the default-feature suite in one `target/` directory:
interleaving feature sets can corrupt build artifacts (`E0786`, "invalid metadata
files").

```bash
cargo build --no-default-features --features embed
cargo clippy --no-default-features --features embed,__test-internals --lib -- -D warnings
cargo test --no-default-features --features embed --lib -- --test-threads=1
cargo test --no-default-features --features embed --test embed_bound_index -- --test-threads=1
```

Why the embed cell is its own gate: with `server` off, every module behind
`#[cfg(feature = "server")]` is absent, so a `#[cfg(test)]` helper whose only
caller lives in one of those modules becomes an unused import and fails
`-D warnings` there while every default-feature check passes. Gate such a helper
with `#[cfg(all(test, feature = "server"))]`.

CI also cross-compiles the embed build to `x86_64-unknown-linux-musl`, because
integrating platforms compile the engine inside musl guests:

```bash
rustup target add x86_64-unknown-linux-musl
sudo apt-get install -y musl-tools
CC_x86_64_unknown_linux_musl=musl-gcc cargo build --no-default-features --features embed --target x86_64-unknown-linux-musl
```

### Long builds

A killed build can leave a corrupted `target/`, and the symptom looks like a code
failure (`E0786`, a rustc internal compiler error, or `can't find crate`). Do not
interrupt a cold build. If you hit one of those errors, delete
`target/debug/incremental`, then try `cargo clean -p symforge`, then a full
`cargo clean`, before suspecting your change. On Windows, a build that dies with
`0xc000012d` has exhausted the virtual-memory commit limit; cap build
parallelism with `-j 8` (or lower).

## CI gates on pull requests

[`ci.yml`](https://github.com/special-place-ai-heaven/symforge/blob/main/.github/workflows/ci.yml)
runs on every pull request and push to `main`. `plan` selects self-hosted Linux
runners (falling back to GitHub-hosted runners for forks, `ci-hosted`, or when
no self-hosted slot is free) and GitHub-hosted Windows shards (`lint`, `1/3`,
`2/3`, `3/3`, or one `all` shard when an idle self-hosted Windows runner is
selected), and skips heavy Rust jobs when no code changed. `ci-result` is the
single required status check aggregating every job.

| Job | What it checks |
|---|---|
| `plan` | Selects Linux and Windows runner labels and detects whether code changed |
| `conventional-commits` | The PR title or pushed commit subject is a conventional-commit subject: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, or `test` |
| `release-version` | Release-Please recovery contract tests (`node --test execution/test_release_please.cjs`), version-sync tests (`python -m unittest discover -s execution -p 'test_*.py'`), standing token-benchmark harness tests (`python -m unittest discover -s research/token-benchmark/tests -p 'test_*.py'`), LF-only index blob check, Feature 020 V11 refreeze and lifecycle traceability checks, and `python execution/version_sync.py check` |
| `lint` | `cargo fmt --check`, single `rmcp` major in `cargo metadata`, and `cargo clippy --all-targets -- -D warnings` |
| `test` (`test-build`) | Builds test binaries, clones phase-0 golden-replay corpora, and runs `cargo nextest run` (process-per-test) plus Feature 020 Slice 0 oracle checks |
| `bench` | `cargo bench --bench observed_refresh_gate_v1 -- --test` smoke check |
| `release-build` | `cargo build --release` and `scripts/verify-tools.cjs` against both fixtures |
| `embed-build` | Engine-only `embed` build, clippy, external consumer check, lib tests, `embed_bound_index`, and embed parity/replay contracts |
| `server-embed-parity` | `cargo clippy --all-targets --all-features -- -D warnings` plus server-and-embed parity and integration tests |
| `embed-musl` | Engine-only `embed` build and clippy cross-compiled to `x86_64-unknown-linux-musl` |
| `advisories` | `cargo deny check advisories` |
| `npm` | `npm test` in `npm/` |
| `windows-native` | 4 shards on GitHub-hosted Windows (`lint`, `1/3`, `2/3`, `3/3`): `cargo fmt --check`, clippy, `cargo check --no-default-features --features embed`, server-and-embed parity tests, and partitioned `cargo nextest run --no-fail-fast` |
| `ci-result` | Requires every upstream job to pass or be skipped by design |

Scheduled and manual (`workflow_dispatch`) runs add `serial-suite` (serial
`cargo test -- --test-threads=1`) and `performance-smoke` (the ignored 1000-file
load test, portable coupling-calibration smoke, and large-file indexing timing
test in `--release`). Full real-repository coupling calibration is
operator-triggered and never part of standard CI.

Two files are pinned by tests, so editing them is a code change:

- `README.md` and `AGENTS.md`: `tests/conformance.rs` asserts that seven exact
  phrases about checkpoint and snapshot recovery appear across the pair. Grep
  `tests/` before restructuring either file.
- `.github/workflows/ci.yml` and `release.yml`: `tests/preventive_runtime_dark_v11.rs`
  holds a whole-file fingerprint of each. A workflow edit must update its
  fingerprint in the same commit.

## Releases

Releases are driven by [Release Please](https://github.com/googleapis/release-please)
on `main`, so commit and PR-title subjects decide the next version. Configuration
is in `.github/release-please-config.json` and `.github/.release-please-manifest.json`;
the release workflow is `.github/workflows/release.yml`.

1. A push to `main` runs the release workflow. It re-verifies the commit
   (version sync, the Rust suite, the embed build, and npm tests) before
   anything is released.
2. Release Please opens a release PR that bumps the version and writes
   `CHANGELOG.md`. The workflow merges that PR, then creates the GitHub release at
   the gated commit.
3. Release binaries are built for **`x86_64-pc-windows-msvc`**
   (`symforge-windows-x64`) and **`x86_64-unknown-linux-gnu`**
   (`symforge-linux-x64`), and attached to the GitHub release alongside the npm
   tarballs. (macOS prebuilt packages are not built; macOS users build from
   source.)
4. The `symforge` crate is published to crates.io and the npm packages (root
   `symforge` plus `symforge-windows-x64` and `symforge-linux-x64`) are
   published to npm after the build and asset upload succeed.

Version fields in `Cargo.toml`, `npm/package.json`, and
`npm/platforms/*/package.json` are updated by Release Please; do not bump them
by hand.

Because the version comes from commit subjects, a malformed squash message can
make a change invisible to Release Please: no changelog entry and no bump, with no
error. For maintainers merging with `gh`, squash-merge and pass an explicit short
body:

```bash
gh pr merge <N> --squash --delete-branch \
  --subject "<conventional PR title> (#<N>)" \
  --body "<one short paragraph, no parentheses, no colon-bearing prose lines>"
```

The default squash body concatenates every inner commit message, and a line shaped
like `word: text` inside it can break the parser for the whole commit.

Related: [[Embedding-the-Engine]], [[Architecture-and-How-It-Works]].
