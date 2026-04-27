## Summary

Bash-tool's `run_in_background: true` skriver stdout/stderr til `AppData\Local\Temp\claude\<session>\tasks\<id>.output` — bryter mill:conversation-regelen om at ephemerals hører til `.scratch/`. Ny `mill-bg.py` som wrapper en prosess og skriver output til `.scratch/<slug>.output`.

## Scope

Ny `plugins/mill/scripts/mill-bg.py` (med shortcut wrapper hvis den infrastrukturen finnes). Tar en kommando, kjører den i bakgrunnen, skriver stdout/stderr til `.scratch/<slug>.output`. Returner PID for monitorering.

## Original GitHub issues (verbatim)

### Issue #9 — mill-bg: project-local backgrounding helper that respects .scratch/

**Labels:** enhancement

## Feedback

Today the assistant uses Bash tool's `run_in_background: true` to launch long-running commands (e.g. `mill-review-plan.py`, `mill-review-discussion.py`). The Claude Code harness pipes stdout/stderr from these to `AppData\Local\Temp\claude\<session>\tasks\<id>.output` — violating `mill:conversation`'s explicit "never write to system temp" rule. The harness path is OUT of mill's control.

User has emphasized this multiple times: ephemerals belong in project-local `.scratch/`, not user-global temp.

## Suggested fix

Add `plugins/mill/scripts/mill-bg.py` (with shortcut wrapper at `.millhouse/mill-bg.py` in the same shortcut set as `mill-list.py` etc.). API:

```bash
python .millhouse/mill-bg.py --slug review-plan-r5 -- python plugins/mill/scripts/mill-review-plan.py
```

Behaviour:

- Computes `<git_root>/.scratch/bg-<YYYYMMDD-HHMMSS>-<slug>.log` as the output path.
- Spawns `subprocess.Popen(<cmd>, stdout=open(log_path, 'w'), stderr=subprocess.STDOUT, start_new_session=True)`.
- Returns IMMEDIATELY (parent exits) after printing `pid=<N> log=<path>` to stdout.
- The detached child writes everything to `.scratch/`.

The assistant invokes `mill-bg.py` as a foreground Bash call (returns in <1s), then polls / reads the log file as needed. No `run_in_background:true` needed in any mill workflow; harness Temp is bypassed entirely.

## Why mill needs this rather than a CC harness change

- Project-local `.scratch/` is the contract; harness paths are CC-internal and may change.
- `mill-bg` lets the user `tail -f .scratch/bg-*.log` directly, no harness magic.
- The wrapper-list installation (Phase 4.7 in mill-setup) gets one more entry; trivial.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:15:00Z
