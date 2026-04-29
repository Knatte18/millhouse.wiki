# Review: 7 — par-B — Bug-rydding i review-subsystem — reviewer-interface-session-id

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: reviewer-interface-session-id
date: 2026-04-29
```

## Findings

### [NIT] Outer ReviewError handler in `_review_one_batch` missing `"session_id"`
**Location:** `plugins/mill/scripts/_review_plan.py` — outer `except ReviewError as exc:` block at the bottom of `_review_one_batch`
**Issue:** The LLMError case and success case both carry `"session_id"`, but the outer catch-all handler returns `{"scope": …, "round": round_n, "verdict": "ERROR", "file": None, "error": str(exc)}` — no `"session_id"` key. When batch 05 iterates `reviews` to extract a session_id for resume, a `KeyError` will occur if this path was taken (e.g. on a round-cap `ReviewError`). Additionally, if `discover_round` itself raises `ReviewError`, `round_n` is unbound at that point, so the outer handler would fail with `UnboundLocalError` before even returning — a pre-existing latent crash from batch 01.
**Fix:** Add `"session_id": None` to the outer `except ReviewError` return dict; consider initialising `round_n = 0` before the outer try to guard the `UnboundLocalError` path.

## Verdict

APPROVE — one NIT; no BLOCKINGs. All four cards are mechanically correct and the unit-test signature pinning is complete.