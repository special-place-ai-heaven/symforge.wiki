# Runtime Model

> **Use this page for**
>
> how SymForge behaves while it runs: startup, the serving modes, the V11 index
> lifecycle and snapshots, recovery, worktree routing, the watcher, the sidecar
> and hooks, local stores, result state, and the repeat-call notice. For the
> design and request flow, see [[Architecture-and-How-It-Works]]. Every
> variable is on [[Environment-Setup-Scripts]]; every command is on
> [[Install-and-Client-Setup]].

## Startup

The stdio server (`symforge` with no subcommand) starts like this:

1. **Bind a root**, unless `SYMFORGE_AUTO_INDEX=false`. A safe
   `SYMFORGE_WORKSPACE_ROOT` wins; otherwise the `.git` walk starts at
   `CLAUDE_PROJECT_DIR` (when set) or the working directory. `symforge init`
   writes `SYMFORGE_WORKSPACE_ROOT` into a client's config for launchers whose
   working directory is useless.
2. **Answer the handshake at once.** A front handler serves `initialize`,
   `discover`, and the tool, resource, and prompt lists while the project
   runtime is built behind it, so a large repository never trips a client's
   connect timeout.
3. **Open the runtime.** With a root found, the server opens a daemon session
   (starting the daemon if needed), or a local index when
   `SYMFORGE_NO_DAEMON` is set or the daemon cannot be reached. With no usable
   root it starts local and unbound; `health` shows the unbound state and
   `index_folder(path)` binds a project.
4. **Load the index.** The snapshot loader runs first; a miss falls back to the
   cold scout and parse. See [Index lifecycle (V11)](#index-lifecycle-v11).
5. **Start the watcher** and, in local mode, the hook sidecar.

```mermaid
sequenceDiagram
    accTitle: Non-blocking deferred_stdio startup
    accDescr: The stdio front handler answers MCP initialize and list requests in milliseconds while the background startup task binds the workspace root, attaches to the daemon or restores a format-11 index.bin, and reconciles against disk.
    autonumber
    participant Client as MCP Client
    participant Front as deferred_stdio Front Handler
    participant Bg as Background Startup Task
    participant Store as Shared Daemon or Local LiveIndex

    Client->>Front: initialize + tools/list
    activate Front
    Front-->>Client: capabilities + tool schemas in ms
    deactivate Front
    par Background runtime bootstrap
        Bg->>Bg: bind workspace root
        Bg->>Store: attach daemon or restore format-11 index.bin
        Store-->>Bg: SnapshotRestore (Pending) or cold parse
        Bg-->>Front: publish Ready(SymForgeServer) + start watcher
        Store->>Store: background verify against disk
    and Early calls before Ready
        Client->>Front: status or health
        Front-->>Client: immediate loading state (never waits)
        Client->>Front: tool call while opening
        Front->>Front: wait up to 25s for Ready
        Front-->>Client: tool answer (or not-executed indexing notice)
    end
```

A tool call, resource read, or prompt that arrives while the project is still
opening waits server-side for up to 25 seconds. Past that it is answered with
the initial-indexing notice, typed as not executed, never with an empty answer.
`status` and `health` never wait; they report the loading state immediately.

The cold pipeline was measured on this repository at roughly 9.9 s to listening
(parse 4.60 s, runtime 3.59 s, publication 2.67 s, trigram 0.61 s); a restore
skips the parse phase. Method and numbers:
[specs/026-serve-snapshot-restore/spec.md](https://github.com/special-place-ai-heaven/symforge/blob/main/specs/026-serve-snapshot-restore/spec.md).

## Serving modes

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 280}}}%%
flowchart LR
    accTitle: SymForge serving modes
    accDescr: Comparison of local in-process stdio, the shared loopback daemon coordinating multiple stdio and CLI sessions over one warm LiveIndex, and the stateless HTTP operator server at /mcp and /admin.

    subgraph Mode1["1. Local in-process"]
        C1["Single MCP client\nSYMFORGE_NO_DAEMON=1"] --> S1["stdio server\nowns private LiveIndex\n+ local hook sidecar"]
    end

    subgraph Mode2["2. Shared loopback daemon"]
        C2["Multiple stdio sessions\n+ symforge code / symforge q\n+ Claude hooks"] --> D["symforge daemon\nloopback + Bearer token\n1 shared LiveIndex per repo"]
    end

    subgraph Mode3["3. Operator HTTP server"]
        C3["HTTP MCP clients\n+ browser operator"] --> H["symforge serve\n--project ALIAS=PATH\nstateless /mcp + /admin"]
    end
