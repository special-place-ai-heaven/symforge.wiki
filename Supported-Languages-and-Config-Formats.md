# Supported Languages and Config Formats

**Verified against SymForge 10.0.0 on 2026-08-07.**

> **Use this page for**
>
> checking whether a file type is supported for indexing, search, syntax
> diagnostics, repository intelligence, or structural edits.

SymForge registers **25 grammars** in total: 19 source languages plus six
document and config formats. `symforge::embed::engine_info()` returns the full
list at runtime, and the count is pinned by the embed contract test.

## Source languages

Tree-sitter extractors for 19 source languages.

| Group | Languages | Extensions |
|---|---|---|
| Core coding paths | Rust, Python, JavaScript, TypeScript, Go | `.rs` `.py` `.js` `.jsx` `.ts` `.tsx` `.go` |
| Broader backend and system languages | Java, C, C++, C#, Ruby, PHP, Swift, Kotlin, Dart, Perl, Elixir | `.java` `.c` `.h` `.cpp` `.cxx` `.cc` `.hpp` `.hxx` `.hh` `.cs` `.rb` `.php` `.swift` `.kt` `.kts` `.dart` `.pl` `.pm` `.ex` `.exs` |
| Frontend assets | HTML, CSS, SCSS | `.html` `.css` `.scss` |

Support depth is not identical across all languages. Start with read and search
flows on unfamiliar file types before relying on structural edits.

Grammar choices are evidence-driven and the falsification record is kept. Dart,
for example, uses the spec-native
[nielsenko `tree-sitter-dart`](https://crates.io/crates/tree-sitter-dart) grammar
after corpus measurement over 2,800+ real Flutter files; the selection
methodology is in
[`docs/dart-parser-investigation.md`](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/dart-parser-investigation.md).

## Config and document formats

| Format | Extensions | Indexed facts |
|---|---|---|
| JSON | `.json` | Nested key paths |
| TOML | `.toml` | Tables, keys, arrays of tables |
| YAML | `.yaml`, `.yml` | Nested key paths and CI workflow facts where applicable |
| Markdown | `.md`, `.mdx` | Section-header hierarchy |
| Text | `.txt` `.text` `.rst` `.adoc` `.asciidoc` `.org` `.ini` `.conf` `.properties` `.xml` `.json5` | Prose and structured text, primarily for the repository-knowledge lane |
| Env | `.env`, `.env.*` | Variable names only — values are never indexed or disclosed |

Extensionless narrative entry points and dotfile configuration are classified
from the whole path, not the extension alone, so cold discovery, watcher updates,
reconciliation, and impact analysis all give one deterministic answer.

## Two lanes, one index

Recognized files can target the **code** lane, the **repository-knowledge** lane,
or both. Prose indexed for knowledge does not appear in code symbol or reference
results, and knowledge queries never bump frecency. Dependency lockfiles are
deliberately demoted to metadata-only, because a single `package-lock.json` can
mint thousands of junk key symbols and dominate symbol counts.

Secret-bearing content fails closed to metadata-only under a versioned detector
and is withheld from every response, snapshot, and log — including `.env` values.

## GitHub Actions YAML

GitHub Actions workflow files receive extra repository-intelligence facts through
the YAML extractor. SymForge can surface:

- workflow name
- trigger keys
- permissions
- top-level env keys
- job names
- job `needs`
- job `runs-on`
- strategy matrix keys and values
- step `name`
- step `uses`
- step `run`
- step `working-directory`

Normal, large, empty, comment-only, and malformed workflow fixtures are covered
in the test corpus.

## Syntax Diagnostics

Use `validate_file_syntax` when a source or config file may be malformed. For
code files, diagnostics come from tree-sitter. For supported config formats,
diagnostics use the relevant parser when available.

Malformed files should be isolated. A bad file may be degraded or excluded from
symbol-level answers until it reindexes cleanly, but it should not poison the
whole repository.

## Editing Support

Editing support is format-sensitive:

- source-code symbols are the primary structural-edit target;
- JSON, TOML, and YAML can participate in structured config inspection and some
  symbol-like edits;
- Markdown and env files are usually better served by exact reads or scoped
  text edits;
- HTML, CSS, and SCSS should be treated conservatively unless the project has
  validated the target workflow.

## Practical Guidance

- Use `get_file_context` first for source files.
- Use `get_file_content` when exact literal text matters.
- Use `search_text(structural=true)` for AST-shaped source-code search.
- Use `validate_file_syntax` before editing malformed config.
- Use `analyze_file_impact` after changing indexed files.
