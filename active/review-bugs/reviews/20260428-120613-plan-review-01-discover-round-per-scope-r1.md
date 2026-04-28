# Review: 7 — par-B — Bug-rydding i review-subsystem — 01-discover-round-per-scope

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 01-discover-round-per-scope
date: 2026-04-28
```

## Findings

### [NIT] `"round"` key missing from error-path return dict
**Step:** Card 2 — `_review_plan._review_one_batch`
**Issue:** Requirements say "add `"round"` to the dict returned by `_review_one_batch`" but do not call out the `LLMError` return path explicitly. If `"round"` is only added to the success path, `max(r["round"] for r in reviews)` in `run()` will `KeyError` whenever LLMError fires. The error path is not exercised by batch 01's verify, so it would slip through.
**Fix:** Explicitly state that `"round": round_n` must appear in the ERROR return dict too; or mandate the defensive `r.get("round", 0)` form for the aggregate expression (the plan already offers this alternative — pin one choice).

### [NIT] `ex.submit()` call-site update is implied, not stated
**Step:** Card 2 — `_review_plan.run()` parallel section
**Issue:** The card says remove the global `round_n` param and add `max_rounds` to `_review_one_batch`'s signature, but does not spell out that the positional `round_n` argument must be removed from the `ex.submit(...)` call site. An implementer updating only the function definition would get a `TypeError` at runtime that batch 01's `run-all.py` verify would not catch (no `_review_plan` flow tests until batch 06).
**Fix:** Add one line to the requirements: "Update the `ex.submit(...)` call to drop `round_n` and add `max_rounds`."

## Verdict

APPROVE — logic, test matrix, and scope isolation are all correct; two call-out gaps are low-risk for a careful implementer.