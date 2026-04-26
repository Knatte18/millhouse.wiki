# Batch: helper-modules

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: helper-modules
cards: 3
verify: python plugins/mill/unit_tests/run-all.py
depends-on: []
```

## Batch Scope

Pure helper-module changes. No callers touched in this batch — every existing caller continues to work because the helper signatures stay backward-compatible. TDD-friendly: the cards add tests first, then the implementation.

External interface for downstream batches:

- `_review_common.find_active_slug` / `load_task_title` now read `active.slug.md` via `_active`.
- `_tasks_md.append_entry(text, slug, title, body, has_proposal=False) -> str` and `_tasks_md.remove_entry(text, slug) -> str` available for the multi-select drop+append pattern (Batch 04).
- `_vscode.write_settings` accepts an optional keyword-only `(short_name=, slug=)` pair instead of an explicit `window_title=`; backward-compatible.

Batch-local decision: the `_review_common` rewrite removes the legacy `.<slug>.slug.md` discovery branch entirely (no shim). Tests covering that branch are deleted; the temporary `.millhouse/.mill-polish.slug.md` workaround in this clone is also removed at the end of Card 5 — the implementer deletes that file as part of Card 5's commit because by then `_active.read_slug` will resolve `mill-polish` from `active.slug.md` directly.

## Cards

### Card 5: A13 — `_review_common` slug-file delegation to `_active`

- **Reads:** `plugins/mill/scripts/_review_common.py` (lines 1-200, focus on `find_active_slug` and `load_task_title`), `plugins/mill/scripts/_active.py` (full — short, `read_slug` / `read_all`), `plugins/mill/unit_tests/test-review-common.py` (the slug-file fixtures).
- **Modifies:** `plugins/mill/scripts/_review_common.py`, `plugins/mill/unit_tests/test-review-common.py`, `c:\Code\millhouse\hub\.millhouse\.mill-polish.slug.md` (DELETE this temporary file at the end of this card's work — workaround introduced during mill-start; obsolete once this card lands).
- **Creates:** none.
- **Requirements:**
  1. Rewrite `find_active_slug(mill_dir: Path) -> str` to delegate to `_active.read_slug(mill_dir)`. Catch `_active.ActiveError` and re-raise as `ReviewError(<original message>)` so callers using `except ReviewError:` keep working unchanged.
  2. Rewrite `load_task_title(mill_dir: Path, slug: str) -> str` to call `_active.read_all(mill_dir)` and return `data["task_title"]` if present, else fall back to `slug`. The slug arg is kept for signature compatibility but not used as a filename anymore. Catch `_active.ActiveError` and return `slug` (current behaviour for missing/malformed marker is to fall back to slug).
  3. Update the module-level docstring (lines 14-15): replace "locate the single .<slug>.slug.md in .millhouse/" with "delegate to _active.read_slug for the canonical active.slug.md".
  4. In tests, replace any fixture writing `.<slug>.slug.md` with calls to `_active.write(mill_dir, slug=..., task_title=..., branch=..., spawned_at=...)` so the new lookup path is exercised. Add a test for the `ActiveError -> ReviewError` translation. Add a test for the title fallback path (marker missing → returns slug).
  5. Delete `c:\Code\millhouse\hub\.millhouse\.mill-polish.slug.md`. The canonical `active.slug.md` already exists in the same directory and resolves correctly with the new delegation.
- **Commit:** `feat(review-common): delegate slug lookup to _active.read_slug (A13)`

### Card 6: `_tasks_md.append_entry` + `remove_entry` helpers

- **Reads:** `plugins/mill/scripts/_tasks_md.py` (full — module is short), `plugins/mill/unit_tests/test-tasks-md.py` (existing tests for `parse` / `set_phase` / `claim`).
- **Modifies:** `plugins/mill/scripts/_tasks_md.py`, `plugins/mill/unit_tests/test-tasks-md.py`.
- **Creates:** none.
- **Requirements:**
  1. Add `append_entry(text: str, slug: str, title: str, body: str, has_proposal: bool = False) -> str`. Validate slug against `[a-z][a-z0-9-]*` (raise `ValueError` on miss). Append the new entry at end-of-file in the canonical mill-add format:

     ```
     ## <title>
     [<slug>]            # or [[<slug>]](proposal-<slug>) if has_proposal=True

     <body>
     ```

     Ensure exactly one blank line between the previous entry's body and the new heading; ensure trailing newline. If `text` does not end with `\n`, add one before appending. Body may be empty (just the heading + slug line).
  2. Add `remove_entry(text: str, slug: str) -> str`. Locate the heading whose slug line matches `slug` via the existing `_HEADING_RE`; then delete from the heading line through the line BEFORE the next `##` heading (or EOF). Raise `ValueError` on unknown slug. Always end the result with exactly one trailing newline. Handle the edge case where the removed entry is the last entry in the file (no following heading) — drop trailing whitespace cleanly so `# Tasks\n` remains as the final state if all entries are removed.
  3. Tests:
     - `append_entry` round-trip: append → `parse` returns the new entry; positions, slug, title, has_proposal correct.
     - `append_entry` with `has_proposal=True`: link form `[[slug]](proposal-slug)` correctly emitted.
     - `append_entry` slug validation: invalid slug → `ValueError`.
     - `append_entry` into empty Home.md (just `# Tasks\n`): result has one entry at correct offset.
     - `remove_entry` round-trip: remove → `parse` no longer returns that slug.
     - `remove_entry` middle entry: surrounding entries preserved byte-perfect.
     - `remove_entry` last entry: trailing newline stable.
     - `remove_entry` only entry: file becomes `# Tasks\n` again (or whatever preamble was present).
     - `remove_entry` unknown slug: `ValueError`.
     - `remove_entry` then `append_entry` with same slug at end: net result equals `parse` reporting one entry, original-position-independent.
