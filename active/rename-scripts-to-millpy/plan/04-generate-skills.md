# Batch: generate-skills

```yaml
task: 17 — par-E — Per-script skill wrappers (and/or rename to millpy-*)
batch: generate-skills
cards: 2
verify: python plugins/mill/scripts/millpy-skills-index.py
depends-on: [skill-generator]
```

## Batch Scope

Final batch. The implementer follows the instructions in `plugins/mill/skills/mill-skills-from-scripts/SKILL.md` (created in Batch 3 / Card 16) to produce 12 thin per-script SKILL.md files. After the 12 files are written, `millpy-skills-index.py` regenerates the root `SKILLS.md` to include the new entries (plus the new `mill-skills-from-scripts` skill itself, which becomes the 13th newly-tracked skill in this run).

**External interface:** after this batch, every user-callable mill script has either a hand-written rich SKILL.md (mill-add, mill-skills-index, mill-skills-from-scripts) or a generated thin SKILL.md (the 12 listed below). Claude Code's startup index includes them all.

**Batch-local decisions:**
- The implementer is an LLM; the work is editorial (drafting tight bodies from script docstrings). There is no unit test for the bodies themselves — verification is mechanical (frontmatter parses) and via plan review (visual sanity check).
- The Run-it command in each generated body uses `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py` per CLAUDE.md path-invariant rule. The 5 existing SKILL.md files use the relative `plugins/mill/scripts/...` form — that is intentional and out of scope for this task per the discussion.

## Cards

### Card 17: Generate 12 thin SKILL.md files

- **Reads:**
  - `plugins/mill/skills/mill-skills-from-scripts/SKILL.md`
  - `plugins/mill/scripts/_skill_writer.py`
  - `plugins/mill/scripts/_shortcuts.py`
  - `plugins/mill/scripts/millpy-list.py`
  - `plugins/mill/scripts/millpy-status.py`
  - `plugins/mill/scripts/millpy-inspect.py`
  - `plugins/mill/scripts/millpy-spawn.py`
  - `plugins/mill/scripts/millpy-claim.py`
  - `plugins/mill/scripts/millpy-cleanup.py`
  - `plugins/mill/scripts/millpy-abandon.py`
  - `plugins/mill/scripts/millpy-color.py`
  - `plugins/mill/scripts/millpy-terminal.py`
  - `plugins/mill/scripts/millpy-vscode.py`
  - `plugins/mill/scripts/millpy-worktree.py`
  - `plugins/mill/scripts/millpy-fetch-issues.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/skills/mill-list/SKILL.md`
  - `plugins/mill/skills/mill-status/SKILL.md`
  - `plugins/mill/skills/mill-inspect/SKILL.md`
  - `plugins/mill/skills/mill-spawn/SKILL.md`
  - `plugins/mill/skills/mill-claim/SKILL.md`
  - `plugins/mill/skills/mill-cleanup/SKILL.md`
  - `plugins/mill/skills/mill-abandon/SKILL.md`
  - `plugins/mill/skills/mill-color/SKILL.md`
  - `plugins/mill/skills/mill-terminal/SKILL.md`
  - `plugins/mill/skills/mill-vscode/SKILL.md`
  - `plugins/mill/skills/mill-worktree/SKILL.md`
  - `plugins/mill/skills/mill-fetch-issues/SKILL.md`
