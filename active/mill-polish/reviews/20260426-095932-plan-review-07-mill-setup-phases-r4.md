# Review: mill v2 housekeeping: fix, cleanup, and convenience — 07-mill-setup-phases

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 07-mill-setup-phases
date: 2026-04-26
```

## Findings

### [NIT] `upsert` blank-line separator underdocumented
**Step:** Card 19, Requirement 1 (`upsert` description)
**Issue:** The function description says "write or rewrite the marker block at end of file" — the blank-line separator between existing user content and the block is only implied by the test ("with one blank-line separator"), not the function spec.
**Fix:** Add one sentence to the `upsert` description: "If existing user content precedes the block, one blank line is inserted before START."

### [NIT] `write_all` template source not stated
**Step:** Card 20, Requirement 2 (`write_all` signature)
**Issue:** `write_all(mill_dir: Path) -> list[Path]` receives no template argument, yet calls `_render.render(template, ...)`. Where the template is loaded from is left to inference (`Path(__file__).parent.parent / "templates" / "shortcut-wrapper.py"` works in both source and installed contexts, but isn't said).
**Fix:** Add one sentence: "Template is read from `Path(__file__).parent.parent / 'templates' / 'shortcut-wrapper.py'`."

## Verdict

APPROVE — two NITs, no blockers; both cards are well-scoped, test coverage is complete, and Shared Decisions are honoured.