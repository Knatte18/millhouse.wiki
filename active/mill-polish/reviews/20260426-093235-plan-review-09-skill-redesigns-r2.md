# Review: mill v2 housekeeping: fix, cleanup, and convenience — 09-skill-redesigns

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 09-skill-redesigns
date: 2026-04-26
```

## Findings

### [BLOCKING] Done-task action menu not restricted to Drop
**Step:** Card 26, req 3 (per-task action menu)
**Issue:** Req 3 describes a generic 5-action menu for all non-active, non-protected tasks. Batch-local decisions say `[done]` tasks accept only Drop. A future Claude running the SKILL.md will see "Otherwise show 1-5" and display all five options to a done-task, contradicting the constraint.
**Fix:** Add a done-task branch in req 3: for `[done]` tasks show only `1) Drop (Recommended)` and re-prompt if the user picks anything else.

### [NIT] Protected-task listing annotation conflicts with per-pick placement
**Step:** Card 26, req 2 vs req 6
**Issue:** Req 2 specifies the listing shows `(protected — skipped)` annotations, which requires scanning bodies during listing construction. Req 6 says skip logic lives inside the per-pick branch, implying no pre-pass. These are contradictory.
**Fix:** Clarify: body read for `<!-- protected -->` happens during listing construction (tied to Step 2); the per-pick branch is where the user-facing rejection message fires.

### [NIT] Task listing format deviates from canonical `1) Label — description`
**Step:** Card 26 req 2; Card 27 req 1
**Issue:** Shared Decision mandates `1) Label — description`. The task listing uses column-aligned `slug    title` without `—`. Card 27's action list uses parentheses (`(you draft a slug + summary)`) instead of `—` for the description.
**Fix:** Use `1) slug-a — Title A  (active — read-only)` for the task list; `1) New task — you draft a slug + summary` for the action list.

## Verdict

REQUEST_CHANGES
One BLOCKING: done-task action menu must explicitly restrict to Drop in the SKILL.md spec.