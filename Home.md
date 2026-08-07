# SymForge Wiki

This wiki is the long-form reference for SymForge. The repository README is the
fast product entry point. The wiki explains how the runtime, tools, supported
inputs, embedding surface, and setup flows work after SymForge is installed.

> **Start here**
>
> Use the repository README for what SymForge is, install, first-run setup, and
> the product overview. Use this wiki when you need operational detail, exact
> tool behavior, or deeper architecture.

**Verified against SymForge 10.0.0 on 2026-08-07.** Claims on these pages are
traced to source in the `main` branch. Where a number is measured, the page
names the artifact, the version, and the date it was measured.

## Current snapshot

- Rust-native, local-first MCP server for AI coding agents. Rust 1.96.0,
  edition 2024.
- **39 MCP tools advertised** on the default full surface. Forty are registered;
  the fortieth is the compact-surface `symforge` facade, which the full profile
  filters out because `symforge_retrieve` is its full-surface equivalent. A
  client reporting 39 is correct.
- Six resources, four resource templates, and seven prompts.
- Built on **rmcp 3.1.0**, serving MCP **2026-07-28** alongside every legacy
  revision back to 2024-11-05, from a frozen allow-list.
- Trust envelopes on query responses: match type, source authority, parse state,
  completeness, scope, and `file:line` evidence anchors.
- **25 tree-sitter grammars** — 19 source languages plus JSON, TOML, YAML,
  Markdown, plain text, and dotenv. GitHub Actions workflow facts on top.
- Two lanes over one index: **code intelligence** and **repository knowledge**
  (docs, specs, plans, safe configs), kept deliberately separate.
- In-process `LiveIndex` is the primary read path. An optional daemon shares
  state across local sessions; `symforge serve` exposes the same surface over
  Streamable HTTP with an operator dashboard at `/admin`.
- Local state lives under `.symforge/`: index snapshot and quarantine, pre-write
  tee copies, idempotency records, optional ranking stores, sidecar metadata,
  optional analytics.
- **Embeddable**: the engine compiles without the server behind a semver-stable
  `symforge::embed` facade, for platforms integrating in-process rather than
  over MCP.
- npm distribution ships prebuilt binaries for Windows x64, Linux x64, macOS
  arm64, and macOS x64 as **optional dependencies**. There is no postinstall
  downloader and no install-time client configuration.

## Use the README for

- what SymForge is and why
- installing through npm
- `symforge init` and client configuration
- the CLI at a glance
- the shape of the product

[Repository README](https://github.com/special-place-ai-heaven/symforge/blob/main/README.md)

## Use the wiki for

- the setup prompt for agents and client rules
- architecture, admission, and data-flow detail
- the complete tool reference
- runtime, daemon, serve, snapshot, and local-state behavior
- the embedding surface for library integrators
- supported languages and repository-intelligence formats
- environment variables and platform-specific setup snippets
- benchmark methodology, and what has and has not been re-measured

## Pages

### Setup and configuration

- [[Agent-Setup-Prompt]]
- [[Environment-Setup-Scripts]]

### Product and architecture

- [[Architecture-and-How-It-Works]]
- [[Runtime-Model]]

### Tooling and capability reference

- [[Tool-Reference]]
- [[Supported-Languages-and-Config-Formats]]

### Integrating SymForge

- [[Embedding-the-Engine]]

### Performance and tradeoffs

- [[Benchmarks-and-Token-Savings]]

> **Rule of thumb**
>
> Let SymForge own semantic code understanding and structural source edits. Let
> the shell own builds, tests, package managers, containers, and runtime process
> work.
