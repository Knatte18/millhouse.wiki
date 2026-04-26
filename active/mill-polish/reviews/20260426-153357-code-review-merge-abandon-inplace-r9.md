# Review: mill v2 housekeeping: fix, cleanup, and convenience — merge-abandon-inplace

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: merge-abandon-inplace
date: 2026-04-26
```

## Findings

### [BLOCKING] `_status.py` modified but absent from `Modifies:` and `All Files Touched`
**Location:** `plugins/mill/scripts/_status.py` (new `read_parent_branch` function)
**Issue:** Card 16's `Modifies:` lists only `mill-cleanup.py` and `test-cleanup.py`; the batch overview's `All Files Touched` also omits `_status.py`. The requirements text says "preferred" to add the helper to `_status.py`, but the formal plan file was not updated before implementation — violating the out-of-plan-files rule.
**Fix:** Update `05-merge-abandon-inplace.md` to add `_status.py` to Card 16 `Modifies:` and the overview `All Files Touched`, then re-submit.

### [BLOCKING] Stale-worktree cleanup test bypasses stale-detection logic
**Location:** `plugins/mill/unit_tests/test-cleanup.py` (stale-worktree test block)
**Issue:** Plan requires mocking `input` to `"1"` so `_resolve_inplace_mode`'s branch-match + worktree-dir detection and `prompt_stale_worktree` call are exercised end-to-end. Instead the test patches `_resolve_inplace_mode` to `"inplace"` directly — the actual stale-detection logic is never executed.
**Fix:** Remove the `_resolve_inplace_mode` patch; mock `_inplace.prompt_stale_worktree` (or `builtins.input`) to return `"inplace"` so the real `_resolve_inplace_mode` runs and calls `prompt_stale_worktree` as the plan specified.

### [NIT] `read_parent_branch` has no direct unit tests
**Location:** `plugins/mill/scripts/_status.py` (`read_parent_branch`)
**Issue:** Function is covered only indirectly via the in-place cleanup fixture; edge cases (absent `parent:` key, malformed yaml, missing file) are untested.
**Fix:** Add three direct cases in `test-cleanup.py` (or a future `test-status.py`): missing file → `None`, absent `parent:` key → `None`, well-formed → correct branch string.

### [NIT] Double-read of `active.slug.md` in `_apply_inplace_record`
**Location:** `plugins/mill/scripts/mill-cleanup.py` (`_apply_inplace_record`, first ~5 lines)
**Issue:** `_active.read_all` is called again here to get `task_branch`, but `_resolve_inplace_mode` already read the same file and validated the slug. The branch could be passed as a parameter instead.
**Fix:** Pass `task_branch` (or the full `active_data`) from `_resolve_inplace_mode` / `apply_plan` into `_apply_inplace_record` to avoid the redundant read.

## Verdict

REQUEST_CHANGES
Two BLOCKINGs: unregistered `_status.py` modification and stale-worktree test that never exercises the detection path.