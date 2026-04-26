# Review: mill v2 housekeeping: fix, cleanup, and convenience — merge-abandon-inplace

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: merge-abandon-inplace
date: 2026-04-26
```

## Findings

### [BLOCKING] test-cleanup.py missing junction and marker assertions

**Location:** `plugins/mill/unit_tests/test-cleanup.py` — in-place test (~line 164) and stale-worktree test (~line 220)
**Issue:** Plan requirement 7 explicitly mandates three extra assertions per case: no `git worktree remove` (present), `git branch -d/-D` called (present), **`.active` junction removed** (absent), **`active.slug.md` deleted** (absent). Both in-place tests patch `_junction.remove` but never assert it was called, and neither verifies `active.slug.md` is gone after `apply_plan`.
**Fix:** Capture the `_junction.remove` mock and assert `mock_junction_remove.call_args_list` contains a call with `hub_root / ".active"`. For the marker, assert `(hub_root / ".millhouse" / "active.slug.md").exists() == False` after `apply_plan` (the file is created by `_active.write` in the test setup and deleted by `_apply_inplace_record` via real filesystem in the tempdir).

---

### [NIT] Local import inside `_resolve_inplace_mode`

**Location:** `plugins/mill/scripts/mill-cleanup.py:_resolve_inplace_mode` (near `worktrees_dir = resolve_worktrees_dir(...)`)
**Issue:** `from _paths import resolve_worktrees_dir` is a local function-level import even though `import _paths` already appears at module level.
**Fix:** Replace with `_paths.resolve_worktrees_dir(cfg, hub_root)`.

---

### [NIT] `_status.py` modified but listed only in Reads, not Modifies

**Location:** Plan card 16 Reads/Modifies lists; `plugins/mill/scripts/_status.py`
**Issue:** `read_parent_branch` is a new public function added to `_status.py`, but the card lists `_status.py` only under `Reads:` and the overview's "All Files Touched" omits it entirely. The implementation correctly follows the plan's "preferred" wording, making this a plan gap rather than an implementer error — but it should be noted for self-report.
**Fix:** No code change; record in mill-self-report that the card's Modifies list was incomplete.

---

### [NIT] Stop-on-first-failure test structure in `test-inplace.py` and `test-mill-merge-inplace.py`

**Location:** `plugins/mill/unit_tests/test-inplace.py:main`, `test-mill-merge-inplace.py:main`
**Issue:** Both `main()` functions use `try/except AssertionError` around the whole test loop, stopping at first failure. `test-mill-spawn.py` collects all failures before returning — making the pattern inconsistent and hiding later failures when an early test breaks.
**Fix:** Mirror the collect-all-failures pattern from `test-mill-spawn.py` (loop, catch per test, append to `failures`).

## Verdict

REQUEST_CHANGES — one BLOCKING gap: `test-cleanup.py` is missing plan-mandated assertions for junction removal and marker deletion in both in-place test cases.