```

### Local in-process

The `LiveIndex` lives inside the MCP server process. Simplest and most
deterministic; the right model for one client. Force it with
`SYMFORGE_NO_DAEMON=1`.

### Shared daemon

```bash
symforge daemon
```

Several local sessions share one index per project. The stdio server starts the
daemon on demand unless `SYMFORGE_DAEMON_AUTOSPAWN` is `off`, `0`, `false`, or
`no`, in which case it attaches only to an already running compatible daemon.
A daemon spawned on demand shuts down after 600 s idle by default; an explicit
`symforge daemon` stays up unless `SYMFORGE_DAEMON_IDLE_SHUTDOWN_SECS` is set.

- **Loopback only by default.** A non-loopback `SYMFORGE_DAEMON_BIND` is
  rejected at startup unless `SYMFORGE_DAEMON_ALLOW_NON_LOOPBACK` is truthy, and
  that opt-in logs a warning.
- **Token auth.** Project, session, tool, and sidecar routes always require
  `Authorization: Bearer <token>`. The token is `SYMFORGE_DAEMON_AUTH_TOKEN`
  when set; otherwise the daemon generates a random token at start and writes it
  to an OS-tagged token file under the control directory (owner-only on Unix),
  which local clients and hooks read. `/health` stays unauthenticated so local readiness checks can find the daemon;
  it reports only *whether* auth is required, never the token.
- **Sessions.** Each stdio adapter heartbeats every 15 s. A session silent for
  120 s counts as stale in `health` and is closed early when its recorded pid is
  gone; abandoned sessions are reaped after `SYMFORGE_SESSION_TTL_SECS`
  (default 86400, minimum 60).
- **Conservative stale-daemon cleanup.** An incompatible recorded daemon is
  terminated only when the pid file matches `/health` and the reported
  executable name matches the current SymForge executable. On Linux it must
  also pass `/proc/<pid>/status` ownership and `/proc/<pid>/exe` checks; other
  platforms, Windows and macOS included, have no extra owner check. If
  termination is declined or fails, the daemon keeps its discovery records, so
  it stays discoverable and stoppable, and `status` prints
  `daemon_instance: ORPHANED pid=N` only on divergence.

### Operator server

```bash
symforge serve                       # [IP_ADDRESS]:8787 by default
symforge serve --listen [IP_ADDRESS]:9000 --api-key-env MY_KEY --surface code
symforge serve --project api=/srv/api --project web=/srv/web
```

Serves MCP over Streamable HTTP at `/mcp`, with the operator dashboard at
`/admin`. It runs stateless HTTP sessions. Omitting `--listen` selects the
default *and* a free-port fallback: if `[IP_ADDRESS]:8787` is taken, serve binds an
OS-assigned port. An explicit `--listen` is honored exactly; an occupied port
fails loudly. Prefer `--api-key-env NAME` over `--api-key <value>` so the key
stays out of shell history and process listings (an inline `--api-key` is
refused on non-loopback binds). With a key configured, every request must carry
it as a bearer token. With none, `serve` accepts requests only on a loopback
bind and refuses to start on a non-loopback `--listen`.

- `--surface <full|core|compact|code>` overrides `SYMFORGE_SURFACE` for this
  server process.
- `--tools <LIST>` sets the per-process tool allow-list (comma-separated tool or
  group names `read`, `edit`, `knowledge`, `impact`, `service`), overriding
  `SYMFORGE_TOOLS`.
- `--project <ALIAS=PATH>` (repeatable) mounts fixed, non-overlapping
  repositories under case-insensitive aliases. Clients pick one with `project`
  (or fan out `search_symbols`, `search_text`, `search_files`, and
  `find_references` with `projects`). Without `--project`, `serve` indexes the
  working directory's repository.
- `--allow-index-folder` lets clients call `index_folder` on `serve` (refused by
  default because the operator fixes the repositories; accepted only with at
  most one `--project` entry).

> **Neither the daemon nor `serve` is a remote production API.**
>
> Both are local coordination surfaces. Treat a non-loopback bind as a
> deliberate, authenticated decision.

## Index lifecycle (V11)

The 12.0.0 binary runs the **preventive index lifecycle** introduced in V11.
There is no flag to turn V10 behavior back on. As of 12.0.0, **43 tools** are
registered (`40` on `full`, `13` on `core`, `4` on `code`, `3` on `compact`);
what the lifecycle governs is the crate doors and what a snapshot is allowed to
prove.

Operator-visible rules:

- **Incomplete observations must not publish as current.** That is why the
  lifecycle exists. Candidates promote only when complete, queries run under a
  lease, and an answer that is not current says so.
- **Format 11 is current.** Format 10 recorded the secret-dismissal store
  digest; format 11 appends a SHA-256 checksum covering every serialized
  snapshot field. Only a format-11 `index.bin` whose checksum and metadata match
  can restore.
- **Older snapshots confer no authority.** Any snapshot format below 11 is
  peeked from the leading varint and refused before full decode, and the index
  is rebuilt from source. A snapshot written by 10.x (format 7) is preserved as
  an untrusted seed: on load the original is left at `.symforge/index.bin` and a
  copy plus JSON metadata goes to `.symforge/v11/quarantine/index-snapshots/`
  (once per distinct file). The first snapshot write that follows (shutdown,
  periodic, or `checkpoint_now`) moves the original into
  `.symforge/quarantine/index-snapshots/` and refuses that one write; the next
  write puts a format-11 snapshot at `index.bin`.
- **Rolling back to 10.x.** The original does not stay at `index.bin`. Copy a
  preserved `.bin` (from `.symforge/v11/quarantine/index-snapshots/`, or the
  `version-mismatch` copy in `.symforge/quarantine/index-snapshots/`) back to
  `.symforge/index.bin`, then start the 10.x binary.
- **Mismatched current-format snapshots are quarantined.** A snapshot that fails
  its SHA-256 checksum, is corrupt, carries a newer format, or no longer matches
  the secret policy, project identity, source identity, or secret-dismissal
  store is moved to `.symforge/quarantine/index-snapshots/` with metadata and
  never served.
- **Restored is not verified.** A restored index reports load source
  `SnapshotRestore` and verify state `Pending` until a background pass
  reconciles it against disk.
- **Embedders lost the raw index handle.** They open one `EmbeddedSourceHandle`
  through `ProcessIndexRuntime`; search returns claims with provenance, refresh
  returns a receipt, refusals are `SourceRefusalKind`. The two crate doors are
  `symforge::embed` and `symforge::server_api`. See [[Embedding-the-Engine]] and
  [docs/migrations/v11-index-lifecycle.md](https://github.com/special-place-ai-heaven/symforge/blob/main/docs/migrations/v11-index-lifecycle.md).

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 280}}}%%
flowchart TD
    accTitle: Format-11 snapshot restore, quarantine, and ArcSwap promotion
    accDescr: Startup peeks the snapshot format varint: format-11 snapshots with valid SHA-256 and matching policy restore immediately as SnapshotRestore Pending and reconcile to Ready, pre-11 V10 format-7 snapshots are copied as untrusted seeds under .symforge/v11/ before cold rebuild, and corrupt or mismatched snapshots move to .symforge/quarantine/index-snapshots/.

    LOAD["Open .symforge/index.bin\n(or import index.bin.zst)"] --> PEEK{"Peek format varint\n== format 11?"}

    PEEK -- "Yes: format 11" --> CHECK{"SHA-256 + root +\nsecret policy +\ndismissal digest match?"}
    CHECK -- "Valid" --> RESTORE["Restore LiveIndex\nload_source = SnapshotRestore\nverify = Pending"]
    RESTORE --> VERIFY["Background disk reconcile\ncomplete candidate swaps via ArcSwap\nIndexState::Ready"]

    CHECK -- "Corrupt or mismatch" --> QUAR["Move to\n.symforge/quarantine/\nindex-snapshots/ + JSON meta"]

    PEEK -- "Format 7 (10.x)" --> SEED["Untrusted seed: no authority\ncopy rollback to .symforge/v11/\n1st write moves original to quarantine"]
    PEEK -- "Other pre-11 / newer" --> QUAR

    QUAR --> COLD["Cold metadata scout + parse\ncomplete candidate swaps via ArcSwap\nload_source = FreshLoad (Ready)"]
    SEED --> COLD
```

