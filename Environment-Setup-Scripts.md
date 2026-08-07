# Environment Setup Scripts

Platform-specific snippets for setting SymForge environment variables. See the
[README environment section](https://github.com/special-place-ai-heaven/symforge/blob/main/README.md#environment)
and [[Runtime-Model]] for the current variable reference.

> **When to use these**
>
> Most users do not need to set anything. Use these only when you want explicit
> defaults in a shell profile, need to pin local-vs-daemon behavior, or want to
> enable optional persistent stores.

## Recommended Baseline

The baseline keeps normal auto-indexing, default local bind hosts, session
frecency, lazy co-change preparation, and no forced ranking diagnostics.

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

Open a new terminal after `setx`.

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

Persist in `~/.bashrc`:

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

## Optional Policies

### Force local in-process mode

```bash
export SYMFORGE_NO_DAEMON=1
```

PowerShell:

```powershell
$env:SYMFORGE_NO_DAEMON = "1"
```

### Enable persistent frecency

```bash
export SYMFORGE_FRECENCY=1
```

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

For tight-RAM hosts and PID-1 embedders. Invalid or zero values fall back to the
rayon default with a logged warning.

> **Removed on 2026-08-07**
>
> This page previously showed `SYMFORGE_ANALYTICS_DB_PATH`,
> `SYMFORGE_FRECENCY_DB_PATH`, and `SYMFORGE_COUPLING_DB_PATH` as local database
> path overrides. **No such variables are read by the source.** Setting them does
> nothing. Store locations follow the resolved project state placement; see
> [[Runtime-Model]] for the authoritative variable list.

## Verify

After changing environment values:

```bash
symforge --version
symforge analytics status
```

Then call `health` from your MCP client and confirm the expected runtime,
capability, and local-store state.
