# Batch: doc-polish

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: doc-polish
cards: 4
verify: null
depends-on: []
```

## Batch Scope

Pure markdown / SKILL.md edits. No Python touched. Delivers four small documentation fixes that the rest of the plan does not depend on:

- A1 — drop the HTML comment block from `plugins/mill/templates/Home.md` AND from this clone's live `<WIKI_PATH>/Home.md`.
- A2 — fix the PYTHONPATH snippet on lines 47-49 of `plugins/mill/skills/mill-setup/SKILL.md` to use `${env:CLAUDE_PLUGIN_ROOT}/scripts`.
- A4 — append a wiki-mutation row + paragraph to `plugins/mill/skills/workflow/SKILL.md`.
- A9 — append a numbered-list mandate paragraph to `plugins/mill/skills/conversation/SKILL.md`.

Verify: null because nothing here is executable; `mill-skills-index` does not need to be regenerated for SKILL.md body edits (only frontmatter `name:` / `description:` changes affect the index, and none of these touch frontmatter). The next batch's `verify:` reads the SKILL.md surface only as humans, not as test fixtures.

The live wiki Home.md edit (A1, second half) goes through `_wiki.write_commit_push` per Shared Decision "Wiki writes go through `_wiki.write_commit_push`". The implementer uses the same `PYTHONPATH=plugins/mill/scripts python -c "..."` form already used elsewhere in mill scripts.

## Cards

### Card 1: A1 — drop HTML comment block from Home.md (template + live wiki)

- **Reads:** `plugins/mill/templates/Home.md`, `<WIKI_PATH>/Home.md` (read live state via `_paths.resolve_wiki_path` to confirm comment lines exist before editing), `plugins/mill/scripts/_wiki.py` (for `write_commit_push` signature).
- **Modifies:** `plugins/mill/templates/Home.md`, `<WIKI_PATH>/Home.md` (committed via `_wiki.write_commit_push`).
- **Creates:** none.
- **Requirements:** drop lines 3-10 of `plugins/mill/templates/Home.md` (the `<!-- … -->` block plus the surrounding blank line so the file becomes `# Tasks\n` + trailing newline). Drop the analogous `<!-- … -->` block from the live wiki Home.md (lines 3-15 in the current state of this clone — read first, locate the `<!--` opener and `-->` closer, drop the block plus any leading blank line so the file remains `# Tasks` + tasks). The live wiki edit uses `_wiki.write_commit_push(wiki, ['Home.md'], 'chore: drop HTML comment block from Home.md')` via a Python snippet; raw `Edit`/`Write` against the wiki path is forbidden (Shared Decision). The template edit is a regular file edit. Sidebar regeneration is NOT required (sidebar derives from headings, not the comment block).
- **Commit:** `docs(home): drop comment block from Home.md (template + live wiki)`

### Card 2: A2 — fix mill-setup PYTHONPATH snippet

- **Reads:** `plugins/mill/skills/mill-setup/SKILL.md` (lines 44-52 surrounding the snippet; line 79 for the existing `${env:CLAUDE_PLUGIN_ROOT}` form to mirror), `CLAUDE.md` (project invariant).
- **Modifies:** `plugins/mill/skills/mill-setup/SKILL.md` (lines 47-49).
- **Creates:** none.
- **Requirements:** replace the body of the existing PowerShell fenced block on lines 47-49 from `$env:PYTHONPATH = (Resolve-Path 'plugins/mill/scripts').Path` to `$env:PYTHONPATH = "${env:CLAUDE_PLUGIN_ROOT}/scripts"`. Adjust the surrounding paragraph (lines 44-46, 50-53) only if it references the old form explicitly; otherwise leave unchanged. Do not edit any other PYTHONPATH occurrence in the file (line 79 already uses the correct form for `_sibling.py`; later phase examples on lines 96, 105-107 etc. invoke `python -c "..."` and are out of scope here).
- **Commit:** `docs(mill-setup): use ${env:CLAUDE_PLUGIN_ROOT} for PYTHONPATH snippet`

### Card 3: A4 — wiki-mutation rule in mill:workflow

- **Reads:** `plugins/mill/skills/workflow/SKILL.md` (whole file — short), `plugins/mill/skills/conversation/SKILL.md` (worktree-isolation paragraph for tone reference), `plugins/mill/scripts/_wiki.py` (function names referenced in the new row).
- **Modifies:** `plugins/mill/skills/workflow/SKILL.md`.
- **Creates:** none.
- **Requirements:** append a new row to the "Skill Invocation Table" exactly between the existing last row (`For response style guidelines`) and the `---` divider. Row text:

  ```
  | When mutating wiki state (Home.md, sidebar, status, per-task files) | Use `_wiki.write_commit_push`. Hold `_wiki.acquire_lock` only for shared wiki files (Home.md / `_Sidebar.md`); per-task files don't need the lock. Never edit wiki files via raw `Edit`/`Write`. |
  ```

  Then add a 2-3 line explanatory paragraph immediately below the table (and above the existing `---`). The paragraph clarifies: shared files (Home.md, `_Sidebar.md`) need the lock; per-task files (`active/<slug>/...`) do not. Cite the rationale: concurrent task-claim writers race on Home.md only. Keep the paragraph terse.
- **Commit:** `docs(workflow): mandate _wiki.write_commit_push for wiki mutations`

### Card 4: A9 — numbered-list mandate paragraph in mill:conversation

- **Reads:** `plugins/mill/skills/conversation/SKILL.md` (whole file — short).
- **Modifies:** `plugins/mill/skills/conversation/SKILL.md`.
- **Creates:** none.
- **Requirements:** add a new paragraph at the end of the existing "User Choices" section, immediately before the next top-level `## File Writing` heading. Paragraph text:

  ```
  **Skill authors:** any new skill that prompts the user MUST present options as a numbered text list per the rules above. This is non-negotiable for new skills and applies retroactively — when you touch an existing skill that uses prose prompts, convert them.
  ```

  No reformatting of the surrounding rules; do not move or renumber the existing bullets.
- **Commit:** `docs(conversation): mandate numbered text lists for any user choice`

## Batch Tests

`verify: null`. Pure documentation; no runnable surface. Manual smoke: render the touched SKILL.md files in a markdown viewer to confirm formatting. Confirm `git diff plugins/mill/templates/Home.md plugins/mill/skills/` is the expected four edits.