## Snapshots and quarantine

| Path | What it is |
|---|---|
| `.symforge/index.bin` | Warm-start snapshot, format 11 |
| `.symforge/index.bin.zst` | Optional team artifact, written by `checkpoint_now(export_artifact=true)`; imported when `index.bin` is missing |
| `.symforge/quarantine/index-snapshots/` | Corrupt or mismatched current-format snapshots, and prior-format originals moved there by the first snapshot write, each with a JSON metadata file |
| `.symforge/quarantine/artifacts/` | Team artifacts that failed integrity or version checks |
| `.symforge/v11/quarantine/index-snapshots/` | Rollback copies of V10 format-7 snapshots taken on load, kept as untrusted seeds |

Snapshots are a startup accelerator, not the final authority: current workspace
bytes, watcher events, `analyze_file_impact`, and `index_folder` keep the
runtime honest. `checkpoint_now` writes one on demand, optionally verifying it
reads back, and refuses while a restored index's verify is still pending,
running, or failed. Local mode can also checkpoint periodically
(`SYMFORGE_CHECKPOINT_INTERVAL_SECS`).

A snapshot stays bound to the canonical root it was written from; there is no
public API to restore it at another root.

## Recovery

When SymForge looks wrong in a client:

1. Call `health` or `health_compact` and read the index, runtime, sidecar, and
   admission state, including load source, verification state, and mismatch
   paths.
