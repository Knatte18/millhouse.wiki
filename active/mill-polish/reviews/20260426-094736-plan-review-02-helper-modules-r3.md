# Review: mill v2 housekeeping: fix, cleanup, and convenience — 02-helper-modules

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 02-helper-modules
date: 2026-04-26
```

## Findings

### [BLOCKING] Card 7 missing call-site audit for `write_settings`/`render_settings`

**Step:** Card 7, Req 1–2 + Batch Scope claim
**Issue:** The new `write_settings(color_hex, target, *, window_title=None, ...)` moves `target` from position 3 to position 2, silently breaking any caller using positional form `write_settings(color, title, path)`. Card 7 Reads/Modifies lists only `mill-spawn.py`. `mill-vscode.py`, `mill-color.py`, and any setup-skill backing script that imports `_vscode` are absent — no audit is required of them. The Batch Scope opening line ("No callers touched in this batch") directly contradicts Card 7 modifying `mill-spawn.py`.
**Fix:** Add `mill-vscode.py`, `mill-color.py`, and every other script that imports `_vscode` to Card 7's Reads (and Modifies where needed) with an explicit requirement to convert all call sites to keyword form before committing.

### [NIT] Card 5 Req 3 leaves `load_task_title` docstring entry stale

**Step:** Card 5, Req 3
**Issue:** Req 3 updates only the `find_active_slug` public-API line in the module docstring; `load_task_title — read task_title from slug-file frontmatter` remains and is wrong after the delegation rewrite.
**Fix:** Extend Req 3 to also update `load_task_title`'s docstring entry (e.g. "delegate to `_active.read_all` for task_title; fall back to slug").

### [NIT] Card 6 `append_entry` empty-body trailing whitespace underspecified

**Step:** Card 6, Req 1
**Issue:** "Body may be empty (just the heading + slug line)" is ambiguous about whether a blank line follows the slug line when body is `""` — the earlier phrasing "blank line + body" implies one does.
**Fix:** Clarify: when body is empty, emit heading + slug line + one trailing newline only (no extra blank line). Add an "append with empty body" test case to Req 3's test list.

## Verdict

REQUEST_CHANGES
Card 7's positional-signature break requires an explicit call-site audit before the card can be safely approved.