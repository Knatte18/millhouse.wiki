# Review: mill v2 housekeeping: fix, cleanup, and convenience — 07-mill-setup-phases

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 07-mill-setup-phases
date: 2026-04-26
```

## Findings

### [BLOCKING] `_shortcuts.py` passes string to `_render.render`, which expects a Path

**Step:** Card 20 — `_shortcuts.py` `write_all`
**Issue:** The plan pre-reads the template (`template = template_path.read_text(...)`) then calls `_render.render(template, {"SCRIPT": script})`. But `_render.render(template_path: Path, values)` takes a `Path` and reads the file itself — passing a `str` causes `AttributeError: 'str' object has no attribute 'read_text'` at runtime.
**Fix:** Remove the `template = template_path.read_text(...)` pre-read and call `_render.render(template_path, {"SCRIPT": script})` directly inside the loop, or inline the substitution without using `_render`.

### [BLOCKING] First `test-shortcut-wrapper.py` test hits the same API mismatch

**Step:** Card 20 — `test-shortcut-wrapper.py`, test case 1
**Issue:** The test as described calls `_render.render(template, {"SCRIPT": "mill-list"})` where `template` is the already-read string content, not a `Path`. The test will fail with the same `AttributeError` as the production code.
**Fix:** Align with whichever fix is chosen above — either pass `template_path` to `_render.render`, or test the substitution directly (e.g. via `str.replace` or the regex) if `_render` is bypassed.

## Verdict

REQUEST_CHANGES
Fix the `_render.render` API mismatch in Card 20 before batch is approved.