- **Requirements:** Follow the instructions in `plugins/mill/skills/mill-skills-from-scripts/SKILL.md` for steps 1–4 only. **Do NOT execute steps 5–6 from the SKILL.md** (the skills-index run and commit) — Card 18 owns that step with a separate commit. This card commits ONLY the 12 generated SKILL.md files. For each of the 12 scripts listed in `Reads:`:
  1. Read the script file. Locate the module docstring (the triple-quoted block at file top).
  2. Extract line 1 of the docstring (the first textual line inside the triple quotes). Confirm it matches `mill-<X> — <one-liner>` shape; the substring after `—` is the description.
  3. Draft a SKILL.md body matching the canonical shape from the shared decision `generated-skill body shape`:
     - `---` frontmatter with `name: mill-<X>` and `description: <line-1-after-em-dash>`.
     - `# mill-<X>` heading.
     - One short paragraph (1–3 sentences) summarising what the script does and when Claude Code reaches for it. Derive this from the script's docstring prose (NOT verbatim — distill).
     - `## Run it` section with a fenced `bash` block: `python ${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py <args>`. Args come from the script's `Usage:` block in the docstring; pick the canonical invocation form.
     - 2–3 lines of must-know constraints picked from the docstring (exit codes, lock semantics, side effects, environmental preconditions). Pick the ones a caller most needs to know.
  4. Call `_skill_writer.write_skill_file("mill-<X>", body, plugins_root)` to write the file. Compute `plugins_root` from the worktree root: `Path('plugins').resolve()`.
  5. Body length: target 10–15 lines, hard ceiling 25 lines (frontmatter included). If the natural distillation runs longer, prune.

  Constraints (from the SKILL body):
  - The em-dash `—` is U+2014. Use the same character used in the source docstring; never substitute ASCII `--`.
  - The `## Run it` block uses `${CLAUDE_PLUGIN_ROOT}/scripts/millpy-<X>.py`, not the relative `plugins/mill/scripts/...` form.
  - Do NOT generate a SKILL.md for `mill-add` (in `SKILL_GENERATOR_SKIP`).
  - Do NOT generate a SKILL.md for any script not in `_shortcuts.SHORTCUT_SCRIPTS` (review scripts, `mill-skills-index`).
  - For idempotency: the generator always overwrites. Re-running this card with no script changes produces the same 12 SKILL.md files (modulo LLM editorial drift, which is acceptable).

  After all 12 files are written, sanity-check by running:
  ```bash
  python plugins/mill/scripts/millpy-skills-index.py
  ```
  Verify the stderr contains no `[skills-index] skip` warnings — every generated SKILL.md must have valid `---` frontmatter with `name:` and `description:` keys.
- **Commit:** `task: generate 12 thin SKILL.md files for user-callable scripts`

### Card 18: Regenerate `SKILLS.md`

- **Reads:**
  - `plugins/mill/scripts/millpy-skills-index.py`
  - `SKILLS.md`
- **Modifies:**
  - `SKILLS.md`
- **Creates:** none
- **Requirements:** Run `python plugins/mill/scripts/millpy-skills-index.py` from the hub root. The script writes the regenerated `SKILLS.md` deterministically (alphabetical by skill name within each plugin, `\n`-only line endings, trailing newline). After this card, `SKILLS.md` lists:
  - Pre-existing mill skills (all retained — orchestration, git-*, etc.).
  - The 12 new generated thin skills (mill-list, mill-status, mill-inspect, mill-spawn, mill-claim, mill-cleanup, mill-abandon, mill-color, mill-terminal, mill-vscode, mill-worktree, mill-fetch-issues).
  - The new `mill-skills-from-scripts` skill from Batch 3.
  - Any other plugins (codeguide, csharp, python, weblens) — unchanged.

  Do NOT hand-edit `SKILLS.md` — it is fully generated by the script. If the diff includes spurious changes (line endings, ordering), investigate the script first; do not paper over it with a manual edit.

  Sanity check: `python plugins/mill/scripts/millpy-skills-index.py` exits 0 with no `[skills-index] skip` warnings on stderr. The verify command for this batch runs exactly that.
- **Commit:** `task: regenerate SKILLS.md to include the 12 new generated skills + mill-skills-from-scripts`

## Batch Tests

`verify: python plugins/mill/scripts/millpy-skills-index.py` exits 0 always (the script never raises on parse-failure of an individual SKILL.md — it just skips with a stderr warning). The verify confirms the script can run; the absence of `[skills-index] skip` warnings on stderr (visible to the implementer) confirms every generated SKILL.md has parseable frontmatter.

The plan reviewer additionally inspects:
- 3 of the 12 generated SKILL.md files (random sample) for adherence to the canonical body shape.
- `SKILLS.md` for inclusion of the 12 new skills + `mill-skills-from-scripts` as table rows.
- Frontmatter parseability of every generated SKILL.md (re-run skills-index after the implementer commits).

If verify "passes" but a frontmatter is malformed, the stderr will contain `[skills-index] skip <path>: missing frontmatter` lines — the implementer must fix the offending file and re-run before committing.
