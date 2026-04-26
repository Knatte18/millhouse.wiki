# Batch: doc-polish

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: doc-polish
cards: 5
verify: null
depends-on: []
```

## Batch Scope

Pure markdown / SKILL.md edits. No Python touched. Delivers four small documentation fixes that the rest of the plan does not depend on:

- A1 — drop the HTML comment block from `plugins/mill/templates/Home.md` AND from this clone's live `<WIKI_PATH>/Home.md`.
- A2 — fix the PYTHONPATH snippet in `plugins/mill/skills/mill-setup/SKILL.md` to use `${env:CLAUDE_PLUGIN_ROOT}/scripts`.
- A4 — append a wiki-mutation row + paragraph to `plugins/mill/skills/workflow/SKILL.md`.
- A9 — append a numbered-list mandate paragraph to `plugins/mill/skills/conversation/SKILL.md`.

Verify is null because nothing here is executable; `mill-skills-index` does not need to be regenerated for SKILL.md body edits (only frontmatter changes affect the index, and none of these touch frontmatter). The live wiki Home.md edit goes through `_wiki.write_commit_push` per Shared Decision "Wiki writes go through `_wiki.write_commit_push`".

## Cards

### Card 1: A1 — drop HTML comment block from Home.md (template + live wiki)

- **Reads:**
  - `plugins/mill/templates/Home.md`
  - `plugins/mill/scripts/_wiki.py`
  - `plugins/mill/scripts/_paths.py`
- **Modifies:**
  - `plugins/mill/templates/Home.md`
- **Creates:** none
- **Requirements:** drop lines 2-10 of `plugins/mill/templates/Home.md` (the blank line on line 2 PLUS the `<!-- … -->` block on lines 3-10) so the file becomes `# Tasks\n` + trailing newline. Drop the analogous blank-line + `<!-- … -->` block from the live wiki Home.md (locate the `<!--` opener and `-->` closer, drop the leading blank line + the comment block so the file remains `# Tasks` followed by exactly one blank line and then the first `## <task>` heading, byte-clean). The live wiki edit uses `_wiki.write_commit_push(wiki, ['Home.md'], 'chore: drop HTML comment block from Home.md')` via a Python snippet read+resolve via `_paths.resolve_wiki_path`. Raw `Edit`/`Write` against the wiki path is forbidden (Shared Decision). The template edit is a regular file edit. Sidebar regeneration is not required (sidebar derives from headings, not the comment block). Note: the live `<WIKI_PATH>/Home.md` is also touched by this card via `_wiki.write_commit_push` — not listed in `Modifies:` because Modifies is for in-tree files only; the wiki touch is described in Requirements.
- **Commit:** `docs(home): drop comment block from Home.md (template + live wiki)`

### Card 2: A2 — fix mill-setup PYTHONPATH snippet

- **Reads:**
  - `plugins/mill/skills/mill-setup/SKILL.md`
  - `CLAUDE.md`
- **Modifies:**
  - `plugins/mill/skills/mill-setup/SKILL.md`
- **Creates:** none
- **Requirements:** in lines 47-49 of `plugins/mill/skills/mill-setup/SKILL.md`, replace `$env:PYTHONPATH = (Resolve-Path 'plugins/mill/scripts').Path` with `$env:PYTHONPATH = "${env:CLAUDE_PLUGIN_ROOT}/scripts"`. Mirror the form already used on line 79 (the `_sibling.py` invocation). Adjust the surrounding paragraph (lines 44-46, 50-53) only if it references the old form explicitly; otherwise leave unchanged. Do not edit any other PYTHONPATH occurrence in the file.
- **Commit:** `docs(mill-setup): use ${env:CLAUDE_PLUGIN_ROOT} for PYTHONPATH snippet`

### Card 3: A4 — wiki-mutation rule in mill:workflow

- **Reads:**
  - `plugins/mill/skills/workflow/SKILL.md`
  - `plugins/mill/skills/conversation/SKILL.md`
  - `plugins/mill/scripts/_wiki.py`
