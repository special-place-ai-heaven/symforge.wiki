# Supported Languages and Config Formats

> **Use this page for**
>
> checking whether a source or config format is supported well enough for indexing, inspection, or structural editing.

## Source languages

SymForge uses tree-sitter extractors for 19 source languages.

| Tier | Languages |
|------|-----------|
| Quality Focus | Rust, Python, JavaScript, TypeScript, Go |
| Broader | Java, C, C++, C#, Ruby, PHP, Swift, Kotlin, Dart, Perl, Elixir |
| Frontend Assets | HTML, CSS, SCSS |

## Notes

- Doc comments are attached to symbols where the grammar and extractor support them.
- HTML templates are parsed with `tree-sitter-html`.
- CSS extracts selectors, custom properties, `@media`, and `@keyframes`.
- SCSS extends CSS support with SCSS-specific constructs such as variables, mixins, and functions.

## Config formats

SymForge supports 5 config/document formats through native Rust parsers.

| Format | Extensions | Symbols extracted |
|--------|-----------|-------------------|
| JSON | `.json` | Nested key paths |
| TOML | `.toml` | Tables, keys, arrays of tables |
| YAML | `.yaml`, `.yml` | Nested key paths |
| Markdown | `.md` | Section-header hierarchy |
| Env | `.env` | Variable names |

## Editing support

Editing support is format-sensitive:

- JSON, TOML, and YAML can participate in structural symbol edits
- Markdown and Env are better suited to scoped text edits
- HTML, CSS, and SCSS should be treated conservatively unless the target workflow is already validated on the project

## Practical guidance

- Use `validate_file_syntax` for malformed config files.
- Use `get_file_content` when exact literal content matters.
- Use structural edit tools only where the format support is mature enough for the target file type.

> **Note**
>
> Support depth is not identical across all languages and formats. For unfamiliar file types, start with read/search flows before relying on structural edits.
