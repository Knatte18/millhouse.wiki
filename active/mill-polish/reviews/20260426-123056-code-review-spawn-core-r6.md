# Review: mill v2 housekeeping: fix, cleanup, and convenience — spawn-core

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: spawn-core
date: 2026-04-26
```

## Findings

### [NIT] Happy-path test verifies calls but not order
**Location:** `plugins/mill/unit_tests/test-mill-spawn.py:173-203`
**Issue:** The plan says "assert `main()` calls them in the right order with the right args"; the test asserts each helper was called but uses separate `assert_called_once()` checks with no order verification — a reordered call sequence would still pass.
**Fix:** Use `mock.call_args_list` on a parent `MagicMock` with `attach_mock` to capture insertion-ordered calls, then assert the sequence.

### [NIT] `recreate_active_junction` misses broken Windows junctions
**Location:** `plugins/mill/scripts/_spawn_core.py:199`
**Issue:** `link_path.exists() or link_path.is_symlink()` is False for a broken Windows junction (target deleted), so `_junction.remove` is skipped and the subsequent `_junction.create` raises `ValueError` on a stale reparse point.
**Fix:** Mirror `_junction.remove`'s guard: use `os.path.lexists(str(link_path))` instead, which returns True even for broken junctions.

## Verdict

APPROVE
All card requirements met; both findings are minor and non-blocking.