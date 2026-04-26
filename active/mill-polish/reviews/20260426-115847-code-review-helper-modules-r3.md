# Review: mill v2 housekeeping: fix, cleanup, and convenience — helper-modules

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: helper-modules
date: 2026-04-26
```

## Findings

No findings. All three cards implemented correctly against their requirements.

**Card 6 (`_review_common`):**
- `find_active_slug` delegates to `_active.read_slug`, re-raises `ActiveError` as `ReviewError` ✓
- `load_task_title` uses `read_all` with `or slug` fallback (handles both absent key and empty string) ✓
- Docstring lines 14-15 updated as specified ✓
- `_RE_REFS_HEADER` uses `.*` (allows empty inline), `_RE_REFS_SUB` halts on blank/non-indented lines ✓
- Multi-line sub-bullet walker doesn't re-register tokens: outer `while i += 1` re-scans sub-bullets but `_RE_REFS_HEADER` is strict enough they are silently skipped — correct, just mildly inefficient ✓
- `none` filtered in both single-line and multi-line paths ✓
- All four required test cases present; error-translation and title-fallback tests correct ✓

**Card 7 (`_tasks_md`):**
- `append_entry`: slug validated, has_proposal toggles link form, empty body emits no trailing blank line, normalises text to single `\n` before prepending separator ✓
- `remove_entry`: `_HEADING_RE` match boundaries correct — `delete_start..delete_end` spans exactly the target heading through the character before the next heading (blank separators follow the previous entry, not the removed one); `rstrip() + "\n"` normalises trailing whitespace in all edge cases ✓
- All eleven required tests present; byte-perfect middle-removal assertion is tight ✓

**Card 8 (`_vscode`):**
- `_derive_window_title` helper cleanly separates the three-way precedence logic ✓
- `render_settings` / `write_settings` signatures match spec; `window_title` wins when both provided; `ValueError` when neither given ✓
- `mill-spawn.py` call site updated to keyword form (`window_title=window_title`) ✓
- All six required test cases present ✓

## Verdict

APPROVE — zero blocking findings; implementation matches plan across all three cards.