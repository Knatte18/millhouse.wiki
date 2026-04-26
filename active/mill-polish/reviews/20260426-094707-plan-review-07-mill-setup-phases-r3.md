# Review: mill v2 housekeeping: fix, cleanup, and convenience — 07-mill-setup-phases

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 07-mill-setup-phases
date: 2026-04-26
```

## Findings

### [NIT] `re` import in shortcut-wrapper template is undocumented
**Step:** Card 20 — Requirement 1 (template body)
**Issue:** Template imports `re` but no step describes its use; likely intended for semver-subdir sorting but undocumented.
**Fix:** Add a parenthetical "(`re` is used to parse semver components for the descending sort)" next to the semver-sort description.

### [NIT] Relative paths in SKILL.md phase snippets lack `.resolve()`
**Step:** Card 19 Req 2 (`Path('.gitignore')`) and Card 20 Req 3 (`Path('.millhouse')`)
**Issue:** SKILL.md's own preconditions say "use absolute paths when calling Python helpers (resolve via `Path(...).resolve()`)"; the phase snippets use bare relative `Path` objects.
**Fix:** Change to `Path('.gitignore').resolve()` / `Path('.millhouse').resolve()` in both phase descriptions.

### [NIT] Card 20's SKILL.md update omits Shared-Decision PYTHONPATH form reminder
**Step:** Card 20 — Requirement 3
**Issue:** Card 19 Req 2 explicitly says "using the Shared-Decision PYTHONPATH form"; Card 20's SKILL.md instruction omits this reminder, even though Batch 07 is named in the Shared Decision scope list.
**Fix:** Append "Use the Shared-Decision PYTHONPATH form for the `python -c` snippet." to Card 20 Req 3.

### [NIT] `_shortcuts.py` template loading path is unspecified
**Step:** Card 20 — Requirement 2 (`write_all`)
**Issue:** `write_all(mill_dir)` must find `shortcut-wrapper.py` internally but the plan names no path strategy (env var, `__file__`-relative, etc.).
**Fix:** Add one sentence: "Load the template via `Path(__file__).parent.parent / 'templates' / 'shortcut-wrapper.py'`."

## Verdict

APPROVE — four NITs, zero BLOCKINGs; batch is ready to implement.