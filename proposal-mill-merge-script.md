Move the linear, deterministic path of `mill-merge` out of `SKILL.md` prose (591 lines, run as many separate LLM turns) into one script, `millpy-merge.py`, that prints one JSON result.
The model is called back only where judgment or a dialogue is needed.

## Why

`mill-merge` is slow mainly from round-trip latency: each numbered step is a separate tool-call turn, and the skill re-derives paths and config in inline `python -c` blocks.
Python start-up is not the bottleneck on Linux (empty interpreter 14 ms, `import _paths` 77 ms).
Fewer turns helps on every platform, with or without a later Go migration.

## Into the script (deterministic)

- Entry 1-5: resolve git root, wiki path, container path, config; `_marker.task_data`; inplace vs worktree mode and the stale-worktree edge; read `parent_branch` (with the `status_path` absent fallback); phase gate with the wiki fallback (`pr-pending`, `ready-to-merge`); cache `cached_task` and `cached_task_description`.
- Parent liveness check: `check_liveness`, then `resolve_dead_parent`.
- PR-state gate: `resolve_pr_state` and the routing on `merged` / `open` / `closed` / `none` (including the `error` halt).
- Step 1 merge lock (stale check, wait/poll up to 5 min) and Step 3 child branch.
- Step 4 citation scan (warn only) and cleanup commit, idempotent.
- Steps 5.5, 6, 7, 8 (preflight, archive tag, Home.md `[done]`, release lock) and the Step 9 report.
- Step 5 squash and push, including the rebase-retry, if it can be made deterministic; otherwise it stays a callback.

## Stays with the model (script returns a structured stop)

- `mill-merge-in` (Step 2) when it needs conflict resolution.
- Operator confirmation when a dead parent resolves to a successor branch (`resolved` / `fallback`); `cycle` halts outright.
- Any halt: script exits with a JSON `{"status": "halt", "reason": ..., "resume": ...}` and the skill reports it.
- Branch-protection fallback in Step 5.

## Shape

- Script is transactional (one call runs the whole sequence up to the first stop), which matches `workflow/SKILL.md` anti-pattern rule #2.
- Re-entry after a stop must stay idempotent: re-running the script resumes at the right step (the skill already relies on this for Step 4 and the PR path).
- `SKILL.md` shrinks to: invoke the script, act on the JSON result, the callbacks above, the rollback section. Target about 100 lines.
- Unit tests for the routing and the step ordering, in `plugins/mill/unit_tests/` with in-memory fixtures (no real git).

## Also measure (small, in this task)

Add a per-step wall-clock line to the script's report, so the next slow merge shows where the time went (script time vs. git/network vs. verify).
Wiki writes (`Home.md` `[done]`, push) should be one commit and one push per merge, not several.

## Care points

- ASCII only in `print()` output (Windows cp1252).
- Never `sed`; no `.wiki` text on a Bash command line (write the file, run the script).
- Windows/Cortex: keep imports lean; do not add new heavy imports to the hot path.
- After merge the plugin cache is frozen until `./update-plugins.sh`.
