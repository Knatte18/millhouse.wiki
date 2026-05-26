# Background worker + shell-metadata edge cases

## Why

Three small environmental edge cases that bite individually but share no architectural fix. Grouped because each is ~1-file scope and they collectively cause flaky failures in `millpy-bg`-mediated work on Windows.

## What needs to happen

### `_bg.is_bg_worker_alive` WinError 87 (#364)

`os.kill(pid, 0)` raises `OSError(WinError 87, "Invalid parameter")` on Windows when the PID is recycled to a process the caller has no rights to. The helper currently lets the exception propagate. Catch `OSError` + treat as alive=False (with a debug log) so stale-PID detection works on Windows.

### millpy-bg missing EXIT sentinel on early crash (#365)

When the child process crashes before writing its JSON summary, `millpy-bg.py` exits without writing `[mill-bg] EXIT` to the log file. The Builder polls forever waiting for the sentinel. Wrap child-spawn in `try/finally` so EXIT is always written, even on `OSError` / `subprocess.SubprocessError`.

### Shell metadata vs Bash tool (#355)

The harness env metadata reports `Shell: PowerShell`, but the Bash tool always uses POSIX shell regardless. Claude then emits `Test-Path` / PowerShell syntax that the Bash tool fails to parse. Either fix the metadata to report `bash`, or document that Bash tool is POSIX regardless of metadata. Most likely a CLAUDE.md update in this repo + an upstream issue at anthropic for the harness metadata.

## Done when

All 3 issues closed; `_bg.is_bg_worker_alive` returns cleanly on Windows; `millpy-bg.py` always writes the EXIT sentinel; harness env metadata or repo CLAUDE.md disambiguates the shell.

## Sources

- #355, #364, #365
