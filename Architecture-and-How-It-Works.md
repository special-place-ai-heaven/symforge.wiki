# Architecture and How It Works

SymForge is a code-native MCP server for semantic code inspection and structural editing.

> **Use this page for**
>
> understanding what SymForge owns, how the index works, and where its boundary is relative to normal shell workflows.

It is intended to own:

- source-code orientation
- source-code search
- symbol and dependency lookup
- post-edit reindexing and impact analysis
- code-review inspection against indexed changes

It is not intended to replace normal shell tools for:

- builds and tests
- package managers
- Docker and process control
- filesystem and environment diagnostics
- literal document reads where exact wording is the point

## Why it helps agents

Without a code index, agents usually:

1. search for a file
2. read a large chunk
3. find an import or call
4. read another file
5. repeat until enough context is assembled

With SymForge, the server resolves symbols, references, and related types first, so the agent gets a focused result instead of raw file sprawl.

## Core model

SymForge maintains a live index of the project:

- source files are parsed with tree-sitter
- config formats use native Rust parsers where available
- symbols are extracted with byte ranges and line ranges
- references and dependency edges are derived from the index
- a file watcher keeps the index current

## Key design decisions

- Symbol-addressed operations
  Edit and lookup tools work from symbol identity, not copied file text.
- Persistent snapshots
  Index state persists at `.symforge/index.bin` for faster restart.
- Shared daemon mode
  Multiple terminal sessions can share one local index.
- Atomic structural edits
  Edit tools resolve ranges server-side, write atomically, and reindex immediately.
- Recovery-first behavior
  Health, reindexing, and impact analysis are part of the intended workflow instead of an afterthought.

## Typical workflow

1. Start with `health`, `get_repo_map`, or `explore`
2. Narrow with `search_symbols` or `search_text`
3. Read focused code with `get_file_context`, `get_symbol`, or `get_symbol_context`
4. Plan edits with `edit_plan`
5. Edit with the symbol-aware edit tools
6. Run `analyze_file_impact` or `index_folder`

## Product boundary

The simplest way to think about SymForge is:

- let SymForge own semantic code understanding
- let the shell own runtime and system work

> **Warning**
>
> SymForge is strongest when the agent does not already know where to look. It is not meant to replace builds, tests, package management, or general terminal automation.
