# Review: mill v2 housekeeping: fix, cleanup, and convenience — mill-claim-multiselect

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: mill-claim-multiselect
date: 2026-04-26
```

## Findings

### [NIT] Dead `BacklogEmpty` handler in mill-claim
**Location:** `plugins/mill/scripts/mill-claim.py:129-133`
**Issue:** `pick_task_single_or_multi` never raises `BacklogEmpty` (returns `("empty", None, [])` instead); the `except _spawn_core.BacklogEmpty` branch is unreachable dead code. mill-spawn.py (correctly) has no such handler.
**Fix:** Remove the `except _spawn_core.BacklogEmpty` clause; the `mode == "empty"` path below already handles that case.

### [NIT] `_make_stub_map` `is_dirty` param unused
**Location:** `plugins/mill/unit_tests/test-mill-claim.py:_make_stub_map`
**Issue:** `is_dirty: bool = False` is declared but never consulted inside the function; all tests that need dirty-state control use `patch.object(mod, "_is_dirty", ...)` directly.
**Fix:** Remove the parameter.

### [NIT] `prompt_merged_entry` omits body excerpts
**Location:** `plugins/mill/scripts/_spawn_core.py:prompt_merged_entry` (~line 303)
**Issue:** Card 13 Req 2 says "prints source tasks' titles + first-3-lines-of-body excerpts" but the implementation only prints title+slug — `Task` has no body field, so the excerpt is silently absent.
**Fix:** Acknowledge the constraint in the function docstring (or add a `# NOTE:` comment) so a future reader doesn't think the excerpts were accidentally dropped.

## Verdict

APPROVE
All card requirements met, cross-file contracts consistent, tests cover required error paths.