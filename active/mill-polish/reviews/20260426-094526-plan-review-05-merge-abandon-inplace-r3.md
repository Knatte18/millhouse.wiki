# Review: mill v2 housekeeping: fix, cleanup, and convenience — 05-merge-abandon-inplace

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 05-merge-abandon-inplace
date: 2026-04-26
```

## Findings

### [BLOCKING] mill-merge Entry guard halts in-place execution before detection
**Step:** Card 14, Req 2 / SKILL.md Entry Step 1
**Issue:** The current SKILL.md Step 1 halts when `cwd` matches the main worktree entry; in-place tasks run from the hub (main worktree), so the guard fires before the new "Resolve in-place mode" step is ever reached.
**Fix:** Card 14 must explicitly modify the Entry guard to skip the halt when an active slug is present and `is_inplace` returns True (or restructure the entry so in-place detection precedes the worktree check).

### [BLOCKING] Card 15 assumes a worktree-remove step that does not exist in mill-abandon.py
**Step:** Card 15, Reqs 1–4
**Issue:** Current `mill-abandon.py` has no `git worktree remove` — it delegates cleanup to `mill-cleanup` and prints a message. Req 1 says "identify where worktree removal happens"; Req 2 says "before the worktree-remove step"; Req 4 says "existing flow unchanged" for non-inplace. These three requirements are mutually inconsistent against the actual code.
**Fix:** Card 15 must explicitly state that this card adds worktree + branch removal to `mill-abandon.py` for the non-inplace path (replacing the `mill-cleanup` delegation), and that `Req 4 "existing flow unchanged"` refers to the wiki-update portion only, not the removal step.

### [BLOCKING] `active_data` and `cfg` not loaded in mill-abandon.py; Card 15 doesn't add them
**Step:** Card 15, Req 2
**Issue:** `_inplace.is_inplace(active_data, git_root, cfg)` requires both an active-data dict (from `_active.read_all`) and a merged config dict; neither is present in current `mill-abandon.py`, and Card 15's requirement list has no load steps for either.
**Fix:** Add explicit requirements: load `active_data` via `_active.read_all(mill_dir)` and `cfg` via the same deep-merge pattern used in mill-merge, before the `is_inplace` call.

### [NIT] test-abandon.py vs test-mill-abandon.py naming inconsistency
**Step:** Card 15, Modifies field
**Issue:** Card 15 names the test file `test-abandon.py`; the overview's All Files Touched lists `test-mill-abandon.py`; convention is `test-<script-name>.py` → `test-mill-abandon.py`.
**Fix:** Align Card 15 to use `test-mill-abandon.py`.

### [NIT] test-inplace.py missing from overview All Files Touched
**Step:** Card 14, Creates field
**Issue:** Card 14 creates `plugins/mill/unit_tests/test-inplace.py` but the overview omits it from the master file list.
**Fix:** Add `plugins/mill/unit_tests/test-inplace.py` to the overview's All Files Touched.

## Verdict

REQUEST_CHANGES — three blockers: entry guard, missing worktree-remove step, and missing variable loads in mill-abandon.