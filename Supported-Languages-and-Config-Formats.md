# Supported Languages and Config Formats

> **Use this page for**
>
> checking whether a file type is indexed, what SymForge extracts from it, and
> how safely it can be edited.

SymForge parses **19 languages with tree-sitter grammars** and reads **6 text and
config formats with native parsers**: **25 grammars** in total, one `LanguageId`
variant each (`src/domain/index.rs`; counts as of 12.0.0).
`symforge::embed::engine_info()` returns the same list at runtime as compile-time
constants. See [[Embedding-the-Engine]].

## Language table

Source languages (tree-sitter, in `LanguageId` declaration order):

| Language | Extensions | Parser crate | Symbols extracted | References extracted |
|---|---|---|---|---|
| Rust | `.rs` | `tree-sitter-rust` | fn, method (fn inside `impl`), struct, enum, trait, impl, mod, const, static, type alias, macro definitions, names declared by module-level macro invocations | calls, imports, type usage, `impl Trait for`, macro use, `const`/`static` value reads |
| Python | `.py` | `tree-sitter-python` | classes, functions | calls, imports (including relative), type usage, implements |
| JavaScript | `.js` `.jsx` | `tree-sitter-javascript` | functions, classes, methods, fields, top-level `const`/variables | calls, imports |
| TypeScript | `.ts` `.tsx` | `tree-sitter-typescript` (TypeScript grammar for `.ts`, TSX grammar for `.tsx`) | functions, classes (including abstract), methods, interfaces, type aliases, enums, namespaces/modules, fields, `const`/variables | calls, imports, type usage, implements |
| Go | `.go` | `tree-sitter-go` | functions, methods, structs, interfaces, other types, `const`, `var` | calls, imports, type usage |
| Java | `.java` | `tree-sitter-java` | classes (including records), interfaces (including annotation types), enums, methods, constructors, fields | calls, imports, type usage, implements |
| C | `.c` `.h` | `tree-sitter-c` | functions, structs, enums, enumerators, typedefs | calls, imports, type usage |
| C++ | `.cpp` `.cxx` `.cc` `.hpp` `.hxx` `.hh` | `tree-sitter-cpp` | functions, classes, structs, enums, enumerators, typedefs, namespaces | calls, imports, type usage, implements |
| C# | `.cs` | `tree-sitter-c-sharp` | classes, structs, interfaces, enums, methods, constructors, local functions, namespaces, properties | calls, imports, type usage, implements |
| Ruby | `.rb` | `tree-sitter-ruby` | classes, modules, methods, singleton methods | calls, imports, type usage, implements |
| PHP | `.php` | `tree-sitter-php` | classes, interfaces, traits, enums, functions, methods | calls, type usage, implements |
| Swift | `.swift` | `tree-sitter-swift` | functions, classes, structs, enums, protocols, extensions | calls, imports, type usage, implements |
| Kotlin | `.kt` `.kts` | `tree-sitter-kotlin-sg` | functions, classes, interfaces, enums, objects | calls, imports, type usage |
| Dart | `.dart` | `tree-sitter-dart` (nielsenko) | classes (including mixins, extensions, extension types), enums, methods, constructors, functions, getters, setters | calls, imports, type usage |
| Perl | `.pl` `.pm` | `ts-parser-perl` (`2.0`) | subs, packages and classes | calls, imports |
| Elixir | `.ex` `.exs` | `tree-sitter-elixir` | `def`/`defp`/`defmacro`/`defmacrop`, `defmodule` | calls, imports |
| HTML | `.html` | `tree-sitter-html` | top-level and custom elements, `ng-template`, template references (`#name`), Angular `@if`/`@for`/`@switch`/`@defer` blocks and `@let` | none |
| CSS | `.css` | `tree-sitter-css` | rule sets, custom properties, `@media`, `@keyframes`, `@import`, other at-rules | none |
| SCSS | `.scss` | `tree-sitter-scss` (vendored in `vendor/tree-sitter-scss`) | rule sets, variables, mixins, functions, `@media`, `@keyframes` | none |

Text and config formats (native parsers, no tree-sitter):

| Format | Extensions and names | Parser | Symbols extracted |
|---|---|---|---|
| JSON | `.json` | `serde_json` | nested key paths. Tolerates the JSONC dialect: comments, trailing commas, and a leading BOM are blanked without moving any byte offset |
| TOML | `.toml` | `toml_edit` | tables, keys, arrays of tables; falls back to a line scan for files `toml_edit` rejects |
| YAML | `.yaml` `.yml` | `serde-saphyr` | nested key paths, plus GitHub Actions facts (below) |
| Markdown | `.md` `.mdx` | built-in scanner | section-header hierarchy; fenced code blocks are not read as headings |
| Text | `.txt` `.text` `.rst` `.adoc` `.asciidoc` `.org` `.ini` `.conf` `.properties` `.xml` `.json5`; extensionless `README`, `CHANGELOG`, `LICENSE`, `NOTICE`, `AGENTS`, `CLAUDE`, `CONTRIBUTING`, `SECURITY`, `GOVERNANCE`, `.gitignore`, `.gitattributes`, `.editorconfig` | UTF-8 decoder | none; exact safe text for the repository-knowledge lane. A file that is not valid text is reported as `undecodable text encoding` (`SkipReason::UnsupportedTextEncoding`) |
| Env (dotenv) | `.env`, `.env.*`, `*.env` | built-in scanner | variable names (the key before `=`) |

