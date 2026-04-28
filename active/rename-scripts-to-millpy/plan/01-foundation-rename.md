# Batch: foundation-rename

```yaml
task: 17 — par-E — Per-script skill wrappers (and/or rename to millpy-*)
batch: foundation-rename
cards: 10
verify: python plugins/mill/unit_tests/run-all.py
depends-on: []
```

## Batch Scope

This batch performs the entire rename mechanic in one atomic implementation pass: 17 entry-point script renames in `plugins/mill/scripts/`, 7 unit-test file renames in `plugins/mill/unit_tests/`, and every cross-reference update across the repo (skill bodies, CLAUDE.md, the `_shortcuts.SHORTCUT_SCRIPTS` list, test files, integration test fixtures). It also tightens the docstring line 1 of the two scripts whose existing first lines do not match the canonical `mill-<X> — <one-liner>` shape.

**External interface delivered:** every later batch can rely on `plugins/mill/scripts/millpy-<X>.py` being the canonical filesystem location of every entry-point script, and `_shortcuts.SHORTCUT_SCRIPTS` containing the new `millpy-` stems. Verification = full unit-test suite passes via `run-all.py`.

**Batch-local decision:** test-content updates use grep + Edit, not search-replace shell tools. Reason: prevent accidental replacements inside string literals that legitimately contain `mill-` prefixes that are not script paths (e.g. wiki branch names, slug strings, test fixtures unrelated to scripts).

## Cards

### Card 1: Rename 17 entry-point scripts via git mv

- **Reads:**
  - `.millhouse/wiki/active/rename-scripts-to-millpy/discussion.md`
  - `plugins/mill/scripts/_shortcuts.py`
- **Modifies:** none
- **Creates:**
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
- **Requirements:** Run `git mv` for every entry-point script in `plugins/mill/scripts/` whose name starts with `mill-` (17 files). Each rename adds a `py` infix: `mill-<X>.py` → `millpy-<X>.py`. Do NOT touch helpers prefixed with `_` (e.g. `_paths.py`, `_shortcuts.py`). Do NOT modify the file CONTENTS in this card — content edits live in later cards. Commit ONLY the renames in this card so git records the history-preserving move (a content edit in the same commit can confuse `git log --follow`). After the 17 renames, `ls plugins/mill/scripts/mill-*.py` must return zero matches.
- **Commit:** `task: rename 17 entry-point scripts to millpy-*.py`

### Card 2: Rename 7 unit-test files via git mv

- **Reads:**
  - `.millhouse/wiki/active/rename-scripts-to-millpy/discussion.md`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/unit_tests/test-millpy-claim.py`
  - `plugins/mill/unit_tests/test-millpy-color.py`
  - `plugins/mill/unit_tests/test-millpy-fetch-issues.py`
  - `plugins/mill/unit_tests/test-millpy-spawn.py`
  - `plugins/mill/unit_tests/test-millpy-terminal.py`
  - `plugins/mill/unit_tests/test-millpy-vscode.py`
  - `plugins/mill/unit_tests/test-millpy-worktree.py`
- **Requirements:** Run `git mv` for the 7 unit-test files whose names match `test-mill-<X>.py` AND whose `<X>` is one of the 17 renamed scripts (i.e. `test-mill-claim`, `test-mill-color`, `test-mill-fetch-issues`, `test-mill-spawn`, `test-mill-terminal`, `test-mill-vscode`, `test-mill-worktree`). Each becomes `test-millpy-<X>.py`. Do NOT rename `test-mill-merge-inplace.py` — there is no `mill-merge.py` script; it tests `_inplace.py` for the `mill-merge` skill. Do NOT modify the file CONTENTS. Commit only the renames.
- **Commit:** `task: rename 7 unit-test files to test-millpy-*.py`

### Card 3: Update `_shortcuts.SHORTCUT_SCRIPTS` and docstring

- **Reads:**
  - `plugins/mill/scripts/_shortcuts.py`
- **Modifies:**
  - `plugins/mill/scripts/_shortcuts.py`
- **Creates:** none
- **Requirements:** Edit `SHORTCUT_SCRIPTS` so every entry gains a `py` infix: `"mill-add"` → `"millpy-add"`, `"mill-list"` → `"millpy-list"`, etc. — all 13 entries. Also update the comment on the line above the list (currently `# User-callable v2 scripts and v1-ported entrypoints that are safe to expose / # as shortcuts.  Excluded: mill-skills-index, mill-review-*, mill-merge.`) to use the new prefix in the exclusion list (`millpy-skills-index, millpy-review-*`; `mill-merge` stays as-is because it is a skill, not a script). Verify the rendered shortcut wrapper still works: a fresh run of `_shortcuts.write_all` over a tempdir would now create files like `.millhouse/millpy-add.py` (whose body delegates to `<scripts-dir>/millpy-add.py` via the rendered template token `<SCRIPT>`). The template at `plugins/mill/templates/shortcut-wrapper.py` itself does not need editing — it uses `<SCRIPT>` as a token, not a hardcoded name.
- **Commit:** `task: update _shortcuts.SHORTCUT_SCRIPTS to millpy-* names`

