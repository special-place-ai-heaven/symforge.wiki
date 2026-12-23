# Environment Setup Scripts

> **When to use this page**
>
> Most users do not need to set anything. Use it to look up what a `SYMFORGE_*`
> variable does, to pin local-versus-daemon behavior, or to put explicit defaults
> in a shell profile. Every variable below was checked against the source of the
> 12.0.0 release; the last column names the file that reads it.

SymForge is local-first. SymForge itself sends no code and no usage data anywhere. Its answers go to the AI program that asked, and that program may send them to its model provider. SymForge also asks npm for its newest version, for example with `symforge --version` and `symforge update`.

**Keep `.symforge/` private.** The local snapshot `index.bin` and the `tee/` copies hold the real contents of your files, detected secrets included. SymForge writes an ignore file into the folder so that Git leaves them out; do not share or back up the folder where others can read it.

## Where state lives

Workspace state lives under `.symforge/` in the project: the index snapshot
(`index.bin`) and its quarantine directory, pre-write `tee/` copies, idempotency
records, and the optional `frecency.db` and `coupling.db`. The 12.0.0 server
records no analytics and never creates `analytics.db`; `symforge analytics`
only inspects one that already exists.

Home-level state lives under `SYMFORGE_HOME` (default `~/.symforge`): daemon
runtime records and token file, sidecar state, and the project-config trust
store. npm-managed binaries live inside npm's own global prefix (`node_modules/`
on Windows, `lib/node_modules/` on Linux), **not** under `~/.symforge/bin/`
(`~/.symforge/bin/` is retired, and `symforge update` removes any leftover files
there once harnesses are re-registered). `SYMFORGE_HOME` must be an absolute
path; a relative value, or a directory that cannot be created, falls back to
process-local coordination instead of a relative `.symforge` path.
## Variable reference

Boolean variables accept `1`, `true`, `yes`, `on` (case-insensitive) unless the
Effect column says otherwise.


### More settings

| Variable | Default | Effect | Read in |
|---|---|---|---|
| `SYMFORGE_ALLOW_PROTECTED_ROOT` | off | Exactly `1` lets `index_folder` open a protected folder, such as a system or home folder, when it is named on purpose. The tool field `allow_protected_root` does not do this | `src/protocol/tools.rs` |
| `SYMFORGE_PROTECTED_ROOT_ALLOWLIST` | unset (every protected folder) | Limits the setting above to the listed folders. Written like `PATH`, exact folders only, no subfolders | `src/protocol/tools.rs` |
| `SYMFORGE_PROJECT_IDLE_GRACE_SECS` | `900` | Seconds a project stays loaded in the shared daemon after its last session closed. Lower values free memory sooner, minimum 60 | `src/daemon.rs` |
| `SYMFORGE_SIDECAR_ALLOW_NON_LOOPBACK` | off | Needed before the local server for hooks accepts another address than this computer in `SYMFORGE_SIDECAR_BIND`. Also needs `SYMFORGE_SIDECAR_TOKEN` | `src/sidecar/server.rs` |
| `SYMFORGE_SIDECAR_TOKEN` | unset | Password that callers must send to that server when it listens on another address. Without it the start is refused. Treat it as a secret | `src/sidecar/server.rs` |
| `SYMFORGE_SECRET_DISMISS_APPROVED` | unset | Exactly `1` in the environment of the server allows `secret_remediate` to mark a finding as no secret. An AI program cannot set it through a tool. Set it only for that step | `src/protocol/secret_remediate.rs` |
| `SYMFORGE_CODE_OUTPUT` | compact text | `json` makes `code_execute` answer in JSON. `symforge init` sets it for Oh My Pi, which cuts the compact text | `src/protocol/code_mode_tools.rs` |
| `SYMFORGE_NO_SHADOW_WARN` | unset | Any value turns off the start warning about a second `symforge` install on `PATH` | `npm/bin/launcher.js` |

### Runtime and daemon

