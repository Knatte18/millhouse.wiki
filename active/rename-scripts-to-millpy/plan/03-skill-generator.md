# Batch: skill-generator

```yaml
task: 17 — par-E — Per-script skill wrappers (and/or rename to millpy-*)
batch: skill-generator
cards: 3
verify: python plugins/mill/unit_tests/test-skill-writer.py
depends-on: [foundation-rename]
```

## Batch Scope

Builds the deterministic Python helper module (`_skill_writer.py`) and the LLM-driven skill (`mill-skills-from-scripts`) that together generate per-script SKILL.md files. The helper exposes the skip-list constant + two functions; the skill is the editorial layer that reads each script, drafts the SKILL.md body content, and calls `write_skill_file` to persist it. Tests are written first (TDD), then the helper, then the skill body.

**External interface:** other code importing `_skill_writer` gets `SKILL_GENERATOR_SKIP`, `iter_target_scripts(plugins_root)`, and `write_skill_file(skill_name, body, plugins_root)`. The new SKILL.md at `plugins/mill/skills/mill-skills-from-scripts/SKILL.md` becomes invokable as `/mill:mill-skills-from-scripts` after `mill-skills-index` is re-run (Batch 4).

**Batch-local decision:** put the helpers in a NEW file `_skill_writer.py` rather than extending `_shortcuts.py`. Reason: `_shortcuts.py` is currently 70 lines and adding 3 functions + a constant + a docstring would push it past the 100-line threshold the discussion mentioned, AND `_skill_writer.py` has its own concern (skill-generation) that is logically separate from "shortcut wrappers" (mill-setup Phase 4.7 wrapper writing).

## Cards

### Card 14: Write `test-skill-writer.py` (TDD — failing tests first)

- **Reads:**
  - `plugins/mill/scripts/_shortcuts.py`
  - `plugins/mill/unit_tests/test-shortcut-wrapper.py`
  - `.millhouse/wiki/active/rename-scripts-to-millpy/discussion.md`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/unit_tests/test-skill-writer.py`
- **Requirements:** Mirror the structure of `test-shortcut-wrapper.py` (`from __future__ import annotations`, `sys.path.insert` for the scripts dir, a `main()` function returning 0/1, `if __name__ == "__main__":` guard). Import `_skill_writer` (which does not exist yet — these tests must FAIL). Cover three behaviours:

  1. **`SKILL_GENERATOR_SKIP` is `["mill-add"]` exactly.** `assert _skill_writer.SKILL_GENERATOR_SKIP == ["mill-add"]`. Single-entry. The constant is a module-level `list[str]` (not tuple, not frozenset). Single-entry rationale documented in the helper docstring (per discussion D7).

  2. **`iter_target_scripts(plugins_root)` returns the 12 expected paths.** Use `tempfile.TemporaryDirectory()` to construct a fake `<tmp>/mill/scripts/` directory containing 13 files (one per `SHORTCUT_SCRIPTS` entry — touch-files, no content needed). Call `_skill_writer.iter_target_scripts(Path(tmp))`. Assert the result is a list of 12 `Path` objects (skip-list excludes `mill-add` → expect `millpy-add.py` to be absent from the result). Assert each returned path ends with `.py` and starts with `<tmp>/mill/scripts/millpy-`. The 12 expected stems (in any order, but the test should sort for determinism): `millpy-list`, `millpy-status`, `millpy-inspect`, `millpy-spawn`, `millpy-claim`, `millpy-cleanup`, `millpy-abandon`, `millpy-color`, `millpy-terminal`, `millpy-vscode`, `millpy-worktree`, `millpy-fetch-issues`.

  3. **`write_skill_file(skill_name, body, plugins_root)` writes to the correct path.** Use `tempfile.TemporaryDirectory()`. Call `_skill_writer.write_skill_file("mill-spawn", "test body content\n", Path(tmp))`. Assert the file `<tmp>/mill/skills/mill-spawn/SKILL.md` exists and `read_text(encoding="utf-8") == "test body content\n"`. Run a SECOND call with different content and assert the file is overwritten (not appended; "always overwrites" per discussion D5). Run a THIRD call with a skill name that includes hyphens (`"mill-fetch-issues"`) and assert the directory `<tmp>/mill/skills/mill-fetch-issues/` is created.

  After this card, `python plugins/mill/unit_tests/test-skill-writer.py` exits 1 (the helper module does not exist; `import _skill_writer` raises `ModuleNotFoundError`).
- **Commit:** `task: test-skill-writer — failing tests for _skill_writer helpers (TDD)`

### Card 15: Create `_skill_writer.py` helper

- **Reads:**
  - `plugins/mill/scripts/_shortcuts.py`
  - `plugins/mill/unit_tests/test-skill-writer.py`
  - `.millhouse/wiki/active/rename-scripts-to-millpy/discussion.md`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/_skill_writer.py`
- **Requirements:** Create a new helper module at `plugins/mill/scripts/_skill_writer.py`. Module shape:

  ```python
  """
  Helpers for the mill-skills-from-scripts skill.

  Exposes the skip-list constant + two functions used by the skill body
  to produce per-script SKILL.md files. The skill itself (LLM-driven)
  drafts the body content; this module owns the deterministic file IO
  + filtering. No `if __name__ == "__main__":` block — this is a helper,
  not a CLI entry point.

  Public API:
      SKILL_GENERATOR_SKIP — list of skill names whose SKILL.md must not
          be regenerated (hand-written, judgment-heavy bodies).
      iter_target_scripts(plugins_root) — return the list of script paths
          eligible for skill generation.
      write_skill_file(skill_name, body, plugins_root) — write a
          generated SKILL.md to the canonical path. Always overwrites.
  """
  from __future__ import annotations

  from pathlib import Path

  import _shortcuts

  # Skill names (with hyphen, no `py` infix) whose SKILL.md is hand-written
  # and must survive regeneration. Today only `mill-add` qualifies — its
  # body is judgment-heavy (slug derivation, summary writing,
  # proposal-extraction heuristics). `mill-skills-index` is also
  # hand-written but is excluded one layer up (not in SHORTCUT_SCRIPTS),
  # so does NOT appear here.
  SKILL_GENERATOR_SKIP: list[str] = ["mill-add"]


  def _stem_to_skill_name(stem: str) -> str:
      """Map a script stem like ``"millpy-spawn"`` to skill name ``"mill-spawn"``.

      The rename convention adds a ``py`` infix to scripts but skill
      names keep the bare ``mill-`` prefix. This helper drops the ``py``.
      """
      if not stem.startswith("millpy-"):
          raise ValueError(f"Expected stem to start with 'millpy-': {stem!r}")
      return "mill-" + stem.removeprefix("millpy-")


  def iter_target_scripts(plugins_root: Path) -> list[Path]:
      """Return paths of scripts eligible for skill generation.

      Reads the canonical user-callable list from
      ``_shortcuts.SHORTCUT_SCRIPTS`` (post-rename: 13 entries with
      ``millpy-`` prefix). Maps each stem to a path under
      ``<plugins_root>/mill/scripts/<stem>.py``. Filters out scripts
      whose corresponding skill name is in :data:`SKILL_GENERATOR_SKIP`.

      Args:
          plugins_root: Filesystem path to the ``plugins/`` directory
              (production callers pass the resolved hub path; tests pass
              a tempdir whose layout mirrors the real one).

      Returns:
          List of ``Path`` objects, one per eligible script. Order
          matches ``SHORTCUT_SCRIPTS``. Paths are NOT verified to exist
          on disk — callers that care can ``.exists()`` each entry.
      """
      result: list[Path] = []
      for stem in _shortcuts.SHORTCUT_SCRIPTS:
          skill_name = _stem_to_skill_name(stem)
          if skill_name in SKILL_GENERATOR_SKIP:
              continue
          result.append(plugins_root / "mill" / "scripts" / f"{stem}.py")
      return result


  def write_skill_file(skill_name: str, body: str, plugins_root: Path) -> Path:
      """Write a generated SKILL.md to ``<plugins_root>/mill/skills/<skill_name>/SKILL.md``.

      Always overwrites — re-running the generator reproduces the file
      from current docstrings (idempotent under stable inputs). Creates
      the parent directory if missing.

      Args:
          skill_name: Skill name with hyphen (e.g. ``"mill-spawn"``),
              not ``"mill:spawn"`` and not ``"millpy-spawn"``.
          body: Full SKILL.md content as a string. Must include the
              ``---`` frontmatter and trailing newline.
          plugins_root: Filesystem path to the ``plugins/`` directory.

      Returns:
          The ``Path`` to the written SKILL.md file.
      """
      target_dir = plugins_root / "mill" / "skills" / skill_name
      target_dir.mkdir(parents=True, exist_ok=True)
      target = target_dir / "SKILL.md"
      target.write_text(body, encoding="utf-8")
      return target
  ```

  - The module imports `_shortcuts` (sibling import — works because callers `sys.path.insert` the scripts dir). NO `if __name__ == "__main__":` block (per CLAUDE.md global rule for helpers).
  - Path construction uses `plugins_root / "mill" / "scripts" / ...` — the production caller passes the absolute path to `<hub>/plugins/`, which makes paths resolve to the actual locations. Tests pass a tempdir that has the same `mill/scripts/` and `mill/skills/` substructure.
  - After this card, `python plugins/mill/unit_tests/test-skill-writer.py` exits 0.
- **Commit:** `task: _skill_writer — helper module for mill-skills-from-scripts`

### Card 16: Write `mill-skills-from-scripts` SKILL.md