2. Run `checkpoint_now(verify_after_write=true)` to force a byte-exact snapshot
   write and verification.
3. Inspect `.symforge/quarantine/index-snapshots/` if a corrupt or
   version-incompatible snapshot was detected.
4. Use `validate_file_syntax` for malformed source or config.
5. Use `analyze_file_impact` after targeted edits.
6. Use `index_folder(path)` when the workspace is empty, stale, or wrong.

`repair_index` is intentionally retired;
`get_index_run` and `cancel_index_run` remain retired.
No durable run IDs are exposed: recovery is a sequence you drive, not a job you
poll.

### Snapshot reset

Use an `index_folder` reset when health, verification, or quarantine evidence
shows the snapshot is not a valid recovery source. It is explicit and
destructive:

1. Run the serving process with `SYMFORGE_INDEX_FOLDER_RESET=1` (exactly `1`).
2. Call `index_folder` for the project root.
3. Unset the variable. While it is set, every `index_folder` call on that
   process resets again.

The reset deletes only `.symforge/index.bin`, `.symforge/index.bin.tmp`, and
leftover `index.bin.tmp.*` files, then reloads from source. If the existing
snapshot is foreign or invalid, the reset refuses, preserves it under
`.symforge/quarantine/index-snapshots/`, and says where. The response and later
`health` output report `reset_state=current_project:pN` and
`index_state=index_folder_reset`; an ordinary reload reports `reset_state=none`.

## Worktree-aware editing

