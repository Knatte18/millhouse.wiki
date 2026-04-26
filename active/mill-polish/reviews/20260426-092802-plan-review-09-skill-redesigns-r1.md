# Review: mill v2 housekeeping: fix, cleanup, and convenience — 09-skill-redesigns

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 09-skill-redesigns
date: 2026-04-26
```

## Findings

### [BLOCKING] Step 2 scope table contradicts new Step 3 active-task behavior

**Step:** Card 26, Requirements item 1 ("Keep Steps 1, 2, 5, 6, 7 intact") vs. Requirement item 2 (new Step 3 listing)
**Issue:** Current Step 2 scope table says active tasks → "**Never** — skip entirely". New Step 3 lists them with "(active — read-only)" annotation. Plan mandates keeping Step 2 intact, so the resulting SKILL.md will have directly contradictory instructions at Step 2 and Step 3.
**Fix:** In Requirement item 1, change "Keep Steps 1 (Read config), 2 (Parse Home.md)..." to "Keep Steps 1, 5, 6, 7 intact; update Step 2's scope table so the active row reads 'listed (read-only)' instead of 'skip entirely'."

---

### [NIT] Step 2 parse command omits `has_proposal`, which Step 3 needs for "(proposal)" annotation

**Step:** Card 26, Requirements item 2 (new Step 3 listing) vs. existing Step 2 parse snippet
**Issue:** Step 2's parse command outputs `{slug, title, phase}` only. Step 3 needs `has_proposal` to append the "(proposal)" annotation; the plan says keep Step 2 intact, leaving this field unaddressed.
**Fix:** Add `'has_proposal': t.has_proposal` to the parse command's dict or explicitly authorize updating the Step 2 snippet.

---

### [NIT] "Fold into `<slug>`" action label implies a pre-selected target

**Step:** Card 26, Requirements item 3 (action menu)
**Issue:** The menu shows `3) Fold into <slug>` before any target has been chosen; the target is prompted after selection. The placeholder looks like a resolved value, not a template token.
**Fix:** Label it `3) Fold into another task` (target prompted after selection).

---

### [NIT] Card 27 option 1 uses parenthetical context instead of canonical `—` separator

**Step:** Card 27, Requirement item 1 (action menu)
**Issue:** `1) New task (you draft a slug + summary)` uses parentheses; `conversation/SKILL.md` and the Shared Decision specify `1) Label — description`.
**Fix:** Render as `1) New task — you draft a slug + summary`.

## Verdict

REQUEST_CHANGES — one blocking internal contradiction between Step 2's scope table and the new Step 3 active-task behavior.