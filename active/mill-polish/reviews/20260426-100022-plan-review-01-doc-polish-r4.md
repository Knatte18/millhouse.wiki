# Review: mill v2 housekeeping: fix, cleanup, and convenience — 01-doc-polish

```yaml
verdict: NEED_CONTEXT
reviewer_model: sonnetmax
reviewed_file: 01-doc-polish
date: 2026-04-26
```

## Findings

### [NIT] Batch Tests edit count is wrong
**Step:** Batch Tests
**Issue:** "five edits" expected, but 6 hub-repo files are modified: `Home.md` template, `plan-batch.md`, `mill-setup` SKILL.md, `workflow` SKILL.md, `conversation` SKILL.md, and `mill-plan` SKILL.md. Card 28 touches two files.
**Fix:** Change "five edits" to "six edits."

### [NIT] New workflow table row content doesn't match column label
**Step:** Card 3
**Issue:** Every existing row in the Skill Invocation Table maps a situation to a `@skill-name`. The new row puts behavioral prose ("Use _wiki.write_commit_push…") in the "Skill" column, which looks out of place in the rendered table.
**Fix:** Consider placing the wiki-mutation guidance in a separate paragraph below the table rather than as a table row, or relabel the column header to "Action / Skill."

## Missing context

- `plugins/mill/skills/mill-plan/SKILL.md` — Card 28 instructs appending to the bullet "Cards `Reads:` must be comprehensive" under Principles; cannot verify this bullet exists or that "Append" is the correct operation without reading the current file.

## Verdict

NEED_CONTEXT
Cannot verify Card 28's mill-plan SKILL.md edit target without the source file.