### Card 4: Update CLAUDE.md script-name references (review terminology + repo layout pointers)

- **Reads:**
  - `CLAUDE.md`
- **Modifies:**
  - `CLAUDE.md`
- **Creates:** none
- **Requirements:** Three surgical edits in `CLAUDE.md`:
  1. **Line ~19, Review terminology table:** the `**API**` row currently reads `| **API** | The three review CLI scripts: \`mill-review-discussion.py\`, \`mill-review-plan.py\`, \`mill-review-code.py\`. |`. Update each of the three script names to its renamed form: `millpy-review-discussion.py`, `millpy-review-plan.py`, `millpy-review-code.py`.
  2. **`## Repo layout pointers` section:** the bullet `- \`plugins/mill/scripts/\` — flat Python (no submodules); \`mill-*.py\` CLI scripts + \`_*.py\` helpers. ...` contains the wildcard `mill-*.py` referring to the CLI script naming convention. Update the wildcard to `millpy-*.py`. The remainder of the bullet (`+ \`_*.py\` helpers. Helpers hold only production code; no \`if __name__ == "__main__":\` smoke-test blocks.`) stays unchanged — `_*.py` for helpers is unaffected by this task.
  3. **`## Path invariants` section:** the bullet beginning `- **All path resolution goes through \`_paths.py\`.**` ends with the phrase `do not scatter private \`_resolve_*\` functions across \`mill-*.py\` CLI scripts.` Update the wildcard `mill-*.py` to `millpy-*.py`. Leave the rest of the bullet untouched.

  Make these three substitutions. Do not touch unrelated prose, headings, or any other line that mentions `mill-X` if `X` is a skill name (e.g. `mill-merge`, `mill-cleanup`, `mill-receiving-review`) or a marker term (`mill-managed`, `mill-spawn-created`). The substitutions target script-filename patterns only — those always end in `.py` or are wildcards `mill-*.py`. After this card, `git grep -E 'mill-[a-z*]+\.py' CLAUDE.md` returns zero matches.
- **Commit:** `task: CLAUDE.md — update script references to millpy-* (API row + repo layout pointers)`

### Card 5: Update 5 existing SKILL.md files for renamed-script invocations

- **Reads:**
  - `plugins/mill/skills/mill-add/SKILL.md`
  - `plugins/mill/skills/mill-go/SKILL.md`
  - `plugins/mill/skills/mill-plan/SKILL.md`
  - `plugins/mill/skills/mill-skills-index/SKILL.md`
  - `plugins/mill/skills/mill-start/SKILL.md`
- **Modifies:**
  - `plugins/mill/skills/mill-add/SKILL.md`
  - `plugins/mill/skills/mill-go/SKILL.md`
  - `plugins/mill/skills/mill-plan/SKILL.md`
  - `plugins/mill/skills/mill-skills-index/SKILL.md`
  - `plugins/mill/skills/mill-start/SKILL.md`
