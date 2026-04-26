# Batch: helper-modules

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: helper-modules
cards: 3
verify: python plugins/mill/unit_tests/run-all.py
depends-on: []
```

## Batch Scope

Pure helper-module changes. Existing call sites (`mill-spawn.py` and any other `_vscode` consumer) get migrated to the new keyword-only form in Card 7 — backward-compat is via the keyword path, not positional. TDD-friendly: the cards add tests first, then the implementation.

External interface for downstream batches:

- `_review_common.find_active_slug` / `load_task_title` now read `active.slug.md` via `_active`.
- `_tasks_md.append_entry(text, slug, title, body, has_proposal=False) -> str` and `_tasks_md.remove_entry(text, slug) -> str` available for the multi-select drop+append pattern (Batch 04).
- `_vscode.write_settings` accepts an optional keyword-only `(short_name=, slug=)` pair instead of an explicit `window_title=`; backward-compatible.

Batch-local decision: the `_review_common` rewrite removes the legacy `.<slug>.slug.md` discovery branch entirely (no shim). Tests covering that branch are deleted. The temporary `.millhouse/.mill-polish.slug.md` workaround in this clone is removed at the end of Card 5 — by then `_active.read_slug` resolves `mill-polish` from `active.slug.md` directly.

## Cards

### Card 5: A13 — `_review_common` slug-file delegation to `_active`

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/unit_tests/test-review-common.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/unit_tests/test-review-common.py`
- **Creates:** none
- **Requirements:**
  1. Rewrite `find_active_slug(mill_dir: Path) -> str` to delegate to `_active.read_slug(mill_dir)`. Catch `_active.ActiveError` and re-raise as `ReviewError(<original message>)` so callers using `except ReviewError:` keep working unchanged.
  2. Rewrite `load_task_title(mill_dir: Path, slug: str) -> str` to call `_active.read_all(mill_dir)` and return `data["task_title"]` if present, else fall back to `slug`. The `slug` arg is kept for signature compatibility but not used as a filename anymore. Catch `_active.ActiveError` and return `slug`.
  3. Update the module-level docstring: replace "locate the single .<slug>.slug.md in .millhouse/" (line 14) with "delegate to _active.read_slug for the canonical active.slug.md", AND replace "read task_title from slug-file frontmatter" (line 15) with "delegate to _active.read_all for task_title; fall back to slug on missing/malformed marker".
  4. In tests, replace any fixture writing `.<slug>.slug.md` with calls to `_active.write(mill_dir, slug=..., task_title=..., branch=..., spawned_at=...)` so the new lookup path is exercised. Add a test for the `ActiveError -> ReviewError` translation. Add a test for the title fallback path (marker missing → returns slug).
  5. Delete `<HUB>/.millhouse/.mill-polish.slug.md` (the temporary legacy workaround in this clone) ONLY AFTER confirming the canonical marker is in place: `assert (mill_dir / "active.slug.md").exists()` and `assert _active.read_slug(mill_dir) == "mill-polish"`. If either check fails, halt with `RuntimeError("legacy slug-file deletion aborted: canonical active.slug.md missing or corrupt")` and leave both files alone. Path resolution: `_paths.resolve_git_root() / ".millhouse" / ".mill-polish.slug.md"`.
  6. While in `_review_common.py`, fix `parse_batch_refs` to:
     a. Filter out the literal token `none` (the convention plan cards use for empty `Modifies:`/`Creates:` fields). Today the token gets passed to `resolve_ref_paths` which joins it with `project_root` and emits a `referenced path not found` stderr warning per occurrence. After the comma-split fallback, drop tokens equal to `"none"` (exact, case-sensitive).
     b. Handle the multi-line bullet form mandated by A14 / Card 28. Today's `_RE_BATCH_REFS` matches only the single-line form `^-\s*\*\*(Reads|Modifies|Creates):\*\*\s+(?P<rest>.+)$`. With the new form `- **Reads:**\n  - \`path\`\n  - \`path\`\n`, the existing regex captures only the FIRST sub-bullet via greedy `\s+` consuming the newline plus indent (the second and later sub-bullets are silently dropped). Rewrite `parse_batch_refs` to:
        1. Find header lines matching `^-\s*\*\*(Reads|Modifies|Creates):\*\*(?P<inline>.*)$` (note: `*` instead of `+`, so empty `inline` is allowed for the multi-line form; also match cases like `- **Modifies:** none` where everything is on one line).
        2. For each header line with non-empty `inline`: parse the inline content as before (backtick tokens or comma-split).
        3. For each header line with empty `inline`: walk forward line-by-line, collecting tokens from any line matching `^\s+-\s*` `(rest)` where `rest` starts with a backtick or is `none`. Stop at the first non-bullet line (different indent, blank line, end-of-file, or new field/section heading).
        4. Filter `"none"` tokens from the final list (rule 6a).
     c. Tests in `test-review-common.py`: card with bullet form `- **Reads:**\n  - \`path/a\`\n  - \`path/b\`\n` returns BOTH `path/a` and `path/b`; card with `- **Creates:** none` returns no token; card with single-line legacy form `- **Reads:** \`x\`, \`y\`` still returns both `x` and `y`; card with mixed forms in different fields parses each correctly.
- **Commit:** `feat(review-common): delegate slug lookup to _active.read_slug (A13)`

### Card 6: `_tasks_md.append_entry` + `remove_entry` helpers

- **Reads:**
  - `plugins/mill/scripts/_tasks_md.py`
  - `plugins/mill/unit_tests/test-tasks-md.py`
- **Modifies:**
  - `plugins/mill/scripts/_tasks_md.py`
  - `plugins/mill/unit_tests/test-tasks-md.py`
- **Creates:** none
- **Requirements:**
  1. Add `append_entry(text: str, slug: str, title: str, body: str, has_proposal: bool = False) -> str`. Validate slug against `[a-z][a-z0-9-]*` (raise `ValueError` on miss). Slug-line format: `[<slug>]` when `has_proposal=False`; `[[<slug>]](proposal-<slug>)` when `has_proposal=True`. Append the new entry at end-of-file in the canonical mill-add format. With non-empty body: emit `## <title>\n<slug-line>\n\n<body>\n` (heading + slug line + blank line + body + trailing newline). With empty body: emit `## <title>\n<slug-line>\n` (heading + slug line + ONE trailing newline only — no extra blank line, no body line). Trailing-blank-line normalisation: BEFORE appending, strip trailing whitespace from `text` so it ends with exactly one `\n`. Then prepend `\n` to the new entry (yielding exactly one blank line between the previous entry's body and the new heading). If `text` is empty (no preamble) or ends with the `# Tasks` heading + one newline, prepend `\n` anyway (the result `# Tasks\n\n## <title>...` matches the existing convention).
  2. Add `remove_entry(text: str, slug: str) -> str`. Locate the heading whose slug line matches `slug` via the existing `_HEADING_RE`; delete from the heading line through the line BEFORE the next `##` heading (or EOF). Raise `ValueError` on unknown slug. Always end the result with exactly one trailing newline. Handle the edge case where the removed entry is the last entry in the file (no following heading): drop trailing whitespace cleanly so the file remains terminated with one newline.
  3. Tests: `append_entry` round-trip with non-empty body; `append_entry` with empty body (heading + slug line + single newline, no extra blank line); `append_entry` with `has_proposal=True` (link form `[[slug]](proposal-slug)` emitted); slug validation; append into empty Home.md; `remove_entry` round-trip; remove middle entry preserves surrounding entries byte-perfect; remove last entry; remove only entry; unknown slug raises; remove-then-append round-trip.
- **Commit:** `feat(tasks-md): add append_entry and remove_entry helpers`

### Card 7: `_vscode.write_settings` signature generalisation

- **Reads:**
  - `plugins/mill/scripts/_vscode.py`
  - `plugins/mill/templates/vscode-settings.json`
  - `plugins/mill/scripts/mill-spawn.py`
- **Modifies:**
  - `plugins/mill/scripts/_vscode.py`
  - `plugins/mill/scripts/mill-spawn.py`
- **Creates:**
  - `plugins/mill/unit_tests/test-vscode.py`
- **Requirements:**
  1. Change `write_settings` signature to `write_settings(color_hex: str, target: Path, *, window_title: str | None = None, short_name: str | None = None, slug: str | None = None) -> None`. Backward compatibility: `(window_title)` OR `(short_name, slug=None)` must be accepted; `(short_name=None, window_title=None)` raises `ValueError`. When `window_title` is provided it wins. When `short_name` is provided and `slug is None`, the title is `short_name` (hub form). When both `short_name` and `slug` are provided, the title is `f"{short_name}: {slug}"` (worktree form).
  2. Apply the same generalisation to `render_settings`.
  3. Tests: `render_settings(color_hex='#000', short_name='MH')` → contains `"window.title": "MH"`. `render_settings(color_hex='#000', short_name='MH', slug='foo')` → contains `"window.title": "MH: foo"`. `render_settings(color_hex='#000', window_title='custom')` → contains `"window.title": "custom"`. Both `window_title` and `short_name` provided → `window_title` wins. Neither provided → `ValueError`. `write_settings` writes to `target`, creates parent dirs.
  4. Update the existing call site in `mill-spawn.py` (lines 380-386) to use the new keyword-only form: `_vscode.write_settings(color_hex=color, target=worktree_path / ".vscode" / "settings.json", window_title=window_title)`. Functionally equivalent to today.
  5. Call-site audit: confirm `mill-spawn.py` is the ONLY current `_vscode` consumer in `plugins/mill/scripts/`. New consumers added by later batches (`mill-color.py` in Batch 08, `mill-claim.py` indirectly via shared helpers in Batch 04, the SKILL.md illustrative call in `mill-setup` updated by Batch 06's Card 17) all use the new keyword form by design — they are written from scratch against the new signature. The signature change is therefore safe because every existing positional caller is migrated in this card, and no external repos depend on `_vscode` (it is plugin-internal).
- **Commit:** `feat(vscode): generalise write_settings to accept short_name+slug`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-review-common.py`, `test-tasks-md.py`, `test-vscode.py`. Existing `test-active.py` continues to pass (helper unchanged). The full suite must be green before this batch is considered done.
