# Agent Setup Prompt

A prompt you paste into your coding agent once, after installing SymForge. It
makes the agent configure the right client with `symforge init`, confirm the
connection, and prefer SymForge over built-in file reads, grep and text edits
for source code.

You do the install; the agent does the rest. Install first, as described in
[[Install-and-Client-Setup]]:

```bash
npm install -g symforge
symforge --version
```

Run the prompt again only when you add a client.

## The prompt

Copy the whole block into your agent:

```text
SymForge (an MCP server for symbol-aware code navigation and editing) is installed on this machine. Configure it for the AI client I am talking to you through, and for any other supported client that is actually installed. Do the whole flow; do not stop after a partial step. Do not touch clients that are not installed.

1. Check the install. Run `symforge --version`. If the command is not found, stop and tell me; do not hand-write config for a binary that is missing.

2. See what is attached. Run `symforge init --scan`. It writes nothing; it reports, per client, "not installed", "no SymForge entry", or "SymForge entry present". It covers Claude Code, Claude Desktop, Codex, Gemini CLI, Kilo Code and Cursor only.

3. Register with `symforge init`; do not hand-edit client config. Native targets for `--client`: claude, claude-desktop, codex, gemini, grok, kilo-code, cursor, omp, cline, roo, vscode, copilot, continue, all.
   - For the client I am using now, run `symforge init --client <name>`.
   - `symforge init` with no flag is `--client all`: it registers every user-level client whose config directory already exists and prints a `skipped:` line, naming the command that registers it, for each one it passes over. It never writes roo, vscode or continue and prints nothing for them.
   - kilo-code, roo, vscode and continue are workspace-local. Run `symforge init --client <name>` from the repository root I want to use. `all` never creates their project files.
   - `init` writes the absolute path of the binary it runs from, merges into the existing `symforge` entry only, and keeps every other server and every field I set. Do not duplicate entries and do not overwrite unrelated content. If `init` refuses ("temporary SymForge binary", an unparseable config, unexpected `args`), report the exact message and stop; do not work around it.
   - Optional Code Mode skill: for shell-capable harnesses (`claude`, `codex`, `omp`), adding `--code-skill` (or `--code-skill --skill-only` for zero-MCP CLI setup) installs `symforge-code/SKILL.md` so you can chain read queries with `symforge code` and `symforge q`.

4. Guidance. `init` already writes a SymForge guidance block between `<!-- SYMFORGE START -->` and `<!-- SYMFORGE END -->` markers in `~/.claude/CLAUDE.md` (Claude Code), `~/.codex/AGENTS.md` (Codex), `~/.gemini/GEMINI.md` (Gemini CLI) and `.kilocode/rules/symforge.md` (Kilo Code). Clients without a rules file written by `init` (Cursor, Cline, Roo, VS Code, Continue, Grok, Oh My Pi) get no guidance: for those, add the rule block below to the instruction file that client already reads (for example `AGENTS.md`), merging with what is there.

5. Confirm. Restart or reload the client, then call `health` (or `health_compact`, or `status`). Report whether the server answers and whether the index is ready. If the project is empty, missing, loading or stale, call `index_folder` on the workspace root and call `health` again before giving up. If a client reports MCP schema errors naming another tool or server, check that other server first: strict clients reject the whole MCP set when any one server advertises invalid JSON Schema.

Rule block (add or update; do not duplicate):

- For source code, prefer SymForge over built-in file, search and edit tools.
- Orient: `get_repo_map` (low detail first on large repos), `explore` for a concept, `ask` when unsure which tool, `conventions` before writing new code.
- Read: `get_file_context` before reading a file (outline, imports, consumers); `get_symbol` for one function or type; `get_symbol_context` for callers and callees; `get_file_content` only when exact text or a line range is needed; `inspect_match` to look at one search hit.
- Search: `search_symbols` for names, `search_text` for code text (`group_by='symbol'`, `follow_refs=true`), `search_files` for paths.
- Trace: `find_references` for callers and usages, `find_dependents` for files that import a file, `what_changed`, `diff_symbols`, `detect_impact` for blast radius.
- Edit: `edit_plan`, then `replace_symbol_body`, `edit_within_symbol`, `insert_symbol`, `delete_symbol`; `batch_edit`, `batch_insert`, `batch_rename` for many sites. Run a dry run first on batches.
- After changing a file by any means other than SymForge's own edit tools, call `analyze_file_impact` on it. `validate_file_syntax` for a config that looks malformed.
- `search_knowledge` recovers a past decision or spec from repository prose instead of re-reading docs; `review_knowledge` and `curate_knowledge` handle authority and hygiene. They read documents, not code symbols.
- If a result was truncated, `symforge_retrieve` redeems the footer handle. `estimate=true` and `max_tokens` price a read before paying for it.
- Raw reads remain correct for docs and configs where literal wording matters, for files SymForge does not index, and after SymForge recovery (`health`, then `index_folder`) has failed for a non-indexing reason. Say so when you fall back.
- Shell commands stay right for builds, tests, package managers and processes.

Your final message must list: the clients you detected, the files you changed, the files you left alone and why, the guidance block you added or updated, and the result of the `health` call.
```

## What the prompt assumes

- **Why `init --scan` first.** It is read-only, so the agent can see what exists
  before anything is written. It covers six clients; the other seven are
  registered by name. See the scan section of
  [[Install-and-Client-Setup]].
- **Why the agent runs `init` instead of editing config.** Every client has its
  own schema and key names (`mcpServers`, `servers`, `mcp`, TOML tables), and
  `init` preserves unrelated servers and your own fields. The full list of files
  and keys is on [[Install-and-Client-Setup]].
- **Surface per client.** `init` pins the full 40-tool surface for most clients
  and the compact three-tool surface (`symforge`, `symforge_edit`, `status`) for
  Claude Desktop only. Operators and token-sensitive setups can also opt into the
  4-tool `SYMFORGE_SURFACE=code` profile (`code_search`, `code_execute`,
  `symforge_edit`, `status`; 3,980 B `tools/list`) or install the zero-MCP shell
  skill via `symforge init --code-skill` (`--skill-only` writes only
  `SKILL.md`, honoring `CLAUDE_CONFIG_DIR` for Claude Code alongside Codex and
  Oh My Pi). On the `code` or `compact` MCP surfaces, legacy full-surface tool
  names in the rule block above are gated at dispatch: route reads through
  `code_search` + `code_execute` (on `code`) or `symforge` (on `compact`), write
  through `symforge_edit`, and check health with `status`. Details are on
  [Tool Reference, Code Mode and CLI](Tool-Reference#code-mode-and-cli).
- **The block is a map, not a contract.** The authoritative list of tools,
  parameters and outputs is the [[Tool-Reference]].
