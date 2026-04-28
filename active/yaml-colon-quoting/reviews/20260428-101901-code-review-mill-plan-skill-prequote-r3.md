# Review: 1 — par-A — YAML-quoting i alle writers — mill-plan-skill-prequote

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: mill-plan-skill-prequote
date: 2026-04-28
```

## Findings

### [NIT] Batch-render parenthetical omits `<TASK_TITLE>`
**Location:** `plugins/mill/skills/mill-plan/SKILL.md` — "Apply the same rule…" sentence
**Issue:** The parenthetical lists only `<BATCH_NAME>` and `<BATCH_SLUG>` for the `plan-batch.md` render, but `plan-batch.md`'s fenced-yaml block also contains `<TASK_TITLE>` (confirmed from the template). A skimming reader could build the batch tokens dict with only the two mentioned names and miss the third.
**Fix:** Extend the parenthetical: `(<TASK_TITLE>`, `<BATCH_NAME>`, `<BATCH_SLUG>` go through `quote_scalar` too)` — or replace it with "all three YAML-bound tokens in `plan-batch.md`". The general rule already covers it, so this is a clarity concern only.

## Verdict

APPROVE
Single NIT; all required prose, token enumeration, code example, and step references are correct.