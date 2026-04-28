# Discussion: 17 — par-E — Per-script skill wrappers (and/or rename to millpy-*)

```yaml
task: 17 — par-E — Per-script skill wrappers (and/or rename to millpy-*)
slug: rename-scripts-to-millpy
status: discussing
parent: main
```

## Problem

`plugins/mill/scripts/` and `plugins/mill/skills/` both use the `mill-*` prefix. Two recurring failure modes:

1. **Conversational ambiguity.** When the user says "kjør mill-spawn" or "kjør mill-start", Claude Code does not reliably resolve it to a script vs a skill — it sometimes searches for a `mill-spawn.py` when the user means the skill, and vice versa. The user has flagged this multiple times in real sessions; it is the originating complaint behind this task. (See `feedback_skill_first_not_script.md` in the user's memory store.)
2. **Context waste on script invocation.** When CC does need to invoke a mill script, it commonly ends up reading the script's source file just to learn the CLI shape (arg names, flag names, subcommands). The user described this as "helt håpløst sløsing av context" — every script invocation costs a redundant Read.

This task fixes both at once via a single, hard-break design: rename every entry-point script from `mill-*.py` to `millpy-*.py`, and add a thin Claude-Code-native skill wrapper for every user-callable script so CC sees the script's CLI shape in its skill index without ever reading the source file.

**Why now:** the user has flagged the script-vs-skill confusion repeatedly. The cost compounds every session. mill-v2 is pre-1.0 with no external consumers, so the breaking rename has zero downstream cost.

## Scope

**In:**

- Hard-rename every entry-point script under `plugins/mill/scripts/` from `mill-*.py` → `millpy-*.py`. 17 files.
- Rename `test-mill-*.py` test files (in `plugins/mill/unit_tests/` and `plugins/mill/integration_tests/`) to `test-millpy-*.py` *iff* they directly test a renamed script. 8 unit tests have this exact form.
- Update every cross-reference to a renamed script across the repo: SKILL.md files, `CLAUDE.md`, `_shortcuts.SHORTCUT_SCRIPTS`, `_shortcuts.py` docstring, `templates/shortcut-wrapper.py`, test files, test fixtures.
- Generate **12 new auto-generated thin skill wrappers** under `plugins/mill/skills/` (one per user-callable script that doesn't already have a skill).
- Add a new skill `mill-skills-from-scripts` whose body instructs CC to read each `millpy-*.py` and write the corresponding tight SKILL.md. The skill is the generator — there is no Python "skill writer" script.
- A small Python helper `_skill_writer.py` (or extension to `_shortcuts.py`) exposing the skip-list constant and a deterministic file-write helper for the skill bodies.
- Add `--proposal-body-file <path>` flag to `millpy-add.py`, mutually exclusive with the existing `--proposal-body` flag (folded scope from issue #37).
- Update `mill-add` SKILL.md to document the new flag.
- Run the new generator skill once at the end of this task to produce the 12 SKILL.md files; run `mill-skills-index` to refresh `SKILLS.md`.
- Update one new unit test for the deterministic skill-writer helper (file scan, skip-list, write-correct-path).
- Update [CLAUDE.md:19](CLAUDE.md#L19) — the "Review terminology API" line that names the three review scripts.

**Out:**

- Helper modules under `plugins/mill/scripts/` that already start with `_` (`_paths.py`, `_wiki.py`, `_shortcuts.py`, …). They are never user-callable and the underscore prefix already disambiguates. No rename, no skill.
- Backwards-compat shims (no symlinks, no `mill-X.py` stubs that print "renamed"). Hard rename only.
- A pre-commit hook that auto-regenerates per-script skills when scripts change. Out of scope for this task — manual `/mill-skills-from-scripts` invocation only. Scripts change rarely and CC + the developer can re-run the generator after a docstring edit.
- Per-script skill for the three review scripts (`millpy-review-{code,discussion,plan}.py`). They are internal API called only by orchestration skills, never user-typed in conversation. Renamed but no skill wrapper.
- Replacing the existing hand-written `mill-add` SKILL.md with auto-generated content. The judgment-heavy guidance stays; only the script-path references inside it are updated.
- Replacing the existing thin `mill-skills-index` SKILL.md with auto-generated content. It is hand-edited to update its `mill-skills-index.py` → `millpy-skills-index.py` references.
- Renaming `test-mill-merge-inplace.py` (no corresponding script — it tests `_inplace.py` for the `mill-merge` *skill*, not a script). Stays as-is.
- Touching docstring bodies beyond line 1 of each script. Standardisation of `Usage:` blocks across all scripts is explicitly out — generator is tolerant of any docstring shape.
- Updating legacy `specs/component/done-*.md` historical records — they reference past states and rewriting them is rewriting history. Frozen.
- Renaming `update-plugins.ps1` or any non-Python script.

## Decisions

### D1 — Path: rename + per-script skills (Option B in proposal)

- **Decision:** Hard-rename every entry-point `mill-*.py` to `millpy-*.py` *and* add a thin skill wrapper for every user-callable one. Both changes ship in this task.
- **Rationale:** The user has had repeated real-session confusion where CC and they themselves disagree on what "mill-X" means. Doing only one of (rename, skills) leaves residual ambiguity: rename-only doesn't fix the context-waste failure mode; skills-only leaves `mill-X.py` files on disk that look exactly like skill invocations in conversation. Total disambiguation requires both.
- **Rejected:** Option A (per-script skills only — keeps `mill-X.py` files visible in the file tree); Option C (rename only — does not fix the context-waste complaint).

### D2 — Rename scope: entry-point scripts only

- **Decision:** Only `mill-*.py` files under `plugins/mill/scripts/` are renamed (17 total). `_*.py` helper modules keep their underscore-prefix names.
- **Rationale:** The `_` prefix already prevents conversational ambiguity (no user types `_paths`). Renaming 32 helpers + every `import _paths` line in dozens of files is pure churn for no semantic gain.
- **Rejected:** Renaming helpers too.

### D3 — Test-file rename rule

- **Decision:** `test-mill-X.py` → `test-millpy-X.py` *only when* the test directly exercises a renamed script `mill-X.py`. The 7 files to rename in `plugins/mill/unit_tests/`: `test-mill-claim`, `test-mill-color`, `test-mill-fetch-issues`, `test-mill-spawn`, `test-mill-terminal`, `test-mill-vscode`, `test-mill-worktree`. (Note: `test-mill-fetch-issues` is in unit_tests; integration_tests has none with `test-mill-X` form except review tests. The pattern matches 8 files total in unit_tests; the 8th — `test-mill-merge-inplace` — is the special case below.)
- **Rationale:** Keeps the test name → script-under-test mapping obvious. A reader seeing `test-millpy-spawn.py` next to `millpy-spawn.py` understands them as a pair without effort.
- **Rejected:** Renaming all `test-mill-X.py` regardless of corresponding script (would touch `test-mill-merge-inplace.py`, which tests the `mill-merge` skill's in-place logic — no rename target).
- **Special case:** `test-mill-merge-inplace.py` stays. It tests `_inplace.py` (used by the `mill-merge` skill); there is no `mill-merge.py` script.

### D4 — Per-script skill set (12 new skills)

- **Decision:** Generate per-script skills for the 13 user-callable scripts in `_shortcuts.SHORTCUT_SCRIPTS`. Of those 13, one (`mill-add`) has an existing rich hand-written skill that must be preserved → goes in the skip-list. The remaining 12 get newly-generated skills.
- **What's already excluded *by virtue of not being in `SHORTCUT_SCRIPTS`*:** the 3 review scripts (`mill-review-{code,discussion,plan}` → renamed `millpy-review-*`) and `mill-skills-index` itself. They never reach the generator. See `_shortcuts.py` line 23 ("Excluded: mill-skills-index, mill-review-*, mill-merge").
- **Generated skills (12):** `mill-list`, `mill-status`, `mill-inspect`, `mill-spawn`, `mill-claim`, `mill-cleanup`, `mill-abandon`, `mill-color`, `mill-terminal`, `mill-vscode`, `mill-worktree`, `mill-fetch-issues`.
- **Skill name format:** `name: mill-<X>` (with hyphen, no colon). When CC invokes them they are shown as `mill:mill-<X>` because the plugin namespace is `mill`. This matches existing convention (`mill-add`, `mill-go`, `mill-plan`).
- **Rationale:** Review scripts are never user-typed; adding skills for them just clutters the skill index. mill-add's existing skill is judgment-heavy (slug derivation, summary writing, proposal-extraction heuristics) — a thin auto-generated wrapper cannot replicate that. Using `SHORTCUT_SCRIPTS` as the canonical source means there is exactly one list of "user-callable scripts" in the codebase; the skip-list shrinks to its narrow purpose (protect rich hand-written skills from clobber).
- **Rejected:** Generating for all 17 (clutter); replacing mill-add's rich skill with auto-generated thin (loses judgment guidance); a glob-based scan of `millpy-*.py` files (introduces a second source of truth that could drift from `SHORTCUT_SCRIPTS`).

### D5 — Generator architecture: skill, not script

- **Decision:** The generator is a skill `mill-skills-from-scripts` whose body instructs CC to read each `millpy-*.py` docstring and craft a tight ~10-15 line SKILL.md per script. The skill body contains the template, the skip-list pointer, and the body shape. Execution requires CC's editorial judgment per script.
- **Rationale:** Tight skill bodies need editorial selection ("which 2-3 constraints are critical?"). A pure Python script cannot do that — it would dump the full docstring verbatim, producing verbose mediocre output. The generator runs rarely (after a script API change), so LLM cost per run is negligible.
- **What's deterministic:** A small Python helper at `plugins/mill/scripts/_skill_writer.py` (or, equivalently, an extension to `_shortcuts.py`) exposing:
  - The skip-list constant: `SKILL_GENERATOR_SKIP = ["mill-add"]` — skill names (with hyphen, no `py` infix). Single entry; `mill-skills-index` is already excluded one level up because it isn't in `SHORTCUT_SCRIPTS`.
  - A function to enumerate the target scripts: `iter_target_scripts(plugins_root: Path) -> list[Path]` reads `_shortcuts.SHORTCUT_SCRIPTS` (post-rename: 13 entries of `millpy-<X>` stems), maps each stem to a `<plugins_root>/mill/scripts/<stem>.py` path, filters out any whose corresponding skill name (`mill-<X>`, derived by stripping the `py` from the prefix) is in `SKILL_GENERATOR_SKIP`. Result: 12 paths. The `plugins_root` parameter is what makes the function fixture-friendly for unit tests (callers in production pass the resolved hub `plugins/` dir).
  - A function `write_skill_file(skill_name: str, body: str, plugins_root: Path) -> Path` that writes a file at `plugins/mill/skills/<skill-name>/SKILL.md`, creating the directory if needed. Always overwrites.
- **What's LLM-driven:** The actual SKILL.md body content. CC reads each script in turn, drafts the body, and calls the helper to write it.
- **Idempotency:** Always overwrite (no skip-if-exists logic in the helper). Re-running the skill reproduces all 12 skill bodies from current docstrings; `SHORTCUT_SCRIPTS` + the skip-list together determine which skills get touched.
- **Rejected:** Pure Python script (output too verbose); markers-based regeneration (more complex than skip-list, no concrete benefit when only 1 file needs protection); glob-based filesystem scan (introduces a second source of truth — `SHORTCUT_SCRIPTS` is the canonical user-callable list and the generator follows it).

### D6 — Generated SKILL.md body shape

- **Decision:** Each generated SKILL.md is ~10–15 lines. Shape:
  ```markdown
  ---
  name: mill-<X>
  description: <one-liner derived from the script's docstring line 1>
  ---

  # mill-<X>

  <1 short paragraph: what the script does and when CC should reach for it>

  ## Run it

  ```bash
  python ${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py <args>
  ```

  <2–3 lines of must-know constraints — e.g. "no wiki lock taken" or "exits 1 if no .millhouse/wiki">
  ```
- **Rationale:** Frontmatter + invocation alone (~5 lines) is too sparse — CC needs the "when does it apply" prompt to pick the right skill. Full docstring dumping (~25+ lines) bloats the index. The intermediate shape balances both.
- **Path token:** `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py` per `CLAUDE.md` path-invariant rule. The skill must work in any clone that has the plugin installed, including downstream consumers without millhouse source.

### D7 — Idempotency: always overwrite, explicit skip-list

- **Decision:** Generator always overwrites. Skip-list `SKILL_GENERATOR_SKIP = ["mill-add"]` lives in `_skill_writer.py` (or `_shortcuts.py`) as a module-level constant. Skip-list entries are *skill names* (e.g. `"mill-add"`), not script stems (`"millpy-add"`). The generator derives skill name from script stem by stripping the `py` from the `millpy-` prefix.
- **Two-layer exclusion:** (1) `_shortcuts.SHORTCUT_SCRIPTS` is the canonical "user-callable scripts" list — review scripts and `mill-skills-index` are already absent. (2) `SKILL_GENERATOR_SKIP` strips out scripts within that list whose skill is hand-written and must survive regeneration. Today that's `mill-add` only.
- **Rationale:** Matches the `mill-skills-index` regeneration model. Predictable: re-running always produces the same 12 files from current docstrings. Single source of truth for "which scripts are user-callable" (`SHORTCUT_SCRIPTS`); narrow purpose for the skip-list (protect hand-written skills). Adding a new script with a hand-written skill is a one-line edit to the skip-list.
- **Rejected:** Skip-if-exists with `--force` flag (less predictable, requires the operator to remember what's stale); marker-based partial regeneration (overkill for 1 protected file); 5-entry skip-list with glob-based scan (defeats single-source-of-truth).

### D8 — Docstring tightening: line 1 only

- **Decision:** Touch only line 1 of each renamed script's module docstring, ensuring it matches the canonical shape `mill-<X> — <one-liner>`. Leave the rest of every docstring as-is.
- **Rationale:** Line 1 is the only field that flows verbatim from docstring → skill description (frontmatter `description:`). Everything else is CC's editorial. Standardising `Usage:` blocks across all scripts is a separate concern with no payoff for this task.
- **Special-cased scripts (need a line 1 fix):** `mill-cleanup.py` (currently starts with prose); `mill-claim.py` (has a `# TODO` comment above the docstring — keep it, but ensure the docstring's first line conforms). All others already conform.
- **Note for plan author:** The em-dash in the canonical shape is the Unicode em-dash `—` (U+2014), matching existing scripts. ASCII `--` is wrong.

### D9 — `--proposal-body-file <path>` flag (folded #37)

- **Decision:** Add `--proposal-body-file <path>` to `millpy-add.py` argparse. Mutually exclusive with `--proposal-body` via `parser.add_mutually_exclusive_group()`. When given, the script reads the file as UTF-8 and uses its content as the proposal body.
- **Rationale:** PowerShell heredocs and bash heredocs can mangle backticks and quotes when passed via `--proposal-body`. A file-based path is reliable for any payload.
- **Rejected:** Replacing `--proposal-body` entirely (forces file-based for all callers, including the trivial 30-character body case); silent override semantics if both supplied (mutual-exclusive errors are clearer).
- **mill-add SKILL.md update:** The existing rich skill body documents `--proposal-body` and demonstrates heredoc patterns. After this task, the skill body is hand-edited to: (a) replace `mill-add.py` → `millpy-add.py` references (3 occurrences), (b) add `--proposal-body-file` documentation as the recommended way to pass long bodies, (c) keep `--proposal-body` documented for short-string cases.

### D10 — Single-batch execution

- **Decision:** All 17 script renames + 8 test renames + every reference update + the new `--proposal-body-file` flag + the new `mill-skills-from-scripts` skill ship together. The 12 new SKILL.md files are produced by running the new skill once at the end of the implementation, before the final tests run.
- **Rationale:** No logical seam to split on. Every test references a script and most scripts are referenced by skills/CLAUDE.md/_shortcuts. Splitting into multiple batches creates a window where some files use the new name and others use the old, breaking tests in transit.
- **Rejected:** Per-script staged renames (slow, painful, no risk reduction since rename mechanics are mechanical).

### D11 — No backwards-compat shims

- **Decision:** Hard rename. No symlinks, no stub `mill-X.py` files, no aliases.
- **Rationale:** mill-v2 is pre-1.0 with no external consumers (millhouse plugin installs always pin a specific commit). Symlinks defeat the disambiguation goal — keeping `mill-X.py` resolvable preserves the confusion the rename is fixing. Stale callers get a clean `FileNotFoundError` and update.
- **Rejected:** Symlinks for one release (Windows requires admin/dev mode; defeats disambiguation); stub print-then-exit-1 files (same disambiguation problem; and a "removed" comment in code is exactly what `CLAUDE.md` global rules prohibit).

### D12 — VS Code "Run shortcut" wrappers under `.millhouse/`

- **Decision:** The shortcut wrappers in `.millhouse/<X>.py` (created by `mill-setup` Phase 4.7) follow the renamed scripts. After this task, `_shortcuts.SHORTCUT_SCRIPTS` lists the 13 entries with new names (e.g. `"millpy-add"`, `"millpy-list"`, …). Operators must re-run `/mill-setup` in every clone post-merge to regenerate `.millhouse/<X>.py` files. Old `.millhouse/mill-*.py` shortcut wrappers from before the rename will become stale; mill-setup does NOT delete them — operators delete by hand or `git clean -fdx .millhouse/`.
- **Rationale:** mill-setup is idempotent and only writes; it does not garbage-collect. The stale wrappers are inert (running them with the new plugin install produces a "file not found" inside runpy). Documenting the manual cleanup in the task wrap-up is enough.
- **Rejected:** Adding a sweep step to mill-setup that deletes old shortcut wrappers (out of scope; surprising side effect).

## Technical context

### Files that need their content updated (not just renamed)

The plan author should grep-and-edit `mill-(?:abandon|add|claim|cleanup|color|fetch-issues|inspect|list|review-code|review-discussion|review-plan|skills-index|spawn|status|terminal|vscode|worktree)\.py` across the entire repo and apply the `mill-` → `millpy-` substitution. Concretely, these locations contain references that must be updated:

- **5 SKILL.md files:** `plugins/mill/skills/{mill-add,mill-go,mill-plan,mill-start,mill-skills-index}/SKILL.md`. Every `python plugins/mill/scripts/mill-X.py` invocation becomes `python plugins/mill/scripts/millpy-X.py`. (Better still: switch them to `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-X.py` per CLAUDE.md path invariant — but only if `${CLAUDE_PLUGIN_ROOT}` is in scope where the skill body runs. Currently the SKILL.md files use the relative path; keep the same form unless the plan author identifies a reason to change.)
- **CLAUDE.md line 19** — the "Review terminology API" row that lists the three review scripts. Update names.
- **`plugins/mill/scripts/_shortcuts.py`** — the `SHORTCUT_SCRIPTS` list (every entry gains `py` infix); the docstring (`mill-skills-index, mill-review-*, mill-merge` exclusion comment); any other internal references.
- **`plugins/mill/templates/shortcut-wrapper.py`** — the template references `<SCRIPT>.py` via a token, so no rename of the token is needed; the rendered output uses whatever `_shortcuts.SHORTCUT_SCRIPTS` contains. Verify no hard-coded `mill-` strings remain.
- **`plugins/mill/unit_tests/test-shortcut-wrapper.py`** — references `mill-list`, `SHORTCUT_SCRIPTS`. Update both.
- **`plugins/mill/unit_tests/test-mill-*.py` (8 files)** — content references plus filename rename.
- **Integration tests** — `plugins/mill/integration_tests/test-{spawn,abandon,cleanup,inspect,status,review-*}.py` reference the scripts they invoke. Content only (filenames already use the short form).
- **`plugins/mill/integration_tests/test-bootstrap.ps1`** — hard-codes `mill-add.py` and `mill-list.py` invocations (lines 119, 127, 181, 203 at time of writing; verify line numbers during implementation). Update script paths to `millpy-add.py` / `millpy-list.py`. PowerShell file, content edits only.
- **`SKILLS.md`** at hub root — auto-generated by `mill-skills-index`. Re-run the script after the rename to regenerate (any `mill-X.py` paths embedded as link targets get refreshed).

### Helpers worth knowing

- **`_paths.py`** — `resolve_git_root()`, `resolve_wiki_path()`, `resolve_short_name()`. All scripts import these. Rename does not affect them.
- **`_wiki.py`** — `acquire_lock`, `release_lock`, `write_commit_push`. Used by Home.md/Sidebar mutators. No change.
- **`_render.py`** — token substitution for templates. Used by `_shortcuts.write_all` and `_vscode`. No change.
- **`_shortcuts.py`** — owns `SHORTCUT_SCRIPTS`. Add the skill skip-list constant here as well, OR create a sibling `_skill_writer.py`. Plan author chooses; both options are equally good. If `_shortcuts.py` grows to ~120 lines with the additions, extract; if it stays under 100, keep it co-located.
- **`templates/shortcut-wrapper.py`** — uses `<SCRIPT>` token via `_render.render`. The runpy-driven entrypoint resolution is unaffected by the rename; the *target* of `runpy.run_path` is `<scripts-dir>/<SCRIPT>.py`, which becomes `<scripts-dir>/millpy-<X>.py` once `SHORTCUT_SCRIPTS` contains the new names.

### Plan-DAG considerations

The implementation has rough natural batches even though they all ship together:

- **Batch I — rename mechanics.** `git mv` all 17 scripts + 8 tests; sed/Edit all references; update `_shortcuts.SHORTCUT_SCRIPTS`; update `templates/shortcut-wrapper.py` if needed; tighten docstring line 1 on the 2 special-cased scripts. Verify: full unit + integration test suites pass.
- **Batch II — `--proposal-body-file` flag.** Edit `millpy-add.py` argparse; edit mill-add SKILL.md to document. Verify: test-mill-add (if exists) passes, otherwise add a small unit test for the file-reading code path.
- **Batch III — generator skill.** Create `plugins/mill/skills/mill-skills-from-scripts/SKILL.md`. Add `_skill_writer.py` helper (or extend `_shortcuts.py`) with `SKILL_GENERATOR_SKIP` constant + `iter_target_scripts()` + `write_skill_file()`. Add unit test `test-skill-writer.py` covering the deterministic helpers. Verify: unit test passes; helper is invoked successfully from a Python REPL.
- **Batch IV — generate the 12 skills.** Invoke `/mill-skills-from-scripts` (the new skill) once. CC reads each `millpy-<X>.py` docstring and writes the SKILL.md per the body shape in D6. Run `/mill-skills-index` afterwards to refresh `SKILLS.md`. Commit all 12 generated files + the regenerated `SKILLS.md` in one commit.

The plan author may choose to reorder Batches II and III freely; they are independent. Batch I must precede all others (renames must land before anything else references the new names). Batch IV must be last (depends on the renamed scripts and the generator skill both existing).

### Gotchas

- **Hyphenated Python filenames cannot be imported.** `mill-spawn.py` cannot be `import mill-spawn`-ed. The `runpy.run_path` shim in `templates/shortcut-wrapper.py` exists for this reason. The rename to `millpy-spawn.py` doesn't change this constraint — the new files still can't be imported by name. Tests that need to invoke a script's `main()` must continue using `runpy.run_path` or subprocess.
- **`_wiki.write_commit_push` lock semantics.** Per-task wiki files (`active/<slug>/...`) don't need the shared `_wiki.acquire_lock`. Home.md and `_Sidebar.md` do. The rename touches neither — but if anything in this task ends up mutating Home.md (it doesn't, given current scope), the lock rules apply.
- **Windows path issues.** `mill-merge`, `mill-cleanup` and similar use `git -C <parent-path>` to operate on the parent worktree's git state without `cd`. The rename does not change this. The plan author should not introduce new code that does `cd <parent>` in any context — see CLAUDE.md `## Path invariants`.
- **`SKILL.md` frontmatter format.** Frontmatter uses `---` markers (the one place this is allowed by the markdown skill). All other markdown metadata uses ` ```yaml ` fenced blocks. The 12 generated skills must use `---` for the frontmatter.
- **`mill-skills-index` accepts both new skill files.** The scanner reads any SKILL.md under `plugins/*/skills/**/SKILL.md`. The new 12 files are picked up automatically; no special-casing needed.
- **The new `mill-skills-from-scripts` skill itself becomes a 13th newly-tracked skill.** It is hand-written (not auto-generated), but it ends up in `SKILLS.md` once `mill-skills-index` is re-run. That's the desired outcome.

### Out-of-scope but worth noting in passing

- Whether `update-plugins.ps1` operates on plugin directories or script names: per the proposal it operates on directories, no rename impact. Plan author should verify by reading the file once during Batch I.

## Constraints

- **`${CLAUDE_PLUGIN_ROOT}` rule (CLAUDE.md):** Plugin scripts must reference `${CLAUDE_PLUGIN_ROOT}` for intra-plugin paths, never `plugins/mill/...`. The new generated SKILL.md files in D6 use `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py`. Existing SKILL.md files that use the relative `plugins/mill/scripts/...` form may stay as-is (the rename is the focus; touching the path-form is a separate concern and out of scope per "Out" above).
- **Frontmatter format (CLAUDE.md):** generated markdown uses fenced ` ```yaml ` blocks, except for SKILL.md frontmatter which uses `---`. Both forms appear in this task: the 12 generated SKILL.md files use `---`; any new metadata blocks introduced elsewhere (e.g. status.md updates) use ` ```yaml `.
- **mill-receiving-review skill is mandatory** before reading any review output (CLAUDE.md). The plan author and implementer must load it before reading review files in any subsequent review round.
- **No `if __name__ == "__main__":` smoke tests in helpers** (CLAUDE.md). The new `_skill_writer.py` (if created) must not have one.
- **Wiki mutations go through `_wiki.write_commit_push`** with shared lock for Home.md/_Sidebar.md, no lock for per-task `active/<slug>/...` files. Not in this task's mutation set, but if anything changes scope, the rule applies.

No `CONSTRAINTS.md` at hub root.

## Testing

### Per-batch test approach

- **Batch I (rename mechanics):** Run `python plugins/mill/unit_tests/run-all.py` after every git mv + reference-update step. The 8 renamed `test-millpy-*` files must pass. The shortcut-wrapper test (`test-shortcut-wrapper.py`) verifies the rendered template references `millpy-list.py` (line 24 string check needs updating). Integration tests are run last to catch any subprocess-call-by-name issues. **TDD candidate:** `test-shortcut-wrapper.py` should be edited *first* to expect `millpy-list.py` — a failing test that proves the rename pipeline isn't done yet — then made green by completing the rename.
- **Batch II (`--proposal-body-file`):** Add a unit test under `plugins/mill/unit_tests/test-millpy-add.py` (new file, since no `test-mill-add.py` exists today) covering: (1) `--proposal-body-file <p>` reads file content and uses it as proposal body; (2) `--proposal-body` and `--proposal-body-file` together → argparse error; (3) `--proposal-body-file` with non-existent path → clean SystemExit with helpful message. **TDD candidate:** write all three tests first; they fail because the flag does not exist; then implement.
- **Batch III (generator helper):** Add unit test `plugins/mill/unit_tests/test-skill-writer.py` covering: (1) `iter_target_scripts(plugins_root)` returns the 12 scripts after applying the skip-list (uses `tempfile` fixture to fake the scripts dir); (2) `write_skill_file(skill_name, body, plugins_root)` creates `plugins/mill/skills/<skill-name>/SKILL.md` with the given content; (3) `SKILL_GENERATOR_SKIP` is a list of strings and contains exactly `["mill-add"]` (single entry — `mill-skills-index` is excluded one layer up via not being in `SHORTCUT_SCRIPTS`). **TDD candidate:** write the helper test first; the helper module does not exist; implement.
- **Batch IV (generated skills):** No unit-test for the LLM editorial output. Verification: after `/mill-skills-from-scripts` finishes, `python plugins/mill/scripts/millpy-skills-index.py` runs without warnings (every generated SKILL.md has valid frontmatter). Visual sanity-check on three generated bodies (e.g. `mill-spawn`, `mill-list`, `mill-fetch-issues`) — they should be 10–15 lines each, conform to D6 shape, and reference `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py`.

### Cross-cutting verification at end of task

- `python plugins/mill/unit_tests/run-all.py` exits 0.
- `python plugins/mill/scripts/millpy-skills-index.py` exits 0 with no `[skills-index] skip` warnings.
- `git grep -E 'mill-(abandon|add|claim|cleanup|color|fetch-issues|inspect|list|review-code|review-discussion|review-plan|skills-index|spawn|status|terminal|vscode|worktree)\.py'` returns no hits except in `specs/_legacy/`, `specs/component/done-*.md`, and any other historical-record paths explicitly out of scope.
- Walk the 12 new SKILL.md files; each has valid `---` frontmatter with `name:` and `description:`, ~10–15 line body, includes a `## Run it` section with a `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py` invocation.
- One sanity invocation: from a fresh terminal, `python plugins/mill/scripts/millpy-spawn.py --help` exits 0 and prints the argparse help (proves the rename didn't break sys.path manipulation in `_SCRIPTS = Path(__file__).resolve().parent`).

### Scenarios that must be covered

- Generated SKILL.md frontmatter is parseable by `mill-skills-index._extract_frontmatter`.
- The skip-list mechanism actually skips: re-running the generator does NOT touch `mill-add/SKILL.md` (which is judgment-heavy and must survive bit-for-bit) or `mill-skills-index/SKILL.md`.
- Re-running the generator twice in a row produces byte-identical output the second time. (Probabilistic for an LLM-driven generator; record the behaviour and note any drift in `mill-self-report` if it shows up.)
- `mill-add --proposal-body-file <missing-path>` fails cleanly without leaving partial state in Home.md.
- After the rename, `mill-setup` Phase 4.7 produces `.millhouse/millpy-add.py` (not `.millhouse/mill-add.py`) on a fresh setup.

## Q&A log

- **Q:** Option A (skills only), B (rename + skills), or C (rename only)? **A:** B. The user has had repeated real-session confusion; total disambiguation requires both.
- **Q:** Does "ALLE scripts" include `_*.py` helpers? **A:** No — only entry-point `mill-*.py`. Helpers stay (`_` already disambiguates).
- **Q:** Rename test files (`test-mill-X.py` → `test-millpy-X.py`)? **A:** Yes, but only the 8 in `unit_tests/` that test a renamed script. `test-mill-merge-inplace.py` stays (no rename target).
- **Q:** Skill name format — `mill-add` or `mill:add`? **A:** `mill-add` (with hyphen). The `mill:` plugin namespace prefix is added by CC at invocation time, producing `mill:mill-add`.
- **Q:** Generate per-script skills for review scripts (`mill-review-*`)? **A:** No. They are internal API called only by orchestration skills, never user-typed.
- **Q:** Replace the existing rich `mill-add` skill with auto-generated thin? **A:** No. Skip-list protects it. Manual edit only updates `mill-add.py` → `millpy-add.py` references and adds `--proposal-body-file` documentation.
- **Q:** Generator: pure Python script, or skill? **A:** Skill. Editorial judgment is needed for tight bodies; LLM cost is negligible because the generator runs rarely.
- **Q:** Generated body length? **A:** ~10–15 lines. Frontmatter + 1 paragraph + invocation block + 2–3 critical constraints. Verbatim docstring dumping is rejected as too verbose.
- **Q:** Source of truth for the skill description? **A:** Line 1 of the script's docstring (after the em-dash). Tighten line 1 on `mill-cleanup.py` and `mill-claim.py`; leave all other docstrings untouched.
- **Q:** Idempotency model? **A:** Always overwrite. `_shortcuts.SHORTCUT_SCRIPTS` is the canonical user-callable list (excludes review scripts and mill-skills-index). `SKILL_GENERATOR_SKIP = ["mill-add"]` strips out the one entry whose skill is hand-written. Result: 12 generated skills.
- **Q:** Pre-commit hook to keep skills in sync with scripts? **A:** No. Manual `/mill-skills-from-scripts` regeneration only. Out of scope for this task.
- **Q:** Add `--proposal-body-file <path>` to mill-add? **A:** Yes. Mutually exclusive with `--proposal-body`. Folded from issue #37.
- **Q:** Backwards-compat (symlinks, stub files)? **A:** No. Hard rename. mill-v2 is pre-1.0; no external consumers.
- **Q:** Single big-bang commit, or staged? **A:** Single batch-of-batches in this task; the plan DAG may split into Batches I–IV but they all ship together.
- **Q:** Path token in generated invocations: `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py` or `plugins/mill/scripts/millpy-<X>.py`? **A:** `${CLAUDE_PLUGIN_ROOT}` for the new generated skills (per CLAUDE.md path-invariant rule). Existing SKILL.md files use the relative form; updating those is out of scope (only the script-name substitution is in scope for them).
- **Q:** Touch legacy `specs/component/done-*.md`? **A:** No. Frozen historical records.
- **Q:** Do shortcut wrappers under `.millhouse/` get updated? **A:** Yes, indirectly — `_shortcuts.SHORTCUT_SCRIPTS` is updated, mill-setup Phase 4.7 regenerates wrappers on next `/mill-setup` run. Stale `.millhouse/mill-*.py` files are left as inert orphans; document the manual cleanup.