- **Creates:** none
- **Requirements:** In each of the 5 SKILL.md files, replace every occurrence of `mill-<X>.py` (where `<X>` matches one of the 17 renamed scripts) with `millpy-<X>.py`. Concrete sites:
  - `mill-add/SKILL.md`: 3 occurrences of `mill-add.py` (line 3 frontmatter description; line 8 prose; lines 90, 105, 122, 131 in code blocks). Treat ALL `mill-add.py` strings the same way. (Line numbers approximate; grep for the literal token `mill-add.py`.)
  - `mill-go/SKILL.md`: 2 occurrences of `mill-review-code.py` (lines 96 and 131 at time of writing).
  - `mill-plan/SKILL.md`: 1 occurrence of `mill-review-plan.py` (line 59).
  - `mill-skills-index/SKILL.md`: 2 occurrences of `mill-skills-index.py` (lines 20 and 23). Note: line 20's bullet `**Run the scanner.** v2's flat-layout entrypoint is \`plugins/mill/scripts/mill-skills-index.py\`:` becomes `... \`plugins/mill/scripts/millpy-skills-index.py\`:`.
  - `mill-start/SKILL.md`: 1 occurrence of `mill-review-discussion.py` (line 73).

  Path form stays `plugins/mill/scripts/...` (relative), per the shared decision `existing-SKILL.md path form`. Do NOT add or remove the `--proposal-body-file` flag in `mill-add/SKILL.md` here — that is Batch 2 / Card 13. Do NOT touch unrelated prose. After this card, `git grep -E 'mill-(abandon|add|claim|cleanup|color|fetch-issues|inspect|list|review-code|review-discussion|review-plan|skills-index|spawn|status|terminal|vscode|worktree)\.py' plugins/mill/skills/` returns no hits.
- **Commit:** `task: 5 SKILL.md files — update script invocations to millpy-* names`

### Card 6: Update test-shortcut-wrapper.py

- **Reads:**
  - `plugins/mill/unit_tests/test-shortcut-wrapper.py`
  - `plugins/mill/scripts/_shortcuts.py`
- **Modifies:**
  - `plugins/mill/unit_tests/test-shortcut-wrapper.py`
- **Creates:** none
- **Requirements:** The test references the literal string `"mill-list"` (line 23 in the call to `render(..., {"SCRIPT": "mill-list"})`) and `"mill-list.py"` (lines 24, 25 in the assertion strings). Update both to `"millpy-list"` and `"millpy-list.py"` respectively. The `SHORTCUT_SCRIPTS` import (line 14) does not need changing — the constant's contents already changed in Card 3, and the test consumes whatever stems are in the list. After this card, the test, when run from `unit_tests/`, asserts that the rendered template substitutes `<SCRIPT>` → `millpy-list.py` and that `runpy.run_path` is in the rendered text. Do NOT change the structure of any test function or assertion.
- **Commit:** `task: test-shortcut-wrapper — update mill-list expectations to millpy-list`

### Card 7: Update content of renamed unit tests

- **Reads:**
  - `plugins/mill/unit_tests/test-millpy-claim.py`
  - `plugins/mill/unit_tests/test-millpy-color.py`
  - `plugins/mill/unit_tests/test-millpy-fetch-issues.py`
  - `plugins/mill/unit_tests/test-millpy-spawn.py`
  - `plugins/mill/unit_tests/test-millpy-terminal.py`
  - `plugins/mill/unit_tests/test-millpy-vscode.py`
  - `plugins/mill/unit_tests/test-millpy-worktree.py`
  - `plugins/mill/unit_tests/test-mill-merge-inplace.py`
  - `plugins/mill/unit_tests/test-abandon.py`
  - `plugins/mill/unit_tests/test-cleanup.py`
