# Review: 7 — par-B — Bug-rydding i review-subsystem — 05-need-context-resume-fallback

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 05-need-context-resume-fallback
date: 2026-04-28
```

## Findings

### [NIT] Card 22 omits import list for `_review_plan.py`
**Step:** Card 22 (both Part A and Part B)
**Issue:** Card 21 explicitly enumerates the three new imports to add to `_review_code.py`; Card 22 says only "mirror Card 21's logic" without listing `parse_missing_context`, `build_reattached_section`, `resolve_existing_paths` as needing to be added to `_review_plan.py`'s import block.
**Fix:** Add an explicit "Add to `_review_plan.py` imports" note matching Card 21's import enumeration note.

### [NIT] Card 23 `build_reattached_section` test needs real on-disk file
**Step:** Card 23 — `build_reattached_section` test cases
**Issue:** The assertion "verify by checking the path string appears in the output" can only pass if a real temp file is created first; `bulk_files` silently skips non-existent paths and the `--- FILE: <path> ---` delimiter never appears.
**Fix:** Spell out "create a temp file via `tempfile.NamedTemporaryFile` / `TemporaryDirectory`" in the test requirement (consistent with existing test-review-common.py conventions but not stated here).

## Verdict

APPROVE
Two NITs; no blocking defects. Retry semantics, guard conditions, and ERROR-dict mirroring are sound.