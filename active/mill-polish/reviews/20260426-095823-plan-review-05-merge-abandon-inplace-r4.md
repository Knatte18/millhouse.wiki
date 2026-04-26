# Review: mill v2 housekeeping: fix, cleanup, and convenience — 05-merge-abandon-inplace

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 05-merge-abandon-inplace
date: 2026-04-26
```

## Findings

### [BLOCKING] In-place merge body: Steps 1–2 applicability unspecified
**Step:** Card 14, Requirement 2 (merge body new step)
**Issue:** Plan says "add a new step… skip `git worktree remove`" but never says whether Steps 1 (acquire merge lock on parent — resolves parent worktree path, which doesn't exist in-place) and 2 (invoke mill-merge-in — assumes child-worktree context) apply or are bypassed. Implementer is left to guess; both steps will break silently for in-place mode.
**Fix:** Explicitly state that `mode == "inplace"` bypasses Step 1 and Step 2 entirely, then documents the in-place merge sequence as a standalone path (checkout parent → squash-merge → branch -d → run Steps 5–8 unchanged).

### [BLOCKING] Test file name conflict: `test-cleanup.py` vs `test-mill-cleanup.py`
**Step:** Card 15, Modifies field
**Issue:** Card 15 says `Modifies: plugins/mill/unit_tests/test-cleanup.py`, but the overview's "All Files Touched" lists `plugins/mill/unit_tests/test-mill-cleanup.py`. These are two different paths; the implementer will either create a spurious new file or edit the wrong one.
**Fix:** Align Card 15's Modifies entry to `plugins/mill/unit_tests/test-mill-cleanup.py` (matching the overview).

### [NIT] `active_data` source unspecified in new Step 1 wording
**Step:** Card 14, Requirement 2 (new Step 1 wording)
**Issue:** Step 1 says "Read active slug via `_active.read_slug`" then immediately passes `active_data` (a dict) to `_inplace.is_inplace`, but `read_slug` returns a string. The dict comes from `_active.read_all`, which is referenced only in the inline condition block, not in the step wording itself.
**Fix:** Change wording to "Call `_active.read_all(Path('.millhouse'))` → `active_data`; extract slug from it. Load config…" so the source of `active_data` is unambiguous.

## Verdict

REQUEST_CHANGES — two BLOCKINGs; merge-body path underspecification and test file name conflict.