# Runtime Model

**Verified against SymForge 10.0.0 on 2026-08-07.**

> **Use this page for**
>
> understanding startup, the three serving modes, snapshots, sidecar state, local
> stores, analytics, environment variables, and recovery.

## Startup

1. Discover and bind a project root, unless auto-indexing is disabled.
2. Decide between a local in-process index and a shared daemon session.
3. **Try the snapshot first.** A single staleness-gated loader offers
   `.symforge/index.bin`. On success the index rehydrates without re-parsing and
   a background verification reconciles it against disk.
4. Cold-load the workspace when no usable snapshot exists.
5. Start the watcher and serve MCP.

If no project root is found, SymForge still starts, `health` shows an empty or
unbound project state, and the recovery path is `index_folder(path)`.

### Snapshot restore applies everywhere

The stdio path, the daemon, and `symforge serve` all consult the same loader
before falling back to a cold parse. Serve gained this in spec 026; before that
it re-parsed the tree on every start. Measured cold serve on this repository
(release build): about 9.9 s to listening — parse 4.60 s, runtime 3.59 s,
publication 2.67 s, trigram 0.61 s. A restore of the same 916-file / 20 MB
snapshot skips the parse phase entirely.

Behavior when no snapshot is usable — absent, stale, corrupt, version-mismatched,
or bound to a different root — is byte-identical to the prior cold path, with the
same error surface and no verification task. There is no second staleness policy;
the gate lives solely inside the loader.

## Serving modes

### Local in-process

The active `LiveIndex` lives inside the MCP server process. Simplest and most
deterministic; the right mental model for a single-client session. Force it with
`SYMFORGE_NO_DAEMON=1`.

### Shared daemon

```bash
symforge daemon
```

Multiple local sessions share project and session state. Clients fall back to
local in-process mode when daemon routing is unavailable.

The daemon binds **loopback only** by default. A non-loopback
`SYMFORGE_DAEMON_BIND` is rejected at startup unless
`SYMFORGE_DAEMON_ALLOW_NON_LOOPBACK` is truthy, and that opt-in emits a warning.
When `SYMFORGE_DAEMON_AUTH_TOKEN` is non-empty, project, session, tool, and
sidecar routes require `Authorization: Bearer <token>`. `/health` stays
unauthenticated so local readiness and compatibility checks can discover the
daemon; it reports only *whether* auth is required and never prints the token.

Automatic stale-daemon cleanup is conservative. SymForge terminates an
incompatible recorded daemon only when the pid file matches `/health`, the
reported executable name matches the current SymForge executable, and platform
safety checks pass. On Linux it additionally verifies `/proc/<pid>/status`
ownership and `/proc/<pid>/exe`. On Windows and elsewhere, without a portable
owner check, it falls back to the pid-plus-executable-name guard and logs or
cleans stale metadata instead of terminating.

> **Orphan safety (10.0.0)**
>
> Cleanup previously deleted a live daemon's port and pid records on *every*
> branch — including the ones where the safety gate refused to terminate and
> where termination failed. Since the same function early-returns on a missing
> port file, the survivor kept serving its own index while being neither
> discoverable nor stoppable, and upgrading was the trigger that accumulated
> them. Cleanup is now withheld for a daemon that was declined or failed to die,
> and `status` prints a `daemon_instance: ORPHANED pid=N` line strictly on
> divergence.

### Operator server

```bash
symforge serve                       # 127.0.0.1:8787 by default
symforge serve --listen 0.0.0.0:9000 --api-key-env MY_KEY
```

Serves the MCP surface over Streamable HTTP at `/mcp`, with an operator dashboard
at `/admin`. Omitting `--listen` selects the default *and* enables a free-port
fallback: if `127.0.0.1:8787` is occupied, serve binds an OS-assigned free port
instead of failing. Passing `--listen` explicitly honors the address exactly — an
occupied port fails loudly, with no substitution.

Prefer `--api-key-env NAME` over `--api-key <value>`, so the key never lands in
shell history or a process listing.

`symforge admin` opens the dashboard, reusing an already-reachable server on the
remembered port or starting one if nothing is serving there. `symforge setup` is
the guided wizard: scan harnesses, configure, start the dashboard.

> **Neither surface is a remote production API.**
>
> The daemon and `serve` are local coordination surfaces. Treat a non-loopback
> bind as a deliberate, authenticated decision.

## Snapshots

Snapshots persist at `.symforge/index.bin`. They are a startup accelerator, not
the final authority: current workspace bytes, watcher events,
`analyze_file_impact`, and `index_folder` keep the runtime honest. A restored
index carries `SnapshotRestore` / `Pending` trust labels until background
verification completes.

`checkpoint_now` writes one on demand, optionally verifying it reads back.
Corrupt or version-incompatible snapshots are never silently served: they move to
`.symforge/quarantine/index-snapshots/` with metadata, and `health` reports the
load source, verification state, mismatch counts, and mismatch paths.

