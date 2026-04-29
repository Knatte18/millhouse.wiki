# Review: 7 — par-B — Bug-rydding i review-subsystem — need-context-resume-fallback

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: need-context-resume-fallback
date: 2026-04-29
```

## Findings

### [NIT] Outer ReviewError handler in `_review_one_batch` missing `"session_id"`
**Location:** `_review_plan.py` — `except ReviewError` at the bottom of `_review_one_batch`
**Issue:** The outer catch-all handler returns `{"scope", "round", "verdict", "file", "error"}` — no `"session_id"` — while both the first-pass LLMError handler and the new retry LLMError handler include `"session_id": None`. Pre-existing from batch 03, not introduced here, but leaves one code path that produces a structurally inconsistent entry.
**Fix:** Add `"session_id": None` to the outer `except ReviewError` return dict (trivial one-liner).

### [NIT] Triplicated `write_review_file` + `reviews.append` in holistic block
**Location:** `_review_plan.py` — holistic section of `run()`
**Issue:** Three branches (retry-succeeded, empty-missing-paths, non-NEED_CONTEXT) each independently call `write_review_file` + `print` + `reviews.append` with identical shapes. No functional bug; only DRY.
**Fix:** Extract to a one-line local helper `_write_and_append(raw, verdict, session_id)` inside the `else` clause — cosmetic but makes control flow clearer.

## Verdict

APPROVE
All four cards are fully implemented; retry semantics, shape invariants, and test coverage are correct.