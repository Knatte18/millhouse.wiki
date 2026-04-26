# Review: mill v2 housekeeping: fix, cleanup, and convenience — 08-v1-entrypoints

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 08-v1-entrypoints
date: 2026-04-26
```

## Findings

### [BLOCKING] Card 23 silently depends on Card 22
**Step:** Batch Scope + Cards 22/23
**Issue:** The Batch Scope states "Cards 21-25 may be implemented in any order within the batch (no inter-card deps inside this batch)," but Card 23 (`mill-vscode.py`) requires `_spawn_core.discover_active_worktrees` which is added by Card 22. Implementing 23 before 22 causes an `AttributeError` at runtime and in tests.
**Fix:** Correct the scope statement to read "Card 23 must follow Card 22"; add a `depends-on: [22]` note to Card 23's header.

### [BLOCKING] `_paths.resolve_short_name` used in Card 21 but Batch 08 lacks dep on Batch 06
**Step:** Card 21, requirement 2
**Issue:** Card 21's fallback path says "derive title from `_paths.resolve_short_name`." Batch 06 ("repo-shortname-vscode-title") is the obvious origin of that function; Batch 08 only declares `depends-on: [helper-modules]` (Batch 02). If Batch 08 executes before Batch 06, Card 21 fails with `AttributeError: module '_paths' has no attribute 'resolve_short_name'`.
**Fix:** Either add `repo-shortname-vscode-title` to Batch 08's `depends-on`, or confirm `resolve_short_name` is part of Batch 02's scope (requiring a corresponding update to Batch 02's file list and Batch 06's description).

### [NIT] Card 25 tests happy path only — no coverage of GhError exit-1 path
**Step:** Card 25, requirement 5
**Issue:** The stated exit codes include "1 on `_gh_issues.fetch` raising," but the test specification only covers the success case (mock returns fixture list). The `GhError` → exit-1 path has no test.
**Fix:** Add one test: mock `_gh_issues.fetch` to raise `GhError("auth failure")`; assert `main([])` returns `1`.

## Verdict

REQUEST_CHANGES — two BLOCKINGs: hidden inter-card dependency and an undeclared batch dependency on Batch 06.