| Variable | Default | Effect | Read in |
|---|---|---|---|
| `SYMFORGE_HOME` | `~/.symforge` | Home directory for daemon and sidecar runtime metadata, version registry, and trust store (retired `$SYMFORGE_HOME/bin` leftovers are cleaned up by `symforge update`) | `src/paths.rs`, `src/cli/update.rs` |
| `SYMFORGE_SURFACE` | `full` | Selects the advertised MCP tool profile: `full` (40 tools), `code` (4 tools: `code_search`, `code_execute`, `symforge_edit`, `status`), `core` (13 advertised tools; unlisted full-surface tools stay callable), `compact` (3 tools: `symforge`, `symforge_edit`, `status`), or `meta` (measurement surface); any other value falls back to `full`. Case-insensitive. Overridden by `symforge serve --surface` and by `SYMFORGE_TOOLS`. `symforge init` writes `SYMFORGE_SURFACE` into the `env` block of the client config it registers, so check that block when the surface differs from your shell | `src/protocol/surface_probe.rs`, `src/stel/surface.rs` |
| `SYMFORGE_TOOLS` | unset (all profile tools) | Per-process tool allow-list filtering the 40-tool `full` surface: comma-separated tool names or topic groups (`read`, `edit`, `knowledge`, `impact`, `service`). Calls and resources outside the allow-list are refused at dispatch. Overridden by `symforge serve --tools`. Conflicts with `SYMFORGE_SURFACE` values `code`, `core`, `compact`, and `meta` (`SYMFORGE_TOOLS` wins and reports the conflict in `status`) | `src/stel/surface.rs`, `src/protocol/surface_probe.rs` |
| `SYMFORGE_NO_DAEMON` | unset (daemon used) | Any value other than empty or `0` forces local in-process mode instead of daemon routing. `false` and `no` also disable the daemon; to re-enable it, unset the variable or set `0`. `symforge init` writes `SYMFORGE_NO_DAEMON=1` into the Codex entry on Linux | `src/cli/entry.rs` |
| `SYMFORGE_DAEMON_AUTH_TOKEN` | generated | Bearer token the daemon always requires on its project, session, tool, and sidecar routes. Unset, the daemon generates a random token at start and writes it to an OS-tagged token file under the control directory (owner-only on Unix); clients read this variable first, then that file. `/health` stays unauthenticated and reports only whether auth is required | `src/daemon.rs` |
| `SYMFORGE_DAEMON_BIND` | `127.0.0.1` | Host the daemon binds (the port is ephemeral). An empty value is an error; a non-loopback host is rejected unless `SYMFORGE_DAEMON_ALLOW_NON_LOOPBACK` is set | `src/daemon.rs` |
| `SYMFORGE_DAEMON_ALLOW_NON_LOOPBACK` | off | Explicit opt-in before the daemon binds a non-loopback host; the opt-in logs a warning | `src/daemon.rs` |
| `SYMFORGE_DAEMON_AUTOSPAWN` | on | `off`, `0`, `false`, or `no` makes clients attach to a running compatible daemon but never start one | `src/daemon.rs` |
| `SYMFORGE_DAEMON_IDLE_SHUTDOWN_SECS` | 600 for an auto-spawned daemon; unset for `symforge daemon` | Seconds without an authenticated request before the daemon exits. Minimum 60; `0` disables; a non-numeric value means 600 | `src/daemon.rs` |
| `SYMFORGE_SESSION_TTL_SECS` | 86400 | Seconds a session may go without a heartbeat before the daemon reaper closes it. Minimum 60 | `src/daemon.rs` |
| `SYMFORGE_LOCAL_REF_LANES` | off | Truthy (`1`, `true`, `on`) publishes bare local branches as ref lanes when a project opens or reloads | `src/daemon.rs` |
| `SYMFORGE_SIDECAR_BIND` | `127.0.0.1` | Bind host of the per-process HTTP sidecar | `src/cli/entry.rs`, `src/sidecar/server.rs` |
| `SYMFORGE_WORKSPACE_ROOT` | unset | Cold-start workspace root. Takes priority over the working-directory walk and is validated by the same trust boundary; an empty value is ignored | `src/discovery/mod.rs` |

### Indexing and snapshots

