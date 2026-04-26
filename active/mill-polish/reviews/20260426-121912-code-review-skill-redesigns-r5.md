# Review: mill v2 housekeeping: fix, cleanup, and convenience — skill-redesigns

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: skill-redesigns
date: 2026-04-26
```

## Findings

### [NIT] `[s]` marker preservation implicit in Step 6 Shorten/Extract

**Location:** `plugins/mill/skills/mill-groom/SKILL.md` Step 6 — Apply (Shorten / Extract bullets)
**Issue:** Batch scope says "The marker stays attached unless the user explicitly removes it," but Step 6's "Shorten: replace the entry body" and "Extract: replace the entry body with a 1-line link" are silent on the heading line's phase suffix. A Claude instance executing the skill that interprets "entry body" too broadly could drop the `[s]` marker silently.
**Fix:** Append a parenthetical to both bullets: `(preserve the heading line and any phase marker unchanged)`.

## Verdict

APPROVE
Both cards satisfy all plan requirements, shared decisions, and path invariants; the one NIT is cosmetic.