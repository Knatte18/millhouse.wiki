# Review: 17 — par-E — Per-script skill wrappers (and/or rename to millpy-*) — 01-foundation-rename

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 01-foundation-rename
date: 2026-04-28
```

## Findings

### [NIT] Card 5 occurrence count for mill-add is wrong
**Step:** Card 5
**Issue:** Plan states "3 occurrences of `mill-add.py`" but the provided file shows at least 5–6: frontmatter description, line 6 prose, and 4 code blocks (lines ~90, 105, 122, 131 are all enumerated in parentheses in the same sentence). The "Treat ALL" override instruction is correct and mitigates risk, but the contradictory count will confuse the implementer.
**Fix:** Remove the "3 occurrences" claim; keep only "Treat ALL `mill-add.py` strings the same way."

### [NIT] Integration test changes not covered by verify
**Step:** Cards 8, 9
**Issue:** Cards 8 and 9 update integration test content (script path references), but `verify: run-all.py` runs only `unit_tests/`. Missed replacements in `test-spawn.py`, `test-abandon.py`, etc. won't be caught until manual integration runs.
**Fix:** Acceptable given the real-git/real-LLM requirement; plan's `## Batch Tests` already documents this. No change needed, just confirming it is flagged.

## Verdict

APPROVE  
Plan is correctly sequenced, decisions are faithfully implemented, and the "Treat ALL" safety net in Card 5 compensates for the count discrepancy.