| Variable | Default | Effect | Read in |
|---|---|---|---|
| `SYMFORGE_AUTO_INDEX` | on | Only the exact value `false` disables startup indexing; SymForge then starts with an empty index | `src/cli/entry.rs` |
| `SYMFORGE_RECONCILE_INTERVAL` | `30` | Seconds between watcher reconciliation sweeps. `0` disables; an unparseable value means 30 | `src/watcher/mod.rs` |
| `SYMFORGE_INDEXING_THREADS` | rayon default | Cap the parse thread pool, for tight-RAM hosts and PID-1 embedders. Zero or invalid values fall back to the default with a logged warning | `src/live_index/store.rs` |
| `SYMFORGE_INDEXING_THREAD_STACK_BYTES` | 4 MiB (Windows only) | Stack size of indexing threads. Values below 3 MiB are raised to 3 MiB; an unparseable value means the default | `src/live_index/store.rs` |
| `SYMFORGE_MAX_INDEX_FILES` | `200000` | Discovery refuses a tree with more files. Positive integer; anything else keeps the default | `src/discovery/mod.rs` |
| `SYMFORGE_MAX_INDEX_BYTES` | 16 GiB | Discovery refuses a tree whose admitted files exceed this many bytes. Positive integer | `src/discovery/mod.rs` |
| `SYMFORGE_MAX_CATALOG_METADATA_BYTES` | 512 MiB | Ceiling on catalog metadata a single discovery candidate may retain. Positive integer | `src/discovery/mod.rs` |
| `SYMFORGE_MAX_INFLIGHT_BYTES` | 512 MiB | Peak budget of file bytes read into memory at once while indexing | `src/live_index/store.rs` |
| `SYMFORGE_CB_THRESHOLD` | `0.20` | Parse-failure fraction that trips the index-load circuit breaker. An unparseable value means 0.20 | `src/live_index/store.rs` |
| `SYMFORGE_EXCLUDE_UNTRACKED` | off | Truthy demotes git-untracked files with recognized extensions to metadata-only. Fails open when no git repository or index is readable | `src/discovery/mod.rs` |
| `SYMFORGE_INDEX_GENERATED_OUTPUT` | off | Truthy restores full indexing of untracked generated-output directories (`dist`, `build`, `out`, `output`, `cache`, `.cache`, `generated`, `*-out`, `*-output`), which are metadata-only by default. A directory containing any tracked file is never demoted | `src/discovery/mod.rs` |
| `SYMFORGE_CHECKPOINT_INTERVAL_SECS` | unset (no periodic checkpoint) | Seconds between background snapshot writes, clamped to 30 to 3600. Empty, `0`, `false`, `off`, `disabled`, or unparseable means disabled | `src/live_index/persist.rs`, `src/cli/entry.rs` |
| `SYMFORGE_INDEX_FOLDER_RESET` | unset | Exactly `1` on the serving process makes every `index_folder` call delete the snapshot (`index.bin`, `index.bin.tmp`, `index.bin.tmp.*`) and rebuild from source. Unset it once the reset is done. See [Snapshot recovery](#snapshot-recovery) | `src/protocol/tools.rs` |

### Policies and diagnostics

| Variable | Default | Effect | Read in |
|---|---|---|---|
| `SYMFORGE_FRECENCY` | session only | Unset or `session`: in-memory frecency. `1`, `true`, `yes`, `on`, or `persistent`: persist to `.symforge/frecency.db`. `0`, `false`, `no`, `off`, `disable`, `disabled`, or any unrecognized value: disabled | `src/live_index/frecency.rs` |
| `SYMFORGE_COUPLING` | lazy | Unset, empty, or `lazy`: prepare co-change data on request. Truthy or `warm`: warm it at startup. `0`, `false`, `no`, `off`, `disable`, `disabled`: disabled. Unrecognized values mean lazy | `src/live_index/coupling/lifecycle.rs` |
| `SYMFORGE_COUPLING_VACUUM_EVERY` | `50` | Incremental coupling updates between SQLite compactions. `0` disables; an unparseable value means 50 | `src/live_index/coupling/store.rs` |
| `SYMFORGE_DEBUG_RANKING` | per query | Unset: ranking diagnostics only when a query passes `debug_ranking=true`. Truthy or `default-on`: diagnostics on every query. `0`, `false`, `no`, `off`, `disabled`, or any unrecognized value: diagnostics refused even when requested | `src/index_lifecycle/guidance/file_search.rs` |
| `SYMFORGE_WORKTREE_AWARE` | enabled | Worktree routing policy for the edit tools that take `working_directory`. Unset, empty, `1`, `true`, `yes`, `on`, or `explicit` (case-insensitive): an edit carrying `working_directory` is re-rooted into the matching `git worktree`. Any other value, including `0`, `false`, `no`, `off`, `disable`, and `disabled`, blocks routing before any write | `src/worktree.rs` |
| `SYMFORGE_TEE_MAX_COUNT` | `200` | Pre-write `tee/` copies retained. `0` disables count pruning | `src/edit_safety/tee.rs` |
| `SYMFORGE_TEE_MAX_AGE_DAYS` | `7` | Days a `tee/` copy is retained. `0` disables age pruning | `src/edit_safety/tee.rs` |
| `SYMFORGE_PROJECT_CONFIG_TRUST_MODE` | log only | `enforce` (case-insensitive) refuses edits while the project's `.symforge` config is untrusted or changed; anything else only appends a warning to the answer. Inspect with `symforge trust project-config status --project <path>` | `src/index_lifecycle/guidance/edit_body.rs` |
| `SYMFORGE_TRUST_PROJECT_CONFIG` | unset | Exactly `1` marks project config trusted, but only when a CI variable is set (`CI`, `GITHUB_ACTIONS`, `GITLAB_CI`, `BUILDKITE`, `CIRCLECI`, `JENKINS_URL`, `TEAMCITY_VERSION`, `TF_BUILD`, `APPVEYOR`, or `DRONE`); outside CI it is ignored with a warning | `src/edit_safety/trust.rs` |
| `SYMFORGE_STEL_FULL` | off | `1`, `true`, or `TRUE` restores the multi-line economics block on the trust envelope; the default is one line | `src/stel/envelope.rs` |
| `SYMFORGE_HOOK_VERBOSE` | off | Exactly `1` enables detailed stderr output from `symforge hook` | `src/cli/hook.rs` |

## Network exposure

Daemon and `symforge serve` HTTP are local coordination surfaces, not remote
production APIs. `symforge serve` listens on `127.0.0.1:8787` by default
(`--listen` overrides it; `--api-key-env <VAR>` names the variable holding a
bearer key). The daemon's default bind is loopback only; a non-loopback
`SYMFORGE_DAEMON_BIND` is rejected unless `SYMFORGE_DAEMON_ALLOW_NON_LOOPBACK` is
set, and that opt-in warns. `/health` stays unauthenticated so local readiness
checks can discover the daemon, and reports only *whether* auth is required, never
the token.

## Snapshot recovery

`SYMFORGE_INDEX_FOLDER_RESET=1` is the only variable that takes part in
recovery: set it on the serving process, call `index_folder`, then unset it.
The full procedure, what each quarantine directory holds, and how to roll back
to 10.x are on [Runtime Model, Recovery](Runtime-Model#recovery) and
[Index lifecycle (V11)](Runtime-Model#index-lifecycle-v11).

## Recommended baseline

The baseline writes the defaults explicitly: normal auto-indexing, loopback bind
hosts, a 30-second reconciliation sweep, daemon routing on, and no forced ranking
diagnostics. Each value below equals the built-in default, so applying it changes
nothing; it only pins the behavior.

> **Client env blocks win.** MCP clients launch SymForge with the `env` block
> `symforge init` wrote into their config. That block sets
> `SYMFORGE_SURFACE=full` (Claude Desktop: `compact`) and, for Codex on Linux,
> `SYMFORGE_NO_DAEMON=1`. Those values override your shell, so a shell `unset`
> cannot turn daemon routing back on for Codex on Linux. Edit the block in the
> client config to change them.

### PowerShell

Current terminal:

```powershell
$env:SYMFORGE_HOME = "$HOME\.symforge"
$env:SYMFORGE_AUTO_INDEX = "true"
$env:SYMFORGE_RECONCILE_INTERVAL = "30"
$env:SYMFORGE_SIDECAR_BIND = "127.0.0.1"
$env:SYMFORGE_DAEMON_BIND = "127.0.0.1"
Remove-Item Env:SYMFORGE_NO_DAEMON -ErrorAction SilentlyContinue
Remove-Item Env:SYMFORGE_DEBUG_RANKING -ErrorAction SilentlyContinue
```

Persist for the current Windows user:

```powershell
[Environment]::SetEnvironmentVariable("SYMFORGE_HOME", "$HOME\.symforge", "User")
[Environment]::SetEnvironmentVariable("SYMFORGE_AUTO_INDEX", "true", "User")
[Environment]::SetEnvironmentVariable("SYMFORGE_RECONCILE_INTERVAL", "30", "User")
[Environment]::SetEnvironmentVariable("SYMFORGE_SIDECAR_BIND", "127.0.0.1", "User")
[Environment]::SetEnvironmentVariable("SYMFORGE_DAEMON_BIND", "127.0.0.1", "User")
[Environment]::SetEnvironmentVariable("SYMFORGE_NO_DAEMON", $null, "User")
[Environment]::SetEnvironmentVariable("SYMFORGE_DEBUG_RANKING", $null, "User")
```

### CMD

Current terminal:

```bat
set SYMFORGE_HOME=%USERPROFILE%\.symforge
set SYMFORGE_AUTO_INDEX=true
set SYMFORGE_RECONCILE_INTERVAL=30
set SYMFORGE_SIDECAR_BIND=127.0.0.1
set SYMFORGE_DAEMON_BIND=127.0.0.1
set SYMFORGE_NO_DAEMON=
set SYMFORGE_DEBUG_RANKING=
```

Persist for the current Windows user:

```bat
setx SYMFORGE_HOME "%USERPROFILE%\.symforge"
setx SYMFORGE_AUTO_INDEX "true"
setx SYMFORGE_RECONCILE_INTERVAL "30"
setx SYMFORGE_SIDECAR_BIND "127.0.0.1"
setx SYMFORGE_DAEMON_BIND "127.0.0.1"
```

Open a new terminal after `setx`. `setx` cannot unset a variable; remove
`SYMFORGE_NO_DAEMON` or `SYMFORGE_DEBUG_RANKING` with the PowerShell
`SetEnvironmentVariable(..., $null, "User")` lines above.

### Linux Bash

Current shell:

```bash
export SYMFORGE_HOME="$HOME/.symforge"
export SYMFORGE_AUTO_INDEX=true
export SYMFORGE_RECONCILE_INTERVAL=30
export SYMFORGE_SIDECAR_BIND=127.0.0.1
export SYMFORGE_DAEMON_BIND=127.0.0.1
unset SYMFORGE_NO_DAEMON
unset SYMFORGE_DEBUG_RANKING
```

Persist in `~/.bashrc` (idempotent: rewrites its own marked block):

```bash
python3 - <<'PY'
from pathlib import Path
import re

path = Path.home() / ".bashrc"
start = "# >>> SymForge env >>>"
end = "# <<< SymForge env <<<"
block = """# >>> SymForge env >>>
export SYMFORGE_HOME="$HOME/.symforge"
export SYMFORGE_AUTO_INDEX=true
export SYMFORGE_RECONCILE_INTERVAL=30
export SYMFORGE_SIDECAR_BIND=127.0.0.1
export SYMFORGE_DAEMON_BIND=127.0.0.1
# <<< SymForge env <<<"""

text = path.read_text() if path.exists() else ""
pattern = re.compile(re.escape(start) + r".*?" + re.escape(end), re.S)
if pattern.search(text):
    text = pattern.sub(block, text)
else:
    if text and not text.endswith("\n"):
        text += "\n"
    text += block + "\n"
path.write_text(text)
PY
```

### macOS Zsh

Current shell:

```bash
export SYMFORGE_HOME="$HOME/.symforge"
export SYMFORGE_AUTO_INDEX=true
export SYMFORGE_RECONCILE_INTERVAL=30
export SYMFORGE_SIDECAR_BIND=127.0.0.1
export SYMFORGE_DAEMON_BIND=127.0.0.1
unset SYMFORGE_NO_DAEMON
unset SYMFORGE_DEBUG_RANKING
```

Persist in `~/.zshrc`:

```bash
python3 - <<'PY'
from pathlib import Path
import re

path = Path.home() / ".zshrc"
start = "# >>> SymForge env >>>"
end = "# <<< SymForge env <<<"
block = """# >>> SymForge env >>>
export SYMFORGE_HOME="$HOME/.symforge"
export SYMFORGE_AUTO_INDEX=true
export SYMFORGE_RECONCILE_INTERVAL=30
export SYMFORGE_SIDECAR_BIND=127.0.0.1
export SYMFORGE_DAEMON_BIND=127.0.0.1
# <<< SymForge env <<<"""

text = path.read_text() if path.exists() else ""
pattern = re.compile(re.escape(start) + r".*?" + re.escape(end), re.S)
if pattern.search(text):
    text = pattern.sub(block, text)
else:
    if text and not text.endswith("\n"):
        text += "\n"
    text += block + "\n"
path.write_text(text)
PY
```

## Optional policies

Examples use Bash. In PowerShell write `$env:NAME = "value"`; in CMD
`set NAME=value`.

### Force local in-process mode

```bash
export SYMFORGE_NO_DAEMON=1
```

### Use Code Mode (4-tool surface)

```bash
export SYMFORGE_SURFACE=code
```

Exposes only `code_search`, `code_execute`, `symforge_edit`, and `status`
(3,980 B `tools/list`, -94.0% schema overhead vs `full`). Clients registered by
`symforge init` carry `SYMFORGE_SURFACE=full` (Claude Desktop: `compact`) in
their config's `env` block, so set `"SYMFORGE_SURFACE": "code"` in that block (or
run `symforge serve --surface code`) to switch an MCP client. See
[Code Mode and CLI](Tool-Reference#code-mode-and-cli).

### Use the compact tool surface

```bash
export SYMFORGE_SURFACE=compact
```

Three tools instead of the full surface. A documented escape hatch for
token-sensitive setups, not recommended for general agent use. See
[[Tool-Reference]].

This export reaches only processes started from your shell. Clients registered
by `symforge init` carry `SYMFORGE_SURFACE=full` (Claude Desktop: `compact`) in
their config's `env` block, which overrides the shell; edit that block to change
a client's surface.

### Never auto-start a daemon

```bash
export SYMFORGE_DAEMON_AUTOSPAWN=off
```

Start one yourself with `symforge daemon`.

### Enable persistent frecency

```bash
export SYMFORGE_FRECENCY=1
```

Writes `.symforge/frecency.db`. Set `SYMFORGE_FRECENCY=false` to disable
collection entirely.

### Warm co-change on startup

```bash
export SYMFORGE_COUPLING=1
```

Unset `SYMFORGE_COUPLING` for lazy prepare-on-request behavior.

### Enable default ranking diagnostics

```bash
export SYMFORGE_DEBUG_RANKING=1
```

Most users should leave this unset and request `debug_ranking=true` per query.

### Cap the indexing thread pool

```bash
export SYMFORGE_INDEXING_THREADS=4
```

For tight-RAM hosts and PID-1 embedders.

### Write periodic snapshots

```bash
export SYMFORGE_CHECKPOINT_INTERVAL_SECS=300
```

### Keep only tracked files in the index

```bash
export SYMFORGE_EXCLUDE_UNTRACKED=1
```

### Turn off worktree routing for edits

```bash
export SYMFORGE_WORKTREE_AWARE=0
```

## Variables that do nothing

These are not read by the 12.0.0 source. Setting them has no effect:

- `SYMFORGE_ANALYTICS_DB_PATH`, `SYMFORGE_FRECENCY_DB_PATH`,
  `SYMFORGE_COUPLING_DB_PATH`: store locations follow the resolved project state
  placement, not an override. See [[Runtime-Model]].
- `SYMFORGE_STEL_COMPACT`: the one-line trust envelope is already the default.
  Use `SYMFORGE_STEL_FULL=1` for the full block.

Other `SYMFORGE_*` names that appear in the source are test-harness plumbing
(crash injection, replay child processes, `SYMFORGE_TEST_*`) and are not an
operator interface.

## Verify

After changing environment values:

```bash
symforge --version
symforge analytics status
```

Then call `health` from your MCP client and confirm the expected runtime,
capability, and local-store state. See also [[Runtime-Model]] and
[[Install-and-Client-Setup]].