A raw snapshot stays bound to the canonical absolute root it was written from —
the anti-foreign-state identity check. Restoring a host-baked artifact at a
different root is a separate, explicit opt-in described on
[[Embedding-the-Engine]].

## Worktree-aware editing

Every edit tool accepts an optional `working_directory` naming a sibling git
worktree. Supplying it is explicit call-time routing consent: SymForge validates
the worktree, maps the indexed path into it, writes there, and the response
self-describes with `wrote_to`, `indexed_path`, and `rerouted`.

- **Routed edits compound.** When the worktree target has diverged from the
  indexed copy, the single-symbol edit tools re-read and re-parse the target
  bytes as the edit base, and the envelope reports
  `Source authority: worktree target (rebased)`.
- **The index stays truthful.** A routed write never replaces the index entry for
  the indexed copy with worktree bytes.
- **Batch tools fail closed on divergence.** `batch_edit`, `batch_insert`, and
  `batch_rename` splice index-resolved byte ranges, so a rerouted batch onto a
  diverged target refuses, naming the divergence, instead of overwriting earlier
  routed edits.

This is the mechanism for parallel agent sessions: one shared index, one worktree
per session, every routed write receipted. `SYMFORGE_WORKTREE_AWARE` can disable
routing entirely; omitting `working_directory` always preserves plain
indexed-path behavior.

## Watcher and reconciliation

The watcher keeps the index current as files change; reconciliation handles
drift, missed events, and repair sweeps. `health` reports watcher state,
reconcile repairs, overflows, and stale-mutation rejections.

Reconciliation used to discard the result of each re-parse — a result that can be
`Skipped`, `ReadError`, or `NotFound`, none of which refresh anything — and then
report those files as reconciled. Since 10.0.0 the outcome is inspected and an
unrefreshed file is reported as such.

## Sidecar state

Sidecar metadata lives under `.symforge/` and may include `sidecar.port`,
`sidecar.pid`, and `sidecar.session`. `health` reports sidecar PID, port, and
liveness when available. Missing or dead sidecar state is visible, not hidden.

## Local stores

| Path | Purpose |
|---|---|
| `.symforge/index.bin` | Warm-start index snapshot |
| `.symforge/quarantine/index-snapshots/` | Preserved corrupt or version-incompatible snapshots, with metadata |
| `.symforge/idempotency/` | Replay records for mutating tools, plus quarantined corrupt records |
| `.symforge/tee/` | Pre-write copies preserved before each structural edit |
| `.symforge/frecency.db` | Optional persistent frecency signal |
| `.symforge/coupling.db` | Optional co-change coupling store |
| `.symforge/analytics.db` | Optional local analytics records |
| `.symforge/sidecar.*` | Sidecar PID, port, and session metadata |
| `.symforge-knowledge.toml` | Repo-owned knowledge policy ledger — the only file `curate_knowledge` writes |

## Analytics

Local, optional, bounded, and redacted. When enabled, tool-call metadata is queued
to a background writer rather than written on the handler hot path. Disabled
analytics do not create a database. Nothing leaves the machine.

```bash
symforge analytics status
symforge analytics summary
symforge analytics export
symforge analytics reset
```

## Result and capability state

Tool responses report stable outcome classes where the transport can carry
metadata. Health and ranking responses also report capability state — ready,
preparing, unavailable, disabled by policy, stale, fallback used — because "no
result", "invalid request", "ambiguous selector", and "internal failure" require
different agent behavior.

## Environment variables

Every variable below is read by `main`-branch source at 10.0.0.

### Identity and surface

| Variable | Effect |
|---|---|
| `SYMFORGE_HOME` | Home directory for the installed binary and daemon metadata |
| `SYMFORGE_WORKSPACE_ROOT` | Pin the workspace root a launched server indexes, for clients that start the process from a fixed cwd |
| `SYMFORGE_SURFACE` | `compact` collapses `tools/list` to the 3-tool surface; `full` (the default) advertises 39 |
| `SYMFORGE_AUTO_INDEX` | Enable startup project discovery and indexing |

### Serving

| Variable | Effect |
|---|---|
| `SYMFORGE_NO_DAEMON` | Force local in-process mode instead of daemon routing |
| `SYMFORGE_DAEMON_AUTOSPAWN` | When off, attach to an already-running compatible daemon but never start one |
| `SYMFORGE_DAEMON_BIND` | Bind host for the shared daemon; loopback accepted by default |
| `SYMFORGE_DAEMON_ALLOW_NON_LOOPBACK` | Truthy opt-in required before the daemon binds a non-loopback host |
| `SYMFORGE_DAEMON_AUTH_TOKEN` | Bearer token for daemon project, session, tool, and sidecar routes |
| `SYMFORGE_DAEMON_IDLE_SHUTDOWN_SECS` | Idle lifetime. Detached auto-spawn defaults to 600 s; an explicit `symforge daemon` stays persistent when unset. Nonzero values clamp to at least 60 s; `0` disables shutdown |
| `SYMFORGE_SIDECAR_BIND` | Bind host for local sidecar state |
| `SYMFORGE_SESSION_TTL_SECS` | Reap lifetime for abandoned daemon sessions |
| `SYMFORGE_KEY` | Bearer key consumed by the CLI when talking to a running `serve` |

