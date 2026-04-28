# Review: 7 — par-B — Bug-rydding i review-subsystem

```yaml
verdict: GAPS_FOUND
reviewer_model: sonnetmax_tool
reviewed_file: wiki/active/review-bugs/discussion.md
date: 2026-04-28
```

## Findings

### [GAP] Plan-holistic NEED_CONTEXT retry fallback unspecified
**Section:** Scope → In (line 29) / Decisions: NEED_CONTEXT prevention
**Issue:** Scope says the retry fallback lives in `_review_code.run` and `_review_plan._review_one_batch`; the reviewer-interface decision says "every call site" including `_review_plan.run` holistic "captures the session_id". Whether plan-holistic also gets the retry loop or only captures session_id and forwards NEED_CONTEXT to the caller is never stated. Two equally plausible implementations exist.
**Fix:** Add one explicit sentence: either "plan-holistic also retries once via `resume=True`" or "plan-holistic captures session_id but does not retry — it forwards NEED_CONTEXT to the orchestrator's existing skill-side branch."

### [GAP] CLAUDE.md update missing from write-surface list
**Section:** Technical Context → Affected files / Gotchas (line 162)
**Issue:** Gotchas says "Update CLAUDE.md's review-terminology table to document the new interface" (the reviewer-module interface change is a breaking contract change). CLAUDE.md is absent from the Affected files list. A plan writer who derives the write surface from that list will omit the doc update.
**Fix:** Add `CLAUDE.md` to the Affected files list with a one-line description: update the reviewer interface row from `run(prompt_text) -> str` to the new signature.

### [NOTE] Per-batch `discover_round` call-site placement in `_review_plan` implicit
**Section:** Decisions: discover_round signature change / Affected files (`_review_plan.py`)
**Issue:** The current `_review_plan.run` computes one global `round_n` and passes it to every `_review_one_batch` call. Under the new per-scope design, each batch needs its own `round_n`. Whether the N calls to `discover_round` are made in `run()` before spawning threads (then passed in) or inside `_review_one_batch` (each thread calls it) is not stated.
**Fix:** Add one sentence naming where `discover_round` is called for per-batch plan reviews (either approach is fine — pick one).

## Verdict

GAPS_FOUND  
Two unresolved ambiguities in the NEED_CONTEXT and write-surface scope that would produce divergent implementations.