- **Commit:** `feat(tasks-md): add append_entry and remove_entry helpers`

### Card 7: `_vscode.write_settings` signature generalisation

- **Reads:** `plugins/mill/scripts/_vscode.py`, `plugins/mill/templates/vscode-settings.json`, `plugins/mill/scripts/mill-spawn.py` (call site at lines 380-386), `plugins/mill/skills/mill-setup/SKILL.md` (line 271, illustrative call only — not a runtime caller). Note: `plugins/mill/unit_tests/test-vscode.py` does not yet exist; create as part of this card.
- **Modifies:** `plugins/mill/scripts/_vscode.py`.
- **Creates:** `plugins/mill/unit_tests/test-vscode.py` (new test file).
- **Requirements:**
  1. Change `write_settings` signature to:

     ```python
     def write_settings(
         color_hex: str,
         target: Path,
         *,
         window_title: str | None = None,
         short_name: str | None = None,
         slug: str | None = None,
     ) -> None:
     ```

     Backward compatibility: any of `(window_title)` OR `(short_name, slug=None)` must be accepted; `(short_name=None, window_title=None)` raises `ValueError`. When `window_title` is provided it wins. When `short_name` is provided and `slug is None`, the title is `short_name` (hub form). When both `short_name` and `slug` are provided, the title is `f"{short_name}: {slug}"` (worktree form).
  2. Apply the same generalisation to `render_settings`. The new keyword-only signature mirrors `write_settings`.
  3. Tests:
     - `render_settings(color_hex='#000', short_name='MH')` → contains `"window.title": "MH"`.
     - `render_settings(color_hex='#000', short_name='MH', slug='foo')` → contains `"window.title": "MH: foo"`.
     - `render_settings(color_hex='#000', window_title='custom')` → contains `"window.title": "custom"`.
     - Both `window_title` and `short_name` provided → `window_title` wins (or raises — pick one and document; recommend `window_title` wins for explicit caller intent).
     - Neither provided → `ValueError`.
     - `write_settings` writes to `target`, creates parent dirs.
  4. Update CALLER `plugins/mill/scripts/mill-spawn.py:382-386` (the only existing call site) to use the new keyword-only form: `_vscode.write_settings(color_hex=color, target=worktree_path / ".vscode" / "settings.json", window_title=window_title)`. Functionally equivalent to today (window_title is computed by mill-spawn already). The `short_name` / `slug` keyword path will be exercised by Batch 06.
- **Commit:** `feat(vscode): generalise write_settings to accept short_name+slug`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-review-common.py`, `test-tasks-md.py`, `test-vscode.py`. Existing `test-active.py` continues to pass (helper unchanged). The full suite must be green before this batch is considered done.
