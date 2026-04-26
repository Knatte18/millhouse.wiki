# Review: mill v2 housekeeping: fix, cleanup, and convenience — 01-doc-polish

```yaml
verdict: NEED_CONTEXT
reviewer_model: sonnetmax
reviewed_file: 01-doc-polish
date: 2026-04-26
```

## Findings

### [NIT] Card 1 line range leaves blank line
**Step:** Card 1
**Issue:** "drop lines 3-10" omits line 2 (the blank between `# Tasks` and `<!--`), leaving `# Tasks\n\n` rather than the stated goal `# Tasks\n` + trailing newline.
**Fix:** Change the range to "lines 2–10" or add an explicit note that line 2 is included in the drop.

## Missing context

- `plugins/mill/skills/mill-plan/SKILL.md` — Card 28 requirement 2 targets a specific "Cards `Reads:` must be comprehensive" bullet under a "Principles" section; cannot verify the section or bullet exists, or that the appended text is consistent with the surrounding prose.

## Verdict

NEED_CONTEXT
Card 28 makes specific structural claims about `mill-plan/SKILL.md` that cannot be verified without the file.