### Index and admission

| Variable | Effect |
|---|---|
| `SYMFORGE_INDEXING_THREADS` | Cap the rayon indexing pool. Invalid or zero values fall back to the rayon default with a logged warning |
| `SYMFORGE_MAX_INDEX_FILES` | Maximum files one discovery pass accepts before refusing to index the tree |
| `SYMFORGE_MAX_INDEX_BYTES` | Maximum cumulative file payload one discovery pass admits |
| `SYMFORGE_MAX_INFLIGHT_BYTES` | Peak concurrent in-memory read budget enforced at the admission gate |
| `SYMFORGE_MAX_CATALOG_METADATA_BYTES` | Bound on per-path catalog metadata |
| `SYMFORGE_EXCLUDE_UNTRACKED` | Opt-in: demote untracked recognized-extension files to metadata-only |
| `SYMFORGE_INDEX_GENERATED_OUTPUT` | Truthy restores full Tier-1 admission of untracked generated-output directories |
| `SYMFORGE_CB_THRESHOLD` | Parse-failure circuit-breaker threshold |
| `SYMFORGE_RECONCILE_INTERVAL` | Watcher reconciliation interval in seconds; `0` disables periodic sweeps |
| `SYMFORGE_CHECKPOINT_INTERVAL_SECS` | Periodic snapshot interval for local in-process mode. Unset, `0`, or false disables; nonzero values are bounded to 30–3600 s |
| `SYMFORGE_INDEX_FOLDER_RESET` | Required on the serving process before `index_folder` will perform a destructive snapshot reset |

### Ranking and knowledge

| Variable | Effect |
|---|---|
| `SYMFORGE_FRECENCY` | Session-scoped by default; truthy persists to `.symforge/frecency.db`; `false`/`off`/`disabled` turns it off |
| `SYMFORGE_COUPLING` | Lazy by default; truthy warms co-change on startup; `false`/`off`/`disabled` turns it off |
| `SYMFORGE_COUPLING_VACUUM_EVERY` | Vacuum cadence for the coupling store |
| `SYMFORGE_DEBUG_RANKING` | Default ranking diagnostics on |
| `SYMFORGE_LOCAL_REF_LANES` | Enable local-ref knowledge scout lanes (off unless explicitly enabled) |

### Editing and trust

| Variable | Effect |
|---|---|
| `SYMFORGE_WORKTREE_AWARE` | Worktree routing policy for edit calls |
| `SYMFORGE_TEE_MAX_COUNT` | Retained pre-write snapshots; `0` disables count pruning |
| `SYMFORGE_TEE_MAX_AGE_DAYS` | Retained snapshot age; `0` disables age pruning |
| `SYMFORGE_PROJECT_CONFIG_TRUST_MODE` | Trust behavior for project-local SymForge configuration |
| `SYMFORGE_TRUST_PROJECT_CONFIG` | Direct trust override for project-local configuration |
| `SYMFORGE_HOOK_VERBOSE` | `1` enables detailed stderr output from `symforge hook` |

> **Removed from this page on 2026-08-07**
>
> `SYMFORGE_ANALYTICS_DB_PATH`, `SYMFORGE_FRECENCY_DB_PATH`, and
> `SYMFORGE_COUPLING_DB_PATH` were previously documented here and in the README.
> **No such variables are read by the source.** They are gone, not renamed. Store
> locations follow the resolved project state placement.

## Recovery

When SymForge looks wrong in a client:

1. call `health` (or `health_compact`) and read the index, runtime, sidecar, and
   admission state;
2. `checkpoint_now(verify_after_write=true)` to force a byte-exact snapshot write
   and verification attempt;
3. inspect `.symforge/quarantine/index-snapshots/` if a corrupt or
   version-incompatible snapshot was detected;
4. `validate_file_syntax` for malformed source or config;
5. `analyze_file_impact` after targeted edits;
6. `index_folder(path)` when the workspace is empty, stale, or wrong.

`repair_index`, `get_index_run`, and `cancel_index_run` are retired. No durable
run IDs are exposed.

> **Snapshot reset is explicit and destructive**
>
> Run the serving process with `SYMFORGE_INDEX_FOLDER_RESET=1`, then call
> `index_folder` for the project root. The reset deletes only `.symforge/index.bin`
> and `.symforge/index.bin.tmp` before reloading source files. The tool response
> and subsequent `health` output report `reset_state=current_project:pN` and
> `index_state=index_folder_reset`; an ordinary `index_folder` reload reports
> `reset_state=none`.
