# Review: mill v2 housekeeping: fix, cleanup, and convenience — v1-entrypoints

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: v1-entrypoints
date: 2026-04-26
```

## Findings

### [BLOCKING] `_load_config`/`_deep_merge` duplicated in 4 batch-created files
**Location:** `mill-color.py`, `mill-terminal.py`, `mill-vscode.py`, `mill-worktree.py` (each defines both functions verbatim)
**Issue:** All four files created by this batch contain identical `_load_config` and `_deep_merge` helpers; the review criteria require flagging any within-batch utility duplication as blocking. The TODO comment in `mill-worktree.py` acknowledges the debt but a comment is not a plan decision.
**Fix:** Extend the batch plan's `Creates:` to include `plugins/mill/scripts/_config.py`; extract both helpers there; have all four (and `mill-spawn.py`) import from it.

### [BLOCKING] Create test silently skips `parent.txt` verification
**Location:** `plugins/mill/unit_tests/test-mill-worktree.py` (create test block)
**Issue:** `capture_run` intercepts `git branch feature-x` and returns a mock success without running the real command, so the branch never exists in the repo. The subsequent `git worktree add` call is delegated to real git (falls through `capture_run`), fails because the branch is absent, and `_cmd_create` returns 1. The `elif rc == 0:` parent.txt assertion block is therefore unreachable; every run prints the `else` "PASS: git branch invocation verified" message, giving a false green while the plan's parent-branch-tracking requirement goes untested.
**Fix:** In `capture_run`, also intercept the `worktree add` command (match `"worktree" in argv and "add" in argv`), create `worktrees_dir / "feature-x"` on disk, and return a mock success so the flow can complete and parent.txt can be written and verified.

### [NIT] Inconsistent separator in picker labels
**Location:** `plugins/mill/scripts/mill-vscode.py` (label assignments in picker and `--list` blocks)
**Issue:** Uses `" -- "` (ASCII double-hyphen) while `mill-terminal.py` uses `" — "` (em dash); the Shared Decision format specifies `1) Label — short description`.
**Fix:** Change both `" -- "` occurrences in `mill-vscode.py` to `" — "`.

## Verdict

REQUEST_CHANGES
Two blocking findings: 4-way utility duplication requiring a plan file addition, and a test-design flaw that leaves parent.txt tracking unverified.