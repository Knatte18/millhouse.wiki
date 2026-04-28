# Review: 7 — par-B — Bug-rydding i review-subsystem — 02-resolve-ref-paths-refactor

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 02-resolve-ref-paths-refactor
date: 2026-04-28
```

## Findings

### [BLOCKING] `mill-review-plan.py` missing from Card 8 Reads
**Step:** Card 8, step 4
**Issue:** Step 4 instructs the implementer to verify (and update if necessary) that `mill-review-plan.py` already forwards `wiki_root` to `run()`. Verification requires reading the file, but `mill-review-plan.py` is absent from Card 8's `Reads:` field.
**Fix:** Add `plugins/mill/scripts/mill-review-plan.py` to Card 8's `Reads:` list.

### [NIT] Card 9 import step omits `resolve_ref_paths`
**Step:** Card 9, Part B, step 1
**Issue:** Step 1 says to update the import block to include `compute_creates_union` but does not name `resolve_ref_paths`, which is required by the new tests added in step 3. Without the import, those tests would NameError.
**Fix:** Extend step 1 to read: "include `compute_creates_union` and `resolve_ref_paths`."

### [NIT] Stale comment at `future.result()` after ReviewError wrap
**Step:** Card 8, step 7
**Issue:** The existing comment `# propagates ReviewError from parse_verdict` at the `future.result()` call in `run()` becomes inaccurate once the body is wrapped in `try/except ReviewError` — ReviewError is now caught inside `_review_one_batch` and turned into an ERROR entry, not propagated outward.
**Fix:** The card should note that the comment at `future.result()` must be updated or removed.

## Verdict

REQUEST_CHANGES — one BLOCKING: `mill-review-plan.py` absent from Card 8 `Reads:`.