- **Modifies:**
  - `plugins/mill/unit_tests/test-millpy-claim.py`
  - `plugins/mill/unit_tests/test-millpy-color.py`
  - `plugins/mill/unit_tests/test-millpy-fetch-issues.py`
  - `plugins/mill/unit_tests/test-millpy-spawn.py`
  - `plugins/mill/unit_tests/test-millpy-terminal.py`
  - `plugins/mill/unit_tests/test-millpy-vscode.py`
  - `plugins/mill/unit_tests/test-millpy-worktree.py`
  - `plugins/mill/unit_tests/test-abandon.py`
  - `plugins/mill/unit_tests/test-cleanup.py`
- **Creates:** none
- **Requirements:** Each renamed unit test contains references to the script it exercises in the form `"mill-<X>.py"` or `"mill-<X>"` (script-stem strings used in path construction, runpy.run_path arguments, or argparse mock setup). Update all such references to the `millpy-` form. Use grep on each file: `grep -nE 'mill-(claim|color|fetch-issues|spawn|terminal|vscode|worktree)' <file>` — every match in a string context that refers to the script being tested gets the `py` infix; matches in unrelated contexts (e.g. branch names like `"mill-merge"`, slug strings like `"some-task"`) stay. The `test-mill-merge-inplace.py` file is included in the Reads list to verify it has NO references to renamed scripts (only to `mill-merge` skill state and `_inplace.py`); if it does have script references, update them too — but do NOT rename the file itself. After this card, `git grep -E 'mill-(claim|color|fetch-issues|spawn|terminal|vscode|worktree)\.py' plugins/mill/unit_tests/` returns no hits.
- **Commit:** `task: 7 renamed unit tests — update internal millpy-* references`

### Card 8: Update integration test content references

- **Reads:**
  - `plugins/mill/integration_tests/test-spawn.py`
  - `plugins/mill/integration_tests/test-spawn-units.py`
  - `plugins/mill/integration_tests/test-abandon.py`
  - `plugins/mill/integration_tests/test-cleanup.py`
  - `plugins/mill/integration_tests/test-inspect.py`
  - `plugins/mill/integration_tests/test-status.py`
  - `plugins/mill/integration_tests/test-review-code.py`
  - `plugins/mill/integration_tests/test-review-discussion.py`
  - `plugins/mill/integration_tests/test-review-plan.py`
- **Modifies:**
  - `plugins/mill/integration_tests/test-spawn.py`
  - `plugins/mill/integration_tests/test-spawn-units.py`
  - `plugins/mill/integration_tests/test-abandon.py`
  - `plugins/mill/integration_tests/test-cleanup.py`
  - `plugins/mill/integration_tests/test-inspect.py`
  - `plugins/mill/integration_tests/test-status.py`
  - `plugins/mill/integration_tests/test-review-code.py`
  - `plugins/mill/integration_tests/test-review-discussion.py`
  - `plugins/mill/integration_tests/test-review-plan.py`
- **Creates:** none
- **Requirements:** Same approach as Card 7 but for integration tests. Each test invokes its script under test via subprocess, runpy, or path construction; update every literal `mill-<X>.py` string to `millpy-<X>.py` where `<X>` is one of the renamed scripts. Use grep per file: `grep -nE 'mill-(abandon|cleanup|inspect|status|spawn|review-code|review-discussion|review-plan)\.py' <file>`. Match scope: anywhere a string literal forms part of a path or subprocess argv pointing at the renamed script. Skip strings that are slugs/branches/wiki content. After this card, `git grep -E 'mill-(abandon|add|claim|cleanup|color|fetch-issues|inspect|list|review-code|review-discussion|review-plan|skills-index|spawn|status|terminal|vscode|worktree)\.py' plugins/mill/integration_tests/` returns no hits.

  **Defensive check for non-`.py` skill-name string assertions.** Some integration tests assert on substrings that look like script names but are actually skill names (no `.py` suffix). Concrete example: `test-abandon.py:139` asserts `"mill-cleanup" in result.stdout` — `mill-cleanup` is the SKILL name (which is unchanged by this task), not the script name (which becomes `millpy-cleanup.py`). The hint message `millpy-abandon.py` prints (`mill-abandon.py:108`: `f"Run 'mill-cleanup' from the hub to remove ..."`) refers to the skill, so the assertion still holds after the rename. The implementer should verify this by reading `millpy-abandon.py` line 108-ish during Card 8 implementation. If any printed string in a renamed script DOES embed `mill-X.py` (the script name with suffix), update it to `millpy-X.py` AND update the corresponding test assertion to match. This guards against silent breakage masked by `verify:` not running integration tests.
