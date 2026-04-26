I have enough to write the review. All claims verified.

---

# Review: mill v2 housekeeping: fix, cleanup, and convenience

```yaml
verdict: GAPS_FOUND
reviewer_model: sonnetmax_tool
reviewed_file: wiki/active/mill-polish/discussion.md
date: 2026-04-26
```

## Findings

### [GAP] `set_phase(None)` unmarks entries, does not remove them
**Section:** A7 and Technical Context (`_tasks_md.py` row)
**Issue:** A7 says "drop the N source entries via `_tasks_md.set_phase(text, slug, None)` per slug." Confirmed in source (`_tasks_md.py:89-136` and the module docstring line 32: "phase=None unmarks"): `set_phase(text, slug, None)` strips the phase marker and returns the entry to unmarked backlog — it does not remove the `## heading + [slug] line` block. Following this instruction literally leaves N source entries in Home.md alongside the new merged entry.
**Fix:** Add `remove_entry(text, slug) -> str` to the `_tasks_md.py` new-helpers list in Scope/Technical Context, or explicitly specify that `set_phase` should be extended to treat `phase=None` as "remove." Note also: `_HEADING_RE` captures only heading+slug lines, not body content, so `remove_entry` needs a separate regex that spans to the next `##` or EOF.

### [NOTE] A13: exception translation from `ActiveError` to `ReviewError` unmentioned
**Section:** A13
**Issue:** `_active.read_slug` raises `ActiveError`; `find_active_slug` currently raises `ReviewError`. A13 states "signatures stay the same" but the delegation to `_active` silently changes the raised type unless explicitly caught and re-raised.
**Fix:** Note that the rewrite should catch `ActiveError` and re-raise as `ReviewError` to keep existing callers unaffected.

## Verdict

GAPS_FOUND
One blocking inconsistency: `set_phase(slug, None)` unmarks entries — the multi-select drop step needs a `remove_entry` helper that the discussion does not specify.