- **Modifies:**
  - `plugins/mill/skills/workflow/SKILL.md`
- **Creates:** none
- **Requirements:** rather than adding the wiki-mutation rule as a TABLE row (which would mix prose into a column meant for `@skill-name` references), add it as a separate "Wiki mutations" subsection AFTER the existing Skill Invocation Table. The subsection contains: a short heading `## Wiki mutations`, then a 3-5 line paragraph stating the rule — wiki edits (`Home.md`, `_Sidebar.md`, `status`, per-task files under `active/<slug>/...`) MUST go through `_wiki.write_commit_push`. Hold `_wiki.acquire_lock` only for shared wiki files (Home.md and `_Sidebar.md`); per-task files don't need the lock because each task has a single writer. Never edit wiki files via raw `Edit`/`Write` — that bypasses the commit+push and the lock, leaving the wiki out of sync across machines. Keep the paragraph terse but concrete.
- **Commit:** `docs(workflow): mandate _wiki.write_commit_push for wiki mutations`

### Card 4: A9 — numbered-list mandate paragraph in mill:conversation

- **Reads:**
  - `plugins/mill/skills/conversation/SKILL.md`
- **Modifies:**
  - `plugins/mill/skills/conversation/SKILL.md`
- **Creates:** none
- **Requirements:** add a new paragraph at the end of the existing "User Choices" section, immediately before the next top-level `## File Writing` heading. Paragraph text: `**Skill authors:** any new skill that prompts the user MUST present options as a numbered text list per the rules above. This is non-negotiable for new skills and applies retroactively — when you touch an existing skill that uses prose prompts, convert them.`. No reformatting of surrounding rules; do not move or renumber existing bullets.
- **Commit:** `docs(conversation): mandate numbered text lists for any user choice`

### Card 28: A14 — card-reference format strictness in template + mill-plan

- **Reads:**
  - `plugins/mill/templates/plan-batch.md`
  - `plugins/mill/skills/mill-plan/SKILL.md`
- **Modifies:**
  - `plugins/mill/templates/plan-batch.md`
  - `plugins/mill/skills/mill-plan/SKILL.md`
- **Creates:** none
- **Requirements:**
  1. Update `plan-batch.md`: change the "Cards" instruction prose to mandate the bullet-list form for `Reads:` / `Modifies:` / `Creates:`. Replace the existing example `### Card 1` block with one that shows the new form: each field on its own line with one path per indented bullet underneath, e.g.:

     ```
     ### Card N: <short title>

     - **Reads:**
       - `path/a`
       - `path/b`
     - **Modifies:**
       - `path/c`
     - **Creates:**
       - `path/d`
     - **Requirements:** …
     - **Commit:** `<type>(<scope>): <summary>`
     ```

     Add one explicit instruction line: `Reads/Modifies/Creates fields contain ONLY backtick-wrapped paths in bullet form. No inline parenthetical commentary, no line-range suffixes (e.g. ":55-65"). Inline notes belong in Requirements:. When a field has nothing, write the literal "none" on the same line as the field label.`
  2. Update `mill-plan` SKILL.md "Cards `Reads:` must be comprehensive" bullet under Principles. Append: "and contain ONLY backtick-wrapped paths in bullet form — no inline prose, no line-range suffixes. Inline notes belong in Requirements: bodies."
- **Commit:** `docs(plan-batch,mill-plan): mandate bullet-form path lists in card fields`

## Batch Tests

`verify: null`. Pure documentation; no runnable surface. Manual smoke: render the touched SKILL.md files in a markdown viewer to confirm formatting. Confirm `git diff plugins/mill/templates/ plugins/mill/skills/` is the expected six edits (template Home.md, plan-batch template, mill-setup SKILL.md, workflow SKILL.md, conversation SKILL.md, mill-plan SKILL.md). Plus the live wiki Home.md edit (one extra wiki-side commit).