- **Commit:** `task: integration tests — update internal millpy-* references`

### Card 9: Update test-bootstrap.ps1

- **Reads:**
  - `plugins/mill/integration_tests/test-bootstrap.ps1`
- **Modifies:**
  - `plugins/mill/integration_tests/test-bootstrap.ps1`
- **Creates:** none
- **Requirements:** PowerShell file. Contains literal `mill-add.py` and `mill-list.py` invocations (per discussion: lines 119, 127, 181, 203 at time of writing — verify by grep). Update each to `millpy-add.py` / `millpy-list.py`. Do NOT change file structure, comments, or any non-script-name strings. After this card, `grep -nE 'mill-(add|list)\.py' plugins/mill/integration_tests/test-bootstrap.ps1` returns no hits.
- **Commit:** `task: test-bootstrap.ps1 — update mill-add/mill-list to millpy-* names`

### Card 10: Tighten docstring line 1 on `millpy-cleanup.py` and verify `millpy-claim.py`

- **Reads:**
  - `plugins/mill/scripts/millpy-cleanup.py`
  - `plugins/mill/scripts/millpy-claim.py`
  - `.millhouse/wiki/active/rename-scripts-to-millpy/discussion.md`
- **Modifies:**
  - `plugins/mill/scripts/millpy-cleanup.py`
- **Creates:** none
- **Requirements:**
  - `millpy-cleanup.py` currently has its docstring's first textual line set to `"Sweeper: reconcile hub git worktrees, ..."`. Rewrite it to the canonical shape: line 1 = `mill-cleanup — sweeper: reconcile hub git worktrees, wiki active/<slug>/ dirs, and Home.md markers based on status.md phase.` (or a similarly-condensed one-liner that fits on one line, ≤120 chars). The em-dash (`—`) is U+2014, NOT ASCII `--`. The remainder of the docstring stays verbatim. The `"""` opening quote line stays empty / on its own; line 1 of the docstring proper is the first textual line after the opener.
  - `millpy-claim.py` currently has line 1 set to `mill-claim — claim a task from the wiki Home.md in the current worktree.` (already conforms). The `# TODO(integration): ...` comment ABOVE the docstring is unrelated and stays. Verify by reading the file; if line 1 already conforms, no edit. If not (e.g. the rename triggered a docstring shift somehow), apply the same canonical fix.
  - All other scripts have line 1 already conforming — DO NOT touch them in this card. Reviewer will spot any drift.
  - The em-dash character is critical: copy-paste from another script's line 1 if uncertain (e.g. `millpy-add.py` line 2: `mill-add — append a task entry to the wiki's Home.md and regenerate the sidebar.`).
- **Commit:** `task: tighten docstring line 1 on millpy-cleanup`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` runs every `test-*.py` in the unit_tests directory as a subprocess. The set includes the 7 renamed `test-millpy-<X>.py` files (whose internals were updated in Card 7) and the unmodified `test-shortcut-wrapper.py` (whose expectations were updated in Card 6). Every test must exit 0 for verify to pass.

Integration tests under `plugins/mill/integration_tests/` are NOT run by `run-all.py` — they require real `git` and optionally real `claude` and are exercised manually by the developer. The plan reviewer will inspect Card 8's edits during plan review, but the verify command does not invoke them.

If a unit test fails after Card 7's edits, the most likely cause is a missed `mill-<X>` reference in a test fixture or path-construction site. Re-grep the failing test for `mill-<X>` (where `<X>` is any of the 17 renamed-script stems) and update each remaining match.