The seven structural edit tools (`replace_symbol_body`, `edit_within_symbol`,
`insert_symbol`, `delete_symbol`, `batch_edit`, `batch_insert`, `batch_rename`)
accept an optional `working_directory` naming a sibling git worktree;
`batch_edit` and `batch_insert` also take it per edit or target, and
`symforge_edit` accepts and forwards it without advertising it. `edit_plan` and
`secret_remediate` do not take it. Supplying it is explicit, per-call routing
consent: SymForge validates
the worktree against `git worktree list`, maps the indexed path into it, writes
there, and the response reports `wrote_to`, `indexed_path`, and `rerouted`.

- **Routed edits compound.** When the worktree copy has diverged from the
  indexed copy, the single-symbol edit tools re-read and re-parse the target
  bytes as the edit base, and the envelope reports
  `Source authority: worktree target (rebased)`.
- **The index stays truthful.** A routed write never replaces the indexed copy's
  entry with worktree bytes.
- **Batch tools fail closed on divergence.** `batch_edit`, `batch_insert`, and
  `batch_rename` splice index-resolved byte ranges, so a rerouted batch onto a
  diverged target refuses and names the divergence.

Omitting `working_directory` always writes the indexed path. Routing is on
when `SYMFORGE_WORKTREE_AWARE` is unset, empty, `1`, `true`, `yes`, `on`, or
`explicit`; any other value (`0`, `false`, `off`, and so on) turns it off, and a
call that still passes `working_directory` is then refused, not silently
written to the indexed copy.

## Watcher and reconciliation

The watcher keeps the index current as files change. A periodic reconciliation
sweep (every 30 s by default, `SYMFORGE_RECONCILE_INTERVAL`, `0` disables)
catches drift and missed events, and an event overflow triggers its own sweep.
`health` reports watcher state, reconcile repairs, overflows, and stale-mutation
rejections.

Each re-parse result is inspected: a file whose refresh was `Skipped`, hit a
`ReadError`, or was `NotFound` is reported as not refreshed, never as
reconciled.

## Sidecar and hooks

In local mode the stdio server runs a small loopback HTTP sidecar sharing its
`LiveIndex` (`SYMFORGE_SIDECAR_BIND`, default `127.0.0.1`). In daemon mode the
daemon serves the same routes per session. `symforge hook` subcommands are what
call it: `symforge init` registers them as Claude Code `PostToolUse`,
`PreToolUse`, `SessionStart`, and `UserPromptSubmit` hooks.

| Hook | Returns |
|---|---|
| `read` | Outline of the file just read |
| `edit` | Impact (dependents) of the edited file |
| `write` | Confirmation that a new file was indexed |
| `grep` | Symbol context for the search query |
| `session-start` | Repo map for the project |
| `prompt-submit` | Targeted context from file and symbol hints in the prompt |
| `pre-tool` | SymForge alternatives before a built-in tool runs |

Hooks fail open: if the sidecar is unreachable they emit an empty
`additionalContext` and the client carries on. `SYMFORGE_HOOK_VERBOSE=1` adds
detailed stderr output. Codex gets MCP tools only; SymForge does not register
Codex hooks.

The sidecar's port, pid, and session files live in the user-level control
directory (`$SYMFORGE_HOME`, else `~/.symforge`) under `sidecar/`, with
OS-tagged names such as `sidecar.windows.port`, so a Windows and a WSL SymForge
sharing one home never read each other's port. `health` reports sidecar pid,
port, and liveness; missing or dead sidecar state is shown, not hidden.

## Local stores

Workspace state lives under `.symforge/` in the project root:

| Path | Purpose |
|---|---|
| `.symforge/index.bin`, `.symforge/index.bin.zst` | Snapshot and optional team artifact (see [Snapshots and quarantine](#snapshots-and-quarantine)) |
| `.symforge/quarantine/` | Quarantined snapshots and artifacts |
| `.symforge/v11/` | V11 migration namespace for untrusted seeds |
| `.symforge/idempotency/` | Replay records for mutating tools (`records/`) and quarantined corrupt records (`quarantine/`) |
| `.symforge/tee/` | Pre-write copies taken before each structural edit; pruned by `SYMFORGE_TEE_MAX_COUNT` and `SYMFORGE_TEE_MAX_AGE_DAYS` |
| `.symforge/frecency.db` | Persistent frecency, only when `SYMFORGE_FRECENCY` is truthy |
| `.symforge/coupling.db` | Co-change coupling store |
| `.symforge/stel-ledger.db` | Token-economics ledger used for calibration |
| `.symforge/api-keys.db` | API keys for `symforge serve` |
| `.symforge/analytics.db` | Never created by the 12.0.0 server; `symforge analytics` inspects one if it exists (see [Analytics](#analytics)) |
| `.symforge/secret-dismissals.json` | Dismissed secret findings, bound to content digests (256 KiB cap). Meant to be committed, but Git leaves it out while the project's `.gitignore` excludes the whole folder with `/.symforge/`, a line that SymForge itself can add |
| `.symforge-knowledge.toml` | Repo-root knowledge policy ledger, the only file `curate_knowledge` writes |

Home-level state (the installed binary record, daemon metadata, sidecar files)
lives under `SYMFORGE_HOME`, else `~/.symforge`. SymForge itself sends no code and no usage data anywhere. Its answers go to the AI program that asked, and that program may send them to its model provider. SymForge also asks npm for its newest version, for example with `symforge --version` and `symforge update`.

## Analytics

The analytics store is local, bounded (10,000 records retained, exports capped
at 1,000), and redacted. In 12.0.0 the MCP server constructs its recorder
disabled on every path and no setting enables it, so the server records no
analytics and creates no database. `symforge analytics` inspects an existing
`analytics.db`:

```bash
symforge analytics status     # does the store exist and can it be read
symforge analytics summary    # summarize records without exporting rows
symforge analytics export     # recent rows as bounded, redacted JSON (--limit)
symforge analytics reset      # delete only the analytics db and its SQLite sidecar files
```

Each accepts `--db-path`.

## Result and capability state

Tool responses carry a stable outcome class under `_meta["symforge/result_status"]`
(`found`, `not_found`, `ambiguous`, `invalid_request`, `empty_result`,
`internal_failure`) and the serving project under
`_meta["symforge/project_evidence"]`. "No result", "invalid request",
"ambiguous selector", and "internal failure" need different agent behavior, so
they are never collapsed. Field-level detail is on
[[Architecture-and-How-It-Works]].

Ranking and health responses also report capability state for optional
features (frecency, co-change, ranking diagnostics): ready, preparing,
unavailable, disabled by policy, stale, or fallback used.

## Repeat-call notice

An agent that sends the same read request over and over gets told so. Five
index-backed read tools are tracked: `search_symbols`, `search_text`,
`get_repo_map`, `find_references`, and `find_dependents`.

On the **third** identical serve in one stdio session, provided the project
evidence was observed equal across the run and the rendered response was
byte-identical each time, the response gains:

- this text, appended to the last text block:
  `Repeat notice: identical request served 3x. Across these serves, no index change was published and the response text before this notice was unchanged. Retrying it unchanged has not produced new information.`
- `_meta["symforge/repeat_notice"]` with `contract_version` (2),
  `repeat_count`, `tool`, `request_hash`, and `evidence_generation`.

The notice is retrospective only; it does not predict the next answer. A
response whose bytes differ restarts the run, other calls in between do not
reset it, and anything the tracker cannot observe (unbound project, missing
evidence, internal failure) drops the run rather than guessing. It never fires
on `symforge serve`, whose HTTP sessions are stateless, or on the `code` and
`compact` surfaces, which expose none of the tracked tools. A daemon reconnect, a degraded
flip, or a local reload clears it. Contract:
[specs/032-repeat-call-breaker/contracts/repeat-notice.md](https://github.com/special-place-ai-heaven/symforge/blob/main/specs/032-repeat-call-breaker/contracts/repeat-notice.md).

## CLI

Every subcommand and its flags are on
[Install and Client Setup, Commands](Install-and-Client-Setup#commands).

## Environment variables

Every variable the 12.0.0 source reads, with its default, accepted values, and
the file that reads it, is on
[Environment Setup Scripts, Variable reference](Environment-Setup-Scripts#variable-reference).
