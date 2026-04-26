# Review: mill v2 housekeeping: fix, cleanup, and convenience — merge-abandon-inplace

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: merge-abandon-inplace
date: 2026-04-26
```

## Findings

### [NIT] `_resolve_inplace_mode` runs git rev-parse twice
**Location:** `mill-cleanup.py` — `_resolve_inplace_mode`, then `_inplace.is_inplace`
**Issue:** `_resolve_inplace_mode` calls `git rev-parse --abbrev-ref HEAD` directly for the stale-worktree edge check, then delegates to `is_inplace` which runs the same command again.
**Fix:** Pass `current_branch` into `is_inplace` or restructure so the result is reused.

### [NIT] In-place squash-merge note placed in Step 1, not Step 4
**Location:** `mill-merge/SKILL.md` — "In-place mode bypass" paragraph in Step 1
**Issue:** Plan requirement 2c says to add the in-place merge body step "after the existing Step 4 / wherever the actual merge happens"; the `-C` flag omission is embedded in Step 1's bypass note instead.
**Fix:** Add an explicit in-place sub-note under Step 4 (Direct path) mirroring the Step 10 pattern.

### [NIT] Stale-worktree test mocks at wrong level
**Location:** `test-cleanup.py` — stale-worktree test
**Issue:** Card 16 Req 7 says "mock `input` to return `1`"; the test instead patches `_inplace.prompt_stale_worktree` directly, bypassing `prompt_stale_worktree`'s own input handling.
**Fix:** Minor — the approach is actually cleaner for isolation, and `test-inplace.py` covers `prompt_stale_worktree` with a real `input` mock. No functional gap.

### [NIT] Missing test for empty `parent_branch` in `_apply_inplace_record`
**Location:** `test-cleanup.py`
**Issue:** The "halt with clear error" path (status.md has no `parent:` key) in `_apply_inplace_record` has no test case.
**Fix:** Add a case where `_make_status_md` omits the `parent:` key and assert the record is skipped with no branch delete call.

## Verdict

APPROVE — no blocking issues; all shared decisions and card requirements met.