# Review: mill v2 housekeeping: fix, cleanup, and convenience — 07-mill-setup-phases

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 07-mill-setup-phases
date: 2026-04-26
```

## Findings

### [BLOCKING] `_render.render` receives string, expects Path

**Step:** Card 20, `_shortcuts.py` `write_all` body; also the first test assertion in `test-shortcut-wrapper.py`

**Issue:** `_shortcuts.py` pre-reads the template (`template = template_path.read_text(encoding="utf-8")`), then passes the resulting string to `_render.render(template, {"SCRIPT": script})`. The actual `_render.render` signature is `render(template_path: Path, values: dict) -> str` and immediately calls `template_path.read_text(...)` — a string has no such method; every call raises `AttributeError`. The test case `_render.render(template, {"SCRIPT": "mill-list"})` has the identical bug.

**Fix:** Remove the pre-read; pass `template_path` (the `Path` object) to `_render.render` directly inside the loop. Thirteen extra file reads is negligible. Alternatively, expose `_render.render_str(text: str, values: dict) -> str` for callers that hold an in-memory string.

---

### [NIT] CRLF silent round-trip in `_gitignore.upsert`

**Step:** Card 19, `_gitignore.py` `upsert`

**Issue:** On Windows, an existing `.gitignore` with CRLF endings is read as LF by `Path.read_text()` (universal newlines), then written back as LF by `write_text()`. A previously all-CRLF file becomes LF-only after the first `upsert`, causing a spurious `git diff` that has nothing to do with the marker content.

**Fix:** Open with `newline=""` for the read side (to detect the file's native line ending), then reproduce it when writing; or simply note in the docstring that the function normalises to LF and is intentional.

---

### [NIT] Multiple trailing newlines after END marker not consumed

**Step:** Card 19, `_gitignore.py` `upsert`, replace-path

**Issue:** `after_end` advances past exactly one `\n` after the END marker. A file with `END\n\n<user-content>` would produce `new_block\n<user-content>` (extra blank line after the block), diverging from idempotent round-trips where the block itself supplies a trailing `\n`.

**Fix:** Advance past all consecutive `\n` characters after END (e.g., `while after_end < len(existing) and existing[after_end] == "\n": after_end += 1`) and let `render_block`'s own trailing `\n` provide the separator.

## Verdict

REQUEST_CHANGES — one blocking `_render.render` API mismatch will crash `write_all` at runtime.