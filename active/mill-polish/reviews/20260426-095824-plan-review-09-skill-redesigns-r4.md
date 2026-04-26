# Review: mill v2 housekeeping: fix, cleanup, and convenience — 09-skill-redesigns

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 09-skill-redesigns
date: 2026-04-26
```

## Findings

### [BLOCKING] Card 26 Req 3: `[done]` branch missing from action menu
**Step:** Card 26, Requirement 3 (New Step 4)
**Issue:** Requirement 3 branches on `Active / protected → re-prompt; Otherwise show options 1–5`. `[done]` tasks fall into "Otherwise" but must show only option 4 (Drop). No branch is described for them, so a literal implementer renders options 1–5 for done tasks, violating the batch-local decision and the existing Rules rule.
**Fix:** Add an explicit branch before "Otherwise": `[done] → show only option 4) Drop (with confirmation); re-prompt after.`

### [NIT] Card 27 Req 1: numbered-list format uses `()` instead of ` — `
**Step:** Card 27, Requirement 1
**Issue:** Shared Decision "Numbered text lists" mandates `1) Label — short description`; the requirement writes `1) New task (you draft a slug + summary)` using parentheses instead of ` — `.
**Fix:** Rewrite as `1) New task — you draft a slug + summary` to match the canonical format.

### [NIT] Card 26 Req 1b: audit list omits Entry checks section
**Step:** Card 26, Requirement 1b
**Issue:** Parenthetical "(Steps 1, 2, 5, 6)" is incomplete — the Entry checks section also contains `PYTHONPATH=plugins/mill/scripts` snippets that need conversion.
**Fix:** The "audit the whole file" preamble already covers it; either drop the parenthetical list or add "Entry checks" to it.

## Verdict

REQUEST_CHANGES  
One BLOCKING: `[done]` task action-menu branch is absent from Step 4 requirements.