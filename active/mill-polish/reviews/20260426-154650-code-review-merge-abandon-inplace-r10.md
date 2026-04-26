# Review: mill v2 housekeeping: fix, cleanup, and convenience — merge-abandon-inplace

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: merge-abandon-inplace
date: 2026-04-26
```

## Findings

### [BLOCKING] Stale-worktree test missing `resolve_worktrees_dir` patch
**Location:** `plugins/mill/unit_tests/test-cleanup.py:246–312` (stale-worktree test)
**Issue:** The test pre-creates `tmp / "worktrees" / "my-task"` as the stale dir but never patches `_paths.resolve_worktrees_dir`. In `_resolve_inplace_mode`, `_paths.resolve_worktrees_dir({}, hub_root)` is called unpatched; if `resolve_path("worktrees", tmp / "hub")` returns anything other than `tmp / "worktrees"` (e.g. `tmp / "hub-worktrees"` under a prefix convention), `worktree_dir.is_dir()` is False, the stale-worktree branch is skipped, `_inplace.is_inplace` is called instead (branch matches, resolved dir absent → True), and `_resolve_inplace_mode` returns `("inplace", ...)` via the `is_inplace` path — not via `prompt_stale_worktree`. The `mock_prompt.called` assertion then fails. Contrast with `test-inplace.py` which correctly patches `_inplace.resolve_worktrees_dir` throughout.
**Fix:** Add `patch("mill_cleanup._paths.resolve_worktrees_dir", return_value=tmp / "worktrees")` to the stale-worktree test context; this patches the shared module attribute and covers both `_resolve_inplace_mode` and the `_inplace.is_inplace` fallback.

### [NIT] `wiki_relative_paths` param received but never written by helpers
**Location:** `plugins/mill/scripts/mill-cleanup.py:195,245` (`_apply_inplace_record`, `_apply_worktree_record`)
**Issue:** Both helpers accept `wiki_relative_paths: list[str]` but never append to it; `apply_plan` appends `active/<slug>` directly. The docstring notes "kept for symmetry" but callers cannot reason about list mutations from the signature.
**Fix:** Drop the parameter from both helpers and pass `record` or let `apply_plan` own all list mutations — or document the invariant explicitly so future readers don't add appends in the wrong place.

## Verdict

REQUEST_CHANGES — one BLOCKING test correctness gap in the stale-worktree case.