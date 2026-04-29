# Review: 7 — par-B — Bug-rydding i review-subsystem — resolve-ref-paths-refactor

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: resolve-ref-paths-refactor
date: 2026-04-29
```

## Findings

### [BLOCKING] ERROR entry in `_review_one_batch` missing `"round"` field
**Location:** `plugins/mill/scripts/_review_plan.py` — `_review_one_batch`, outer `except ReviewError` block
**Issue:** The outer `except ReviewError as exc` returns `{"scope": ..., "verdict": "ERROR", "file": None, "error": str(exc)}` without `"round"`. In `run()`, `agg_round = max(r["round"] for r in reviews)` is called unconditionally (the total-fail guard only short-circuits when ALL entries are ERROR). A mixed partial failure — one batch raises `ReviewError` from `resolve_ref_paths`, other batches succeed — reaches `agg_round` and raises an unhandled `KeyError`, replacing the informative `ReviewError` with a confusing traceback.
**Fix:** Add `"round": round_n` to the outer `except ReviewError` return dict. `round_n` is always in scope when the outer handler fires (every `ReviewError` is raised after `round_n = discover_round(...)` completes). This mirrors the inner `except LLMError` pattern that already includes `round_n`.

## Verdict

REQUEST_CHANGES
One mixed-failure path raises `KeyError` instead of surfacing the `ReviewError` cleanly.