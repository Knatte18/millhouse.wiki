# Review: mill v2 housekeeping: fix, cleanup, and convenience — 01-doc-polish

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 01-doc-polish
date: 2026-04-26
```

## Findings

### [NIT] Card 1 — live wiki snippet shows only the commit step, not the content edit
**Step:** Card 1, Requirements
**Issue:** The snippet `_wiki.write_commit_push(wiki, ['Home.md'], '...')` only stages/commits/pushes; it does not modify file content. The card omits the read → strip-comment-block → write-back step that must precede the commit call, leaving the implementer to infer it.
**Fix:** Show a complete Python one-liner that reads `Home.md`, removes the `<!-- … -->` block via string operations, writes the result back to disk, then calls `write_commit_push`.

### [NIT] Card 3 — new table row puts a prose API directive in the "Skill" column
**Step:** Card 3, Requirements (new row text)
**Issue:** The "Skill Invocation Table" is structured as `Situation → @skill:name`; the new row inserts a multi-sentence API directive ("Use `_wiki.write_commit_push`. Hold `_wiki.acquire_lock` only for…") in the "Skill" column, breaking the column's semantics.
**Fix:** Either rename the column header to "Action / Skill" to cover both reference forms, or move the wiki-mutation rule entirely to the explanatory paragraph below the table (which the card already mandates) and drop it from the table row.

## Verdict

APPROVE
Two NITs, no blockers; batch is correct and safe to implement.