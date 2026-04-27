# Review: (bug 1) Worktree context-fixes: parent.txt fallback + path resolution

```yaml
verdict: GAPS_FOUND
reviewer_model: sonnetmax_tool
reviewed_file: wiki/active/mill-merge-parent-fallback/discussion.md
date: 2026-04-27
```

## Findings

### [GAP] Existing `render_initial` call sites omitted from scope
**Section:** Scope → `unit_tests/test-status.py`; Testing
**Issue:** `render_initial` gains two required params (`slug`, `branch`). Confirmed 6 existing calls in `unit_tests/test-status.py` (lines 25, 98, 112, 125, 167, 184) and 1 in `unit_tests/test-abandon.py` (line 26) all use the old 4-param signature — every one will fail with `TypeError`. Scope says "add cases" to `test-status.py` (not update existing ones); `test-abandon.py` is not mentioned; the `write_initial_status(` grep hint misses direct `render_initial(` callers entirely.
**Fix:** Add to scope: "update all existing `render_initial(...)` calls in `unit_tests/test-status.py` and `unit_tests/test-abandon.py` to pass the new `slug=` and `branch=` args."

### [NOTE] `mode='worktree'` "removed entirely" may mislead plan writer
**Section:** Technical context → mill-merge SKILL.md
**Issue:** "The `mode='worktree'` path is removed entirely" but verified in SKILL.md: the stale-worktree edge (line 21) and Step 10 "Worktree mode" both legitimately use `mode='worktree'` for claimed tasks; only the `_active.ActiveError` → `mode='worktree'` path is being replaced by an early halt.
**Fix:** Tighten wording to "the unclaimed-worktree path (set by `ActiveError`) is removed; the stale-worktree edge and Step 10's `mode='worktree'` label remain."

## Verdict

GAPS_FOUND  
One confirmed gap: existing `render_initial` callers in two test files will break and are absent from scope.