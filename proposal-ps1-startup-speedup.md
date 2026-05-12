# PS1 script startup speedup — background

## Why

The `.millhouse/*.ps1` wrappers have become noticeably slower. Before investigating
fixes, the task must **benchmark** to confirm where the time actually goes — the
cause is not obvious without measurement.

## Step 1 — Benchmark first

Profile each layer of the call chain with `Measure-Command`:

```powershell
# PS1 wrapper overhead (cache scan + uv run + Python import + script logic):
Measure-Command { & "c:/Code/millhouse/wts/millhouse/.millhouse/millpy-status.ps1" }

# uv run alone:
$latest = (Get-ChildItem "$HOME\.claude\plugins\cache\millhouse\mill" -Directory | Sort-Object Name -Descending | Select-Object -First 1).FullName
Measure-Command { uv run --project $latest python -c "print('ok')" }

# Direct venv Python alone:
Measure-Command { & "$latest\.venv\Scripts\python.exe" -c "print('ok')" }

# Python import overhead (importing all helpers):
Measure-Command { & "$latest\.venv\Scripts\python.exe" -c "import _config, _paths, _tasks_md, _wiki" }

# _probe_windows (vscode process scan):
Measure-Command { & "$latest\.venv\Scripts\python.exe" -c "import _vscode_processes; _vscode_processes._probe_windows()" }
```

Record results before touching anything. The bottleneck dictates the fix.

## Known candidates (to verify with benchmarks)

| Candidate | Where | Likely cost |
|---|---|---|
| `uv run` startup | All PS1 wrappers | Probably small (Rust + warm venv) |
| Python interpreter startup + imports | All scripts | ~50–150ms |
| `_probe_windows()` PowerShell spawn | millpy-vscode.py only | Likely large (spawns powershell.exe) |
| `Get-ChildItem \| Sort-Object` cache scan | All PS1 wrappers | Probably negligible |
| Per-worktree `_load_config` in filter | millpy-vscode.py only | Scales with active worktree count |

## Likely fixes (after benchmarking confirms)

1. **Direct venv Python** — replace `uv run --project $latest` with
   `& "$latest\.venv\Scripts\python.exe"` in mill-setup's PS1 generation (Phase 4.7).
   Eliminates uv overhead if that turns out measurable.

2. **Skip or lazy-load `_probe_windows`** — if PowerShell spawn is the main culprit
   in millpy-vscode.py, skip it by default and only filter already-open windows when
   `--filter-open` flag is passed.

3. **Hardcode `$latest` in PS1** — mill-setup writes the version at setup time, so
   the `Get-ChildItem | Sort-Object` cache-scan can be replaced with a hardcoded path.
   mill-setup regenerates the PS1 on `update-plugins` anyway.

4. **Lazy imports** — if Python import overhead is significant, defer heavy imports
   (e.g. `_vscode_processes`, `_spawn_core`) until they are actually needed.

## What the task should NOT do

- Optimize without benchmarking first — fixes should be data-driven.
- Change script behaviour, only startup performance.