Notes on the table:

- Config depth is bounded: key paths stop at depth 6 and arrays contribute at
  most 20 items.
- Classification uses the whole path, not just the extension, so cold discovery,
  watcher updates, reconciliation, and impact analysis agree on every file
  (`LanguageId::from_path`).
- `.h` maps to C by extension, but the grammar is chosen from the file content at
  parse time, because headers in cross-platform repositories routinely hold C++
  or Objective-C. The reported language can be C++.
- `.tsx` and `.jsx` need a JSX-aware grammar, which `.ts` must not use; the
  grammar is selected from the extension.
- Language support depth is not identical. The table lists what each extractor
  emits; read and search flows are the safe starting point on an unfamiliar
  file type.

## Grammar choices

Grammar choices are evidence-driven and the falsification record is kept. Dart
uses the spec-native [nielsenko `tree-sitter-dart`](https://crates.io/crates/tree-sitter-dart)
grammar, selected after corpus measurement over 2,800+ real Flutter files. The
methodology is in
[`docs/dart-parser-investigation.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/dart-parser-investigation.md).
The forward direction (tree-sitter stays the universal Tier-0 index, with LSP and
SCIP as optional depth backends) is in
[`docs/semantic-tier-roadmap.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/semantic-tier-roadmap.md).

## GitHub Actions workflow facts

When a YAML file is a GitHub Actions workflow, the YAML extractor adds
`ci.workflow.*` fact symbols. Detection reads the file content, not its path.
Values are truncated to 160 characters.

- workflow `name`
- trigger keys (`on`)
- `permissions`
- top-level `env` keys
- job names, `needs`, `runs-on`
- `strategy.matrix` keys and values
- step `name`, `uses`, `run`, `working-directory`

## Content admission

A recognized extension does not guarantee symbol extraction. One admission gate
decides what may be read, parsed, or disclosed:

- Dependency lockfiles (`package-lock.json`, `Cargo.lock`, `yarn.lock`,
  `pnpm-lock.yaml`, and the rest of the fixed list in `LOCKFILE_BASENAMES`) are
  demoted to metadata-only; a single `package-lock.json` can otherwise mint
  thousands of junk key symbols.
- Files above 1 MiB are metadata-only for data and markup formats; the
  threshold is 4 MiB for programming languages.
- Files with no supported grammar are admitted metadata-only with the reason
  `UnsupportedLanguage`; the path stays searchable.
- Secret-bearing content fails closed to metadata-only under a versioned
  detector and is withheld from responses. Source files that merely name
  credential identifiers without secret values are admitted normally; when a
  file is withheld, every tool names the triggered rule class and 1-based line
  numbers in `_meta["symforge/withheld"]` and text notices (never secret bytes).
  Dotenv files are subject to the same gate as any other file.

Opt-in policies, both off by default: `SYMFORGE_EXCLUDE_UNTRACKED` and
`SYMFORGE_INDEX_GENERATED_OUTPUT`. See [[Environment-Setup-Scripts]].

## Syntax diagnostics

`validate_file_syntax` reports parser diagnostics with locations. Source files
use tree-sitter; config formats use their native parser. A malformed config file
is reported `Failed` or `PartialParse` for that file alone and does not stop the
rest of the repository from indexing.

## Editing support

Each format carries an edit capability, enforced before any write:

| Capability | Formats | Effect |
|---|---|---|
| Structural edit safe | all 16 tree-sitter source languages except HTML, CSS, SCSS; TOML; Env | symbol-level replace, insert, delete, and scoped edits |
| Text edit safe | JSON, YAML, Markdown, HTML, CSS, SCSS | `edit_within_symbol` only; `replace_symbol_body` is refused with a pointer to the right tool |
| No symbols | Text | nothing symbol-addressable; use a plain text edit |

Unknown symbols, ambiguous selectors, and unsupported targets fail closed with
an error that names the problem.

## Practical guidance

- `get_file_context` first for source files; `get_file_content` when exact
  literal text matters.
- `search_text(structural=true)` for AST-shaped source search (tree-sitter
  languages only).
- `validate_file_syntax` before editing a config file that looks malformed.
- `analyze_file_impact` after editing an indexed file.

Related: [[Tool-Reference]], [[Architecture-and-How-It-Works]].