- **Reads:**
  - `plugins/mill/scripts/_skill_writer.py`
  - `plugins/mill/scripts/_shortcuts.py`
  - `plugins/mill/skills/mill-skills-index/SKILL.md`
  - `plugins/mill/skills/mill-add/SKILL.md`
  - `.millhouse/wiki/active/rename-scripts-to-millpy/discussion.md`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/skills/mill-skills-from-scripts/SKILL.md`
- **Requirements:** Write a hand-authored SKILL.md that instructs Claude Code (an LLM agent) to read each eligible script and produce a tight per-script SKILL.md. Required sections:

  - **Frontmatter (`---` delimited):**
    ```yaml
    name: mill-skills-from-scripts
    description: Regenerate the per-script thin SKILL.md wrappers under plugins/mill/skills/. Reads each user-callable mill script's docstring and writes a tight ~10-15 line skill body. Manual invocation only — no pre-commit hook.
    ```

  - **Body sections** (in this order):
    1. `# mill-skills-from-scripts` — heading.
    2. **Purpose paragraph.** One paragraph (3–4 sentences) explaining what the skill does and when to invoke it (after a script's CLI changes; after a new entry is added to `_shortcuts.SHORTCUT_SCRIPTS`).
    3. `## Usage` — single fenced block: `/mill-skills-from-scripts`.
    4. `## How to invoke the helper`. Show the Python pattern callers use to load `_skill_writer` and iterate target scripts:
       ```python
       import sys
       sys.path.insert(0, '${CLAUDE_PLUGIN_ROOT}/scripts')
       import _skill_writer
       from pathlib import Path
       plugins_root = Path('${CLAUDE_PLUGIN_ROOT}').parent  # plugins/
       for script_path in _skill_writer.iter_target_scripts(plugins_root):
           # ... read docstring, draft body, write file
           _skill_writer.write_skill_file(skill_name, body, plugins_root)
       ```
       (Adjust the comment to clarify that `${CLAUDE_PLUGIN_ROOT}` resolves to `<plugin-cache>/mill/`, so its `.parent` is the `plugins/` dir — i.e. `/path/to/plugins/`. The plan reviewer will verify the path arithmetic against how mill-setup uses `${CLAUDE_PLUGIN_ROOT}`.)
    5. `## Steps` — numbered list:
       1. Read every script returned by `iter_target_scripts(plugins_root)`. For each script, derive `skill_name = "mill-<X>"` from its stem (`millpy-<X>.py` → `mill-<X>`).
       2. Extract line 1 of the script's module docstring (the first textual line inside the triple quotes). It is in the canonical shape `mill-<X> — <one-liner>`. The substring after the em-dash becomes the skill's `description:`.
       3. Draft a tight ~10–15 line SKILL.md body matching the canonical shape:
          ```
          ---
          name: mill-<X>
          description: <one-liner extracted from line 1>
          ---

          # mill-<X>

          <one short paragraph: what the script does and when CC reaches for it; derived from the script docstring's prose section>

          ## Run it

          ```bash
          python ${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py <args from Usage block>
          ```

          <2–3 lines of must-know constraints — e.g. "no wiki lock taken", "exits 1 if no .millhouse/wiki", or other tight invariants visible in the script docstring>
          ```
       4. Call `_skill_writer.write_skill_file(skill_name, body, plugins_root)` for each script.
       5. After all 12 are written, run `mill-skills-index` to refresh `SKILLS.md`: `python ${CLAUDE_PLUGIN_ROOT}/scripts/millpy-skills-index.py`.
       6. Commit and push the 12 new SKILL.md files + the regenerated `SKILLS.md` in one commit.

    6. `## Rules`:
       - Body length is the contract: ~10–15 lines including frontmatter. Hard ceiling: 25 lines. Never dump the full docstring verbatim — that bloats Claude Code's startup index.
       - Use the Unicode em-dash `—` (U+2014) where the source docstring uses it. Never substitute ASCII `--`.
       - Path token `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py` is mandatory (per CLAUDE.md path-invariant rule).
       - Do NOT regenerate skills whose name is in `_skill_writer.SKILL_GENERATOR_SKIP` (today: `mill-add`). The helper's `iter_target_scripts` already excludes them; double-check before writing.
       - Skip-listed: `mill-add`. Excluded one layer up (not in `SHORTCUT_SCRIPTS`): the 3 review scripts and `mill-skills-index`.

  - The body must be a complete, self-sufficient skill — a fresh CC session reading just this SKILL.md (with no conversation history) must be able to generate the 12 SKILL.md files correctly.
- **Commit:** `task: mill-skills-from-scripts — new skill body`

## Batch Tests

`verify: python plugins/mill/unit_tests/test-skill-writer.py` exits 0 only when all three test cases from Card 14 pass against the helper from Card 15. Card 16 is a SKILL.md-only edit not covered by the verify command. The plan reviewer reviews Card 16 directly; `mill-skills-index` (run in Batch 4) confirms the SKILL.md frontmatter is parseable.

If verify fails:
- Constant-test fail → `SKILL_GENERATOR_SKIP` is the wrong shape or content. Verify the module exports it as a `list[str]` with exactly `["mill-add"]`.
- `iter_target_scripts` fail (wrong count, wrong order, missing skip) → inspect the loop's filter logic. The skip-list contains skill names; the iteration produces script stems; the comparison must run `_stem_to_skill_name(stem) in SKILL_GENERATOR_SKIP`, not `stem in SKILL_GENERATOR_SKIP`.
- `write_skill_file` fail (file not where expected, content wrong, dir not created) → check the path construction `plugins_root / "mill" / "skills" / skill_name / "SKILL.md"` and `mkdir(parents=True, exist_ok=True)`.
