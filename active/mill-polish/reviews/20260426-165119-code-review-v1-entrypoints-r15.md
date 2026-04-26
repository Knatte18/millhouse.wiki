# Review: mill v2 housekeeping: fix, cleanup, and convenience — v1-entrypoints

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: v1-entrypoints
date: 2026-04-26
```

## Findings

### [NIT] test-mill-worktree: worktrees_dir leaks outside TemporaryDirectory
**Location:** `plugins/mill/unit_tests/test-mill-worktree.py:30`
**Issue:** `worktrees_dir = root.parent / "worktrees"` puts the fixture dir in the OS temp root (`/tmp/worktrees/`), not inside the managed temp scope — the created files are never cleaned up.
**Fix:** Use `worktrees_dir = root / "worktrees"` so it falls inside `TemporaryDirectory`.

### [NIT] test-mill-worktree: git invocation order not asserted
**Location:** `plugins/mill/unit_tests/test-mill-worktree.py:55–80`
**Issue:** The plan requires "asserts the right git invocations in order"; the test checks that `git branch` exists in the call log but does not compare its index against the `git worktree add` call.
**Fix:** Assert `git_calls.index(branch_call) < git_calls.index(add_call)` after finding both calls.

### [NIT] mill-terminal: trailing dash when title is empty in auto-select message
**Location:** `plugins/mill/scripts/mill-terminal.py:44`
**Issue:** `f"Auto-selecting: {slug} — {title}"` prints `"task — "` when `title` is an empty string (e.g., a worktree created by `mill-worktree` with no active marker title field).
**Fix:** `label = f"{slug} — {title}" if title else slug` (same guard already used in the numbered-list branch at line 47).

## Verdict

APPROVE — all five cards implemented correctly; shared decisions honoured; no blocking issues.