# Plan: 17 — par-E — Per-script skill wrappers (and/or rename to millpy-*)

```yaml
task: 17 — par-E — Per-script skill wrappers (and/or rename to millpy-*)
slug: rename-scripts-to-millpy
approved: false
started: 20260428-114554
parent: main
root: ""
verify: null
```

## Batch Index

```yaml
batches:
  - name: foundation-rename
    file: 01-foundation-rename.md
    depends-on: []
    verify: python plugins/mill/unit_tests/run-all.py
  - name: proposal-body-file
    file: 02-proposal-body-file.md
    depends-on: [foundation-rename]
    verify: python plugins/mill/unit_tests/test-millpy-add.py
  - name: skill-generator
    file: 03-skill-generator.md
    depends-on: [foundation-rename]
    verify: python plugins/mill/unit_tests/test-skill-writer.py
  - name: generate-skills
    file: 04-generate-skills.md
    depends-on: [skill-generator]
    verify: python plugins/mill/scripts/millpy-skills-index.py
```

## Shared Decisions

### Decision: rename-prefix

- **Decision:** Every entry-point script under `plugins/mill/scripts/` matching `mill-*.py` is renamed to `millpy-*.py` via `git mv`. Helpers under `_*.py` keep their underscore-prefix names.
- **Rationale:** Disambiguates scripts from skills. Skill names stay `mill-<X>` (with hyphen, no `py` infix); script files get the `py` infix.
- **Applies to:** all batches.

### Decision: skill-name-from-script-stem

- **Decision:** Skill name for a renamed script is derived by stripping the `py` from the `millpy-` prefix. `millpy-spawn.py` → skill `mill-spawn`. The plugin namespace `mill:` is added by Claude Code at invocation time, producing `mill:mill-spawn`.
- **Rationale:** Keeps the existing skill-name convention (`mill-add`, `mill-go`, …) and matches how the user types skill invocations in conversation.
- **Applies to:** all batches.

### Decision: docstring line-1 schema

- **Decision:** Line 1 of each renamed script's module docstring (the first textual line inside the triple quotes, not the line containing the opening `"""`) MUST match the canonical shape `mill-<X> — <one-liner>`. The `—` is the Unicode em-dash U+2014, NOT ASCII `--`.
- **Rationale:** Line 1 is the only field that flows from docstring → generated SKILL.md frontmatter `description:`. Generator reads it verbatim.
- **Applies to:** foundation-rename (tightening the 2 special-cased scripts), generate-skills (consuming the line as the description).

### Decision: shortcut-script source-of-truth

- **Decision:** `_shortcuts.SHORTCUT_SCRIPTS` (in `plugins/mill/scripts/_shortcuts.py`) is the single canonical list of "user-callable scripts". After this task it contains 13 entries with the `millpy-` prefix. The skill generator reads this list as input; nothing globs the filesystem for scripts.
- **Rationale:** One source of truth. Adding/removing a user-callable script is a one-line edit to `SHORTCUT_SCRIPTS`. Review scripts and `mill-skills-index` are excluded by virtue of not being in this list.
- **Applies to:** foundation-rename (updates the list contents), skill-generator (helper reads from the list), generate-skills (iterates the list).

### Decision: skip-list

- **Decision:** `SKILL_GENERATOR_SKIP = ["mill-add"]` lives in `_skill_writer.py` as a module-level constant. Entries are skill names (`mill-<X>`), not script stems (`millpy-<X>`). Today the only entry is `mill-add` because it has a hand-written rich SKILL.md that must survive regeneration.
- **Rationale:** Two-layer exclusion: (1) `SHORTCUT_SCRIPTS` excludes review scripts and `mill-skills-index`. (2) `SKILL_GENERATOR_SKIP` excludes hand-written skills within the user-callable set. Predictable, reviewable in code, one-line edit to add a future protected skill.
- **Applies to:** skill-generator (defines the constant + helper), generate-skills (consumes the list).

### Decision: no backwards-compat shims

- **Decision:** Hard rename. No symlinks, no stub `mill-X.py` files, no aliases. Stale callers get `FileNotFoundError` and update.
- **Rationale:** mill-v2 is pre-1.0 with no external consumers. Symlinks defeat disambiguation; stubs leak the old name into the file tree.
- **Applies to:** foundation-rename.

### Decision: generated-skill body shape

- **Decision:** Each generated SKILL.md is ~10–15 lines:
  ```
  ---
  name: mill-<X>
  description: <line-1-of-docstring after the em-dash>
  ---

  # mill-<X>

  <one short paragraph: what the script does and when CC reaches for it>

  ## Run it

  ```bash
  python ${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py <args>
  ```

  <2–3 lines of must-know constraints>
  ```
- **Rationale:** Frontmatter+invocation alone is too sparse; full docstring dumping bloats the index. This middle ground keeps each skill inside Claude Code's startup index without being verbose.
- **Path token:** Use `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py` per CLAUDE.md path-invariant rule.
- **Applies to:** generate-skills.

### Decision: existing-SKILL.md path form

- **Decision:** The 5 existing SKILL.md files (`mill-add`, `mill-go`, `mill-plan`, `mill-start`, `mill-skills-index`) have their script-path references substituted `mill-X.py` → `millpy-X.py` but otherwise keep their `plugins/mill/scripts/...` relative path form. Switching them to `${CLAUDE_PLUGIN_ROOT}` is out of scope for this task.
- **Rationale:** The rename is the focus; touching the path-form is a separate concern flagged as out-of-scope in the discussion.
- **Applies to:** foundation-rename.

### Decision: TDD for new tests

- **Decision:** New unit tests (`test-millpy-add.py` for the `--proposal-body-file` flag; `test-skill-writer.py` for the helper module) are written BEFORE the production code they cover. The tests fail on first run; the production code is then implemented to make them green.
- **Rationale:** Test-first catches API misalignment early (e.g. signature drift between plan and reviewer's expectation).
- **Applies to:** proposal-body-file, skill-generator.

## All Files Touched

- `CLAUDE.md`
- `SKILLS.md`
- `plugins/mill/integration_tests/test-abandon.py`
- `plugins/mill/integration_tests/test-bootstrap.ps1`
- `plugins/mill/integration_tests/test-cleanup.py`
- `plugins/mill/integration_tests/test-inspect.py`
- `plugins/mill/integration_tests/test-review-code.py`
- `plugins/mill/integration_tests/test-review-discussion.py`
- `plugins/mill/integration_tests/test-review-plan.py`
- `plugins/mill/integration_tests/test-spawn-units.py`
- `plugins/mill/integration_tests/test-spawn.py`
- `plugins/mill/integration_tests/test-status.py`
- `plugins/mill/scripts/_shortcuts.py`
- `plugins/mill/scripts/_skill_writer.py`
- `plugins/mill/scripts/millpy-abandon.py`
- `plugins/mill/scripts/millpy-add.py`
- `plugins/mill/scripts/millpy-claim.py`
- `plugins/mill/scripts/millpy-cleanup.py`
- `plugins/mill/scripts/millpy-color.py`
- `plugins/mill/scripts/millpy-fetch-issues.py`
- `plugins/mill/scripts/millpy-inspect.py`
- `plugins/mill/scripts/millpy-list.py`
- `plugins/mill/scripts/millpy-review-code.py`
- `plugins/mill/scripts/millpy-review-discussion.py`
- `plugins/mill/scripts/millpy-review-plan.py`
- `plugins/mill/scripts/millpy-skills-index.py`
- `plugins/mill/scripts/millpy-spawn.py`
- `plugins/mill/scripts/millpy-status.py`
- `plugins/mill/scripts/millpy-terminal.py`
- `plugins/mill/scripts/millpy-vscode.py`
- `plugins/mill/scripts/millpy-worktree.py`
- `plugins/mill/skills/mill-abandon/SKILL.md`
- `plugins/mill/skills/mill-add/SKILL.md`
- `plugins/mill/skills/mill-claim/SKILL.md`
- `plugins/mill/skills/mill-cleanup/SKILL.md`
- `plugins/mill/skills/mill-color/SKILL.md`
- `plugins/mill/skills/mill-fetch-issues/SKILL.md`
- `plugins/mill/skills/mill-go/SKILL.md`
- `plugins/mill/skills/mill-inspect/SKILL.md`
- `plugins/mill/skills/mill-list/SKILL.md`
- `plugins/mill/skills/mill-plan/SKILL.md`
- `plugins/mill/skills/mill-skills-from-scripts/SKILL.md`
- `plugins/mill/skills/mill-skills-index/SKILL.md`
- `plugins/mill/skills/mill-spawn/SKILL.md`
- `plugins/mill/skills/mill-start/SKILL.md`
- `plugins/mill/skills/mill-status/SKILL.md`
- `plugins/mill/skills/mill-terminal/SKILL.md`
- `plugins/mill/skills/mill-vscode/SKILL.md`
- `plugins/mill/skills/mill-worktree/SKILL.md`
- `plugins/mill/unit_tests/test-millpy-add.py`
- `plugins/mill/unit_tests/test-millpy-claim.py`
- `plugins/mill/unit_tests/test-millpy-color.py`
- `plugins/mill/unit_tests/test-millpy-fetch-issues.py`
- `plugins/mill/unit_tests/test-millpy-spawn.py`
- `plugins/mill/unit_tests/test-millpy-terminal.py`
- `plugins/mill/unit_tests/test-millpy-vscode.py`
- `plugins/mill/unit_tests/test-millpy-worktree.py`
- `plugins/mill/unit_tests/test-shortcut-wrapper.py`
- `plugins/mill/unit_tests/test-skill-writer.py`
</content>
</invoke>