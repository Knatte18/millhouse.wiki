# Discussion: mill v2 housekeeping: fix, cleanup, and convenience

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
slug: mill-polish
status: discussing
parent: main
```

## Problem

A batch of small tooling improvements accumulated during the initial v2 setup. None individually warrant a task, but together they form a coherent "polish what's already there" pass. Plus one new feature — `mill-claim` (in-place equivalent of `mill-spawn`) — that the user has been doing manually for the last few days with `git checkout -b`.

**Why now:** the user is about to hit `mill-go` for the first real autonomous task. Friction items hit during the bootstrap (wrong PYTHONPATH in docs, missing gitignore standards, no in-place mode, prose-instead-of-numbered prompts, missing user-callable shortcuts, no short repo name in VS Code title) need clearing before the workflow stabilises.

## Scope

**In:**

- Drop the HTML comment block from `plugins/mill/templates/Home.md` AND from this wiki's live `Home.md`.
- Fix `mill-setup` PYTHONPATH snippet (line 47-49 of its SKILL.md) to use `${env:CLAUDE_PLUGIN_ROOT}/scripts`.
- New `mill-setup` phase that idempotently writes a marker-bracketed block in `.gitignore` covering standard mill paths.
- Add a wiki-mutation rule (table row + paragraph) to `mill:workflow`.
- Add a paragraph under "User Choices" in `mill:conversation` mandating numbered-list options for any user choice in any new skill, and patch existing skills that violate.
- Redesign `mill-groom` Step 4: list ALL Home.md tasks numbered; pick by number; act by number; accumulate decisions; `done` writes proposal+approve. Drop the up-front candidate-flagging pass (instead, the action menu's "recommended" highlight uses the brevity thresholds). Preserve the existing proposal-extraction + Home.md auto-link semantics.
- Patch `mill-ghissues-to-tasks` Step 3 to use numbered options for the per-issue decision.
- Restore v1's `.millhouse/<script>.py` forwarding-wrapper pattern. mill-setup creates wrappers for: `mill-add`, `mill-list`, `mill-status`, `mill-inspect`, `mill-spawn`, `mill-claim`, `mill-cleanup`, `mill-abandon`, `mill-color`, `mill-terminal`, `mill-vscode`, `mill-worktree`, `mill-fetch-issues`. (Skip `mill-skills-index` — rare manual call; skip `mill-review-*` — orchestration-only.)
- Port v1 entrypoints not yet in v2: `mill-color`, `mill-terminal`, `mill-vscode`, `mill-worktree`, `mill-fetch-issues`. v1 reference at `C:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\`; port the logic, not the `millpy` package layout (v2 is flat).
- Refactor `mill-spawn` to share core logic with the new `mill-claim` via `_spawn_core.py`.
- New `mill-claim.py` script: claim a task in cwd, `git checkout -b <branch>`; no worktree, no `.millhouse/` re-copy, no VS Code colour bump, but write `.active` junction + `active.slug.md` + `wiki/active/<slug>/status.md` like spawn does.
- Multi-select picker in both `mill-spawn` and `mill-claim`: when N>1 tasks selected, fold them into one new task (LLM proposes title+slug, user edits), drop the source N from Home.md, then proceed with claim+spawn/claim on the merged task.
- New config field `repo.short_name` in wiki/config.yaml. mill-setup (hub) and mill-spawn / mill-claim (worktree, in-place) use it as the FIRST element of VS Code's `window.title`. Format: `"<short>: <slug>"` for task workspaces, `"<short>"` for the hub.
- Adjust `mill-merge` and `mill-abandon` to detect in-place tasks and skip `git worktree remove` (use `git branch -d` / `-D` instead).
- Fix slug-file convention mismatch: `_review_common.find_active_slug` / `load_task_title` look for legacy `.<slug>.slug.md` files; rewrite them to use `_active.read_slug` / `_active.read_all` against the canonical `active.slug.md` written by `_active.write`.
- Codify card-reference format strictness: every plan card's `Reads:` / `Modifies:` / `Creates:` field must contain ONLY a comma-separated list of backtick-wrapped paths (or the literal `none`). No inline parenthetical commentary. The reviewer's bulker (`_review_common.parse_batch_refs`) extracts backtick tokens and treats any non-existent or directory path as a warning-then-skip. Inline commentary belongs in the `Requirements:` body, never in the path-list fields.

**Out:**

- mill-go / mill-plan changes (those skills are not touched by this task).
- Review system / reviewer-module changes.
- Codeguide seed (separate task `codeguide-seed`).
- Cluster reviewer (separate task `cluster-reviewer`).
- VS Code colour palette tuning beyond the `short_name` integration.
- mill-resume rewrite (existing skill is sufficient; wrappers list does not include it because it is invoked via the slash command rather than a `.millhouse/` script).
- A `--no-stash` shortcut: the dirty-tree prompt in `mill-claim` is always interactive (no flag bypass), to avoid silent state.

## Decisions

### A1 — Home.md comment block removal (3)

- Decision: remove the `<!-- … -->` block from both `plugins/mill/templates/Home.md` (lines 3-10) and the live `<WIKI_PATH>/Home.md` (lines 3-15 of this wiki).
- Rationale: template fixes future clones; live edit fixes this clone now.
- Rejected: template-only (this wiki keeps stale comment); live-only (next mill-setup re-introduces it on a fresh clone).

### A2 — mill-setup PYTHONPATH fix (1)

- Decision: change line 47-49 of `plugins/mill/skills/mill-setup/SKILL.md` from `(Resolve-Path 'plugins/mill/scripts').Path` to `"${env:CLAUDE_PLUGIN_ROOT}/scripts"`.
- Rationale: project-wide invariant per CLAUDE.md ("Plugin scripts reference `${CLAUDE_PLUGIN_ROOT}`"); same file already uses this form on line 79.
- Rejected: leaving relative — works in the source tree but fails for plugin-cache invocation.

### A3 — Gitignore phase in mill-setup (1)

- Decision: insert a new phase after Phase 4.5 (hardlinks) and before Phase 5 (config.local). Behaviour:
  - Looks for marker block: `# === mill-managed (regenerated by mill-setup) ===` … `# === end mill-managed ===`.
  - If absent: append the marker block at end of `.gitignore` with the standard mill entries.
  - If present: rewrite contents between markers idempotently.
  - Standard entries inside the marker block: `**/.millhouse/`, `**/.scratch/`, `**/worktrees/`, `/.active`, plus any hardlink entries (formerly Phase 4.5 step 4 — that step is moved INTO the marker block to avoid duplication).
  - Lines OUTSIDE the markers are left untouched (preserves user-authored entries).
- Rationale: idempotent + reversible + non-destructive; mill-managed entries are visibly fenced.
- Rejected: append-if-missing per line (works but never reverts when config changes); full overwrite (destructive to user entries).

### A4 — Wiki-mutation rule in mill:workflow (1)

- Decision: append a row to the skill-invocation table in `plugins/mill/skills/workflow/SKILL.md`:
  > `| When mutating wiki state (Home.md, sidebar, status, per-task files) | Use _wiki.write_commit_push. Hold _wiki.acquire_lock only for shared wiki files (Home.md / _Sidebar.md); per-task files don't need the lock. Never edit wiki files via raw Edit/Write. |`
  Plus a 2-3 line paragraph below the table explaining lock scope (shared-vs-per-task) so the table row is unambiguous.
- Rationale: this rule is implicit today (every wiki-touching script uses `_wiki.write_commit_push`) but `mill:workflow` never mandates it. Fresh sessions sometimes raw-edit wiki files.
- Rejected: skip — too easy to forget for a new contributor or a new skill author.

### A5 — v1 shortcut wrappers in `.millhouse/`

- Decision: restore v1's `.millhouse/<script>.py` forwarding-wrapper pattern. Each wrapper resolves the latest semver under `~/.claude/plugins/cache/millhouse/mill/<version>/scripts/`, prepends it to `sys.path`, and exec's `from <module> import main; sys.exit(main())`. Verbatim across wrappers — only the module name varies.
- Wrappers shipped (decided by Claude per A5 user instruction "vurder hvilke som bør kalles direkte"):
  - **User-callable v2 scripts that already exist:** `mill-add`, `mill-list`, `mill-status`, `mill-inspect`, `mill-spawn`, `mill-cleanup`, `mill-abandon`.
  - **New v2 entrypoint added by this task:** `mill-claim`.
  - **New v2 entrypoint scripts (port from v1):** `mill-color`, `mill-terminal`, `mill-vscode`, `mill-worktree`, `mill-fetch-issues`.
  - **Excluded:** `mill-skills-index` (rare manual invocation; user runs the slash command), `mill-review-code` / `mill-review-discussion` / `mill-review-plan` (orchestration only — never user-invoked), `mill-merge` (orchestration via slash command).
- Wrappers are created or refreshed by mill-setup. Add a new Phase 4.7 ("Shortcut wrappers") that iterates over a hard-coded list (the same list as above) and writes each wrapper from a single `plugins/mill/templates/shortcut-wrapper.py` template, substituting the module name. Idempotent: skip if file exists with identical content.
- Rationale: matches v1 UX (`python .millhouse/mill-list.py` plus tab-completion). The forwarding wrapper means the user never sees the plugin-cache version path.
- Rejected: PATH-installed binaries (cross-platform pain; PowerShell `function` aliases are not portable to Git-Bash); skill-only invocation (slow for habitual users).

### A6 — `mill-claim` (in-place spawn)

- Decision: ship `mill-claim` as a new entrypoint at `plugins/mill/scripts/mill-claim.py`. Avoid duplication with `mill-spawn` by extracting shared logic into `_spawn_core.py`. Public functions in `_spawn_core`:
  - `pick_task_single_or_multi(tasks) -> (mode, picked_one_or_list, candidates)` — extends today's `pick_task` to return a LIST when the user multi-selects.
  - `claim_in_wiki(wiki, slug)` — wiki-locked Home.md mark + sidebar regen + commit.
  - `multi_select_groom_then_claim(wiki, slugs, merged_title, merged_slug, merged_body)` — one wiki transaction: drop N source entries, append the merged entry, regenerate sidebar, commit.
  - `capture_parent_branch(git_root) -> str`
  - `write_active_marker(mill_dir, slug, title, branch, ts)`
  - `write_initial_status(wiki, slug, title, ts, parent_branch)`
  - `recreate_active_junction(wiki, slug, mill_dir)` — make `.active` point at `wiki/active/<slug>/`.
- `mill-spawn.py` keeps its current top-level flow but delegates to `_spawn_core` for the shared steps. Worktree creation, `.millhouse/` propagation, junction set, and VS Code colour selection stay inside `mill-spawn.py`.
- `mill-claim.py` flow: `_wiki.sync_pull` → pick → (if multi: groom-merge) → claim → `git checkout -b <branch>` in cwd → recreate `.active` junction → write `active.slug.md` → write `status.md`. Skips: worktree creation, `.millhouse/` propagation, `.millhouse/wiki` junction (already exists), VS Code colour bump.
- Branch creation in mill-claim: `git checkout -b <branch>` from cwd. Branch name uses `spawn.branch_prefix` + slug, identical to mill-spawn (B5=1).
- Uncommitted-changes policy (B2): when working tree is dirty (`git status --porcelain` non-empty), prompt with a numbered list:

  ```
  Working tree has uncommitted changes. What should mill-claim do?
    1) Stash, create branch, then unstash on the new branch
    2) Carry the changes onto the new branch (no stash)
    3) Abort
  ```

  No "discard" option — too dangerous. Default highlighted option: 1 (stash+restore). Stash message format: `mill-claim stash before <slug>`.
- VS Code colour (B3): if cwd already has `.vscode/settings.json` with a non-green colour (already inside a worktree window), leave the file alone. If cwd is the hub (green), leave it green — operator stays in the hub window. Title still gets updated (see A10).
- mill-merge / mill-abandon detection (B4): when `_active.read_all()` shows `branch == <current branch in cwd>` AND `<container>/worktrees/<slug>/` does NOT exist, treat as in-place. mill-merge: `git checkout <parent>`; squash-merge `<task-branch>` into parent; `git branch -d <task-branch>`. mill-abandon: `git checkout <parent>`; `git branch -D <task-branch>`. Both clean up the `.active` junction.
- Rationale: covers the common "I'm in the hub already, just claim a task and start" path without VS Code window juggling. Shared `_spawn_core` keeps the code DRY.
- Rejected: `mill-spawn --inplace` (user prefers a separate command name for muscle memory); `mill-claim` as a thin in-process wrapper around `mill-spawn` (worktree creation is opt-in / opt-out asymmetry doesn't refactor cleanly into one entrypoint).

### A7 — Multi-select picker for `mill-spawn` / `mill-claim`

- Decision: when the picker offers candidates (no `--slug` short-circuit, no `[s]` fast-path, mode `numbered`), accept comma-separated multi-select (`1, 3, 4`). When N>1 selected:
  1. The script prints the source entries' titles + body excerpts on stderr, then prompts on stdin: `Merged title: ` followed by `Merged slug: `. The user types both. The frontend Claude session — running in the same terminal that pipes user input to the script — has read the bodies via the chat conversation, drafts a suggested title+slug in chat, and the user copies/edits/accepts the suggestion when typing into the script's prompts. The frontend never writes to the script's stdin programmatically — the user is always the typist. The script validates the slug against `_tasks_md`'s regex (`[a-z][a-z0-9-]*`) and re-prompts on bad input.
  2. The merged body is the concatenation of source bodies under sub-bullets, one bullet per absorbed task: `- (from <slug-X>) <first non-empty line>`. If concat exceeds `groom.brevity-threshold-lines` or `-chars`, the script offers a numbered prompt to extract to `proposal-<slug>.md` (1 = extract, 2 = keep inline).
  3. `_spawn_core.multi_select_groom_then_claim` writes the wiki transaction: drop the N source entries via `_tasks_md.remove_entry(text, slug)` per slug (NEW helper — `set_phase(slug, None)` only strips the phase marker, it does NOT delete the `## heading + [slug] + body` block); append the new entry via `_tasks_md.append_entry` (NEW helper to add); regenerate sidebar; one commit.
  4. Then proceed with the standard claim + spawn-or-claim flow on the merged slug.
- Single-select path is unchanged (one slug → one task).
- Wiki commit message format: `task: groom-and-claim <N>->1 (<merged-slug>; absorbed <slug-1>, <slug-2>, ...)`.
- Rejected: separate `mill-groom-and-spawn` entrypoint (duplication); auto-generate the merged title without user editing (user wants control over the resulting slug/title); accept a `--merge-slug` CLI arg (the script is interactive in the multi-select case anyway).

### A8 — `mill-groom` redesign

- Decision: rewrite Steps 3-4 of `plugins/mill/skills/mill-groom/SKILL.md`:
  1. Drop the up-front candidate-flagging pass. Read all entries; sort in file order.
  2. List ALL tasks numbered with `slug` + `title` + phase tag in parentheses:

     ```
     1) cluster-reviewer    Handler/cluster reviewer
     2) codeguide-seed      Codeguide seed for the hub repo
     3) mill-polish         mill v2 housekeeping (active — read-only)
     4) some-old-task       Old Backlog Item
     ```

  3. Prompt: `Pick a task number to act on, or "done" to commit the proposal:`
  4. On a number, show the entry body (truncated to ~5 lines) and present a numbered action menu:

     ```
     Task <N>: <slug> — <title>
     <body excerpt>

     Actions:
       1) Keep as-is
       2) Shorten
       3) Fold into <slug>
       4) Drop
       5) Extract to proposal
     ```

     The "Recommended" tag is appended to the action whose heuristic fires for the entry: Extract for entries above `groom.brevity-threshold-*`; Drop for entries already marked `[done]`; Keep otherwise.
  5. Decisions accumulate in memory until the user types `done`.
  6. The Step 5 (write proposal) and Step 6 (apply on approve) flows survive unchanged. The proposal-extraction action still writes `<wiki>/proposal-<slug>.md` and rewrites the Home.md entry to `See [proposal-<slug>.md](proposal-<slug>.md).`.
- `[active]` tasks are listed but selecting one prints "Active tasks are read-only — pick another." `[done]` tasks accept only Drop.
- Final approve / reject for the consolidated proposal stays as typed words `approve` / `reject` (commit clarity).
- Rationale: matches user's "much more interactive" mandate; numbered everywhere; preserves proposal-extraction + auto-link behaviour; keeps the all-or-nothing approval invariant.
- Rejected: keep candidate-flagging pre-pass (user wants ALL tasks visible by default).

### A9 — `mill:conversation` numbered-list paragraph

- Decision: add a paragraph under "User Choices" in `plugins/mill/skills/conversation/SKILL.md`:
  > **Skill authors:** any new skill that prompts the user MUST present options as a numbered text list per the rules above. This is non-negotiable for new skills and applies retroactively — when you touch an existing skill that uses prose prompts, convert them.
- Rationale: makes the existing rule-of-thumb a binding contract for plugin authors and audit checks.
- Rejected: skip — informal convention is fragile; new skills already drift.

### A10 — Repo short name + VS Code title

- Decision: add a new top-level config key in `wiki/config.yaml`:

  ```yaml
  repo:
    short_name: <NAME>     # e.g. "MH" — first element of VS Code window title
  ```

  Default when absent: derive from `<repo>` via `<REPO>[:2].upper()` (e.g. `millhouse` → `MI`). Document the recommended override.
- mill-setup (Phase 7, hub) sets `window.title = "<short>"` (no `${activeEditorShort}` for the hub, matching today's behaviour).
- mill-spawn / mill-claim sets `window.title = "<short>: <slug>"` for the new workspace.
  - `mill-spawn` writes the title into the new worktree's `.vscode/settings.json` (existing behaviour, just changed format).
  - `mill-claim` updates the hub's `.vscode/settings.json` title in place when the cwd IS the hub. When cwd is some other coloured worktree (already in a window with a title), leave both colour and title alone — the operator chose to claim a task into an existing workspace knowingly.
- The seed `wiki-config.yaml` template gains the `repo.short_name:` key with a comment showing how to override.
- Rationale: long repo names + slugs blow out the Windows 11 taskbar at small sizes; user wants a 2-3 char prefix that shrinks gracefully.
- Rejected: derive short name from the repo URL (no semantic value); make short name per-clone in `config.local.yaml` (then it diverges across machines — wiki/config.yaml is the right home because every clone of the same repo wants the same short name).

### A11 — `mill-ghissues-to-tasks` numbered options

- Decision: convert Step 3 per-issue prompt to a numbered list:

  ```
  Issue #<N>: <title>
    <body excerpt>

    1) New task (you draft a slug)
    2) Fold into existing task
    3) Skip
  ```

  When option 2 is picked, a follow-up prompt asks for the target slug (free text). When option 1, follow-up prompts for slug + summary (free text). Approve/reject of the consolidated proposal stays typed.
- Rationale: enforces A9's mandate; consistent with mill-groom's redesign.

### A13 — Slug-file convention unification

- Decision: rewrite `_review_common.find_active_slug` and `_review_common.load_task_title` to delegate to `_active.read_slug` and `_active.read_all` against the canonical `active.slug.md` (no leading dot, no slug-named file). Remove the legacy `.<slug>.slug.md` discovery branch.
- Rationale: today the review subsystem cannot find the slug written by `mill-spawn` because the two modules disagree on the marker filename. `_active.py` is the newer module (committed in `61a3f01 feat(spawn): write active.slug.md marker`); the review code predates it and was never migrated.
- Migration: search for callers of `find_active_slug` / `load_task_title` and confirm they pass `mill_dir`. The signatures stay the same; only the internal lookup changes. The rewrite catches `_active.ActiveError` (raised by `read_slug` / `read_all` when the marker is missing or malformed) and re-raises as `ReviewError` so existing callers' `except ReviewError:` blocks remain valid. Tests in `plugins/mill/unit_tests/` that fixture `.millhouse/.<slug>.slug.md` files must be updated to write `active.slug.md` instead.
- Rejected: keep both conventions (silently confusing); add a compatibility shim that tries new-then-old (carries the legacy convention forward forever).

### A14 — Card-reference format strictness (simple bullet lists)

- Decision: every plan card's `Reads:` / `Modifies:` / `Creates:` field is a SIMPLE BULLET LIST — one backtick-wrapped path per indented bullet line, no inline prose, no line-range suffixes (`:55-65`), no parenthetical notes (`(Card 7's signature)`), no commas separating multiple paths on one line. Form:

  ```
  - **Reads:**
    - `path/a`
    - `path/b`
  - **Modifies:**
    - `path/c`
  - **Creates:**
    - `path/d`
  ```

  When the field has nothing, write the literal:

  ```
  - **Modifies:** none
  ```

  Inline commentary belongs in the `Requirements:` body. Update the `plan-batch.md` template to show the new bullet form. Update `mill-plan` SKILL.md to mandate this format.
- Rationale: `_review_common.parse_batch_refs` extracts backtick tokens via regex; loose prose silently drops on the floor but obscures the format. Line-range suffixes (`mill-spawn.py:55-65`) inside backticks do not resolve as files, producing stderr warnings during bulking. Bullet-per-path makes the field scannable for humans AND keeps the parser unambiguous.
- Migration: this task's plan cards are themselves rewritten to the new form during mill-plan's bootstrap polish. The new rule lives in the template and SKILL.md so future plans land clean.
- Rejected: comma-separated single-line list (current format — messy when many paths); lenient parser (would mask real format errors); allow line-ranges (interesting metadata, but path-list fields are the wrong place — reviewers and implementers can read the whole file).

### A12 — Bootstrap path for this task itself

- Decision: this task was started via a "fake spawn" (manual creation of `.millhouse/active.slug.md`, claim of `[mill-polish]` in Home.md, and write of `wiki/active/mill-polish/status.md`) because the very feature this task adds — `mill-claim` — does not yet exist. The branch `small_enchancements` is treated as the in-place mill-claim branch; the parent is `main`. mill-merge will see `branch == small_enchancements`, no `<container>/worktrees/mill-polish/` directory, and apply the in-place merge path (decision A6).
- Implementation note for mill-plan: do not include a "delete proposal-spawn-inplace.md" cleanup step inside this task's batches — that wiki file is superseded by this discussion, and the cleanup belongs in mill-merge's normal "active dir → archive" sweep at task end.

## Technical context

### Files / modules touched

| Path | Action |
|---|---|
| `.gitignore` (this clone, plus any future) | Phase 4.5b writes the marker block; hardlink entries move inside the markers. |
| `plugins/mill/templates/Home.md` | Drop comment block (lines 3-10). |
| `plugins/mill/templates/wiki-config.yaml` | Add `repo.short_name:` key + comment. |
| `plugins/mill/templates/shortcut-wrapper.py` | NEW — single forwarding-wrapper template, module name templated via `<MODULE>` token. |
| `plugins/mill/skills/mill-setup/SKILL.md` | Fix PYTHONPATH (line 47-49). Add Phase 4.5b (gitignore). Add Phase 4.7 (shortcut wrappers). Update Phase 7 to use `repo.short_name`. |
| `plugins/mill/skills/workflow/SKILL.md` | Wiki-mutation row + paragraph. |
| `plugins/mill/skills/conversation/SKILL.md` | Numbered-list mandate paragraph under "User Choices". |
| `plugins/mill/skills/mill-groom/SKILL.md` | Steps 3-4 redesign per A8. |
| `plugins/mill/skills/mill-ghissues-to-tasks/SKILL.md` | Step 3 numbered options per A11. |
| `plugins/mill/scripts/mill-spawn.py` | Refactor to use `_spawn_core`; multi-select branch; use `repo.short_name` for window title. |
| `plugins/mill/scripts/mill-claim.py` | NEW — in-place equivalent. |
| `plugins/mill/scripts/_spawn_core.py` | NEW — extracted shared functions. |
| `plugins/mill/scripts/mill-color.py` | NEW — port from v1 `set_worktree_color`. |
| `plugins/mill/scripts/mill-terminal.py` | NEW — port from v1 `open_terminal`. |
| `plugins/mill/scripts/mill-vscode.py` | NEW — port from v1 `open_vscode`. |
| `plugins/mill/scripts/mill-worktree.py` | NEW — port from v1 `worktree`. |
| `plugins/mill/scripts/mill-fetch-issues.py` | NEW — port from v1 `fetch_issues`; thin CLI over existing `_gh_issues.fetch`. |
| `plugins/mill/scripts/mill-merge.py` (or skill) | Detect in-place via `_active` + cwd; skip `git worktree remove`. |
| `plugins/mill/scripts/mill-abandon.py` | Same in-place detection. |
| `plugins/mill/scripts/_tasks_md.py` | Add `append_entry(text, slug, title, body, has_proposal=False) -> str` AND `remove_entry(text, slug) -> str` helpers for the multi-select merge step. `remove_entry` deletes the heading + slug line + body block (everything from the `## <title>` line up to but not including the next `##` heading or EOF) — the existing `_HEADING_RE` only spans heading+slug, so a separate body-spanning regex is needed. |
| `plugins/mill/scripts/_vscode.py` | Accept `short_name` and `slug` to build the title; existing `window_title` parameter generalised. |
| `plugins/mill/scripts/_review_common.py` | Replace `find_active_slug` / `load_task_title` legacy `.<slug>.slug.md` lookup with `_active.read_slug` / `_active.read_all` against `active.slug.md` (A13). |
| `plugins/mill/unit_tests/test-review-*.py` (and any other affected tests) | Adapt fixtures from `.<slug>.slug.md` to `active.slug.md`. |
| `<WIKI_PATH>/Home.md` | One-shot manual edit (drop comment block). Done as a wiki commit. |
| `<WIKI_PATH>/config.yaml` | Add `repo.short_name: MH` for this wiki. Done as a wiki commit. |
| `plugins/mill/unit_tests/test-*.py` | New tests per the Testing section. |
| `plugins/mill/integration_tests/test-*.py` | New integration tests for mill-claim, multi-select, in-place merge. |

### Reusable helpers in v2

- `_wiki.write_commit_push`, `_wiki.acquire_lock` / `release_lock`, `_wiki.sync_pull`, `_wiki.read_junctions`, `_wiki.read_hardlinks` — every wiki write goes through here.
- `_tasks_md.parse`, `_tasks_md.set_phase`, `_tasks_md.claim` — Home.md heading manipulation. `set_phase(text, slug, None)` removes a phase marker (used in multi-select drop). NEW: `_tasks_md.append_entry`.
- `_sidebar.regenerate(wiki_path)` — sidebar refresh after Home.md edits.
- `_active.write` / `read_all` / `read_slug` — per-worktree marker file.
- `_status.render_initial`, `_status.append_phase` — status.md writer.
- `_paths.resolve_git_root`, `_paths.resolve_wiki_path` — every path resolution.
- `_junction.create`, `_junction.has_slug_token`, `_junction.resolve_target` — for the `.active` junction in mill-claim.
- `_subprocess_util.run` — git subprocess invocations.
- `_gh_issues.fetch`, `_gh_issues.detect_repo`, `_gh_issues.close_with_comment` — `mill-fetch-issues.py` is a thin CLI over `_gh_issues.fetch`.
- v1 reference at `C:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\` for porting. v1 uses a `millpy` package layout with `core/`, `entrypoints/`, `tests/`. v2 is flat — port the `main()` body and adapt imports to v2 helpers (`_subprocess_util`, `_paths`, etc.). Do NOT bring `millpy/` into v2.

### Gotchas

- Hardlink entries currently appended by Phase 4.5 step 4 must MOVE into the new marker block (A3) to avoid duplication. The hardlinks block in `wiki/config.yaml` becomes the source of truth; Phase 4.5b reads it on every run.
- `_tasks_md.claim` requires the slug to already exist in Home.md → the multi-select flow must `append_entry` BEFORE calling `claim`. Order matters.
- `.active` junction in in-place mode: when `mill-claim` runs and an `.active` junction already exists from a prior in-place claim, the helper `recreate_active_junction` must remove + recreate (not just create — `_junction.create` raises on existing). Consider extending `_junction` with a `replace()` helper, or delete-then-create explicitly.
- mill-merge / mill-abandon detection: `<container>/worktrees/<slug>/` may not exist for in-place tasks. Use `Path.exists()` as the discriminator alongside the branch+cwd match. A user could have a stale worktree dir from a previous spawn that was abandoned without cleanup — handle that case: if BOTH conditions match (in-place branch+cwd) AND a stale worktree dir exists, ask the user (numbered prompt).
- v1 wrappers: the cache path `~/.claude/plugins/cache/millhouse/mill/<version>/scripts/` works only when the plugin is installed via the marketplace. For dev work the user runs `update-plugins.ps1` to keep it fresh. Document in a comment in the wrapper template.
- `_vscode.write_settings` currently takes three positional args: `(color_hex: str, window_title: str, target: Path)`. Refactor signature: keep backward-compatible by accepting either an explicit `window_title` OR a `(short_name, slug=None)` pair, while leaving `target` unchanged. Single-keyword form preferred internally.
- `repo.short_name` default derivation `<REPO>[:2].upper()` for `millhouse` is `MI`, not `MH`. The user wants `MH`. Default IS only the fallback when `short_name:` is absent — the seed template includes `repo.short_name: MH` for this wiki when mill-setup writes it. For external repos the user overrides in their wiki/config.yaml.
- The HTML comment removal is purely cosmetic in the template, but removing it from the live wiki Home.md MUST go through `_wiki.write_commit_push` (per A4) — not raw Edit.
- The `mill-worktree.py` v1 entrypoint had a `remove()` function callable separately. Port both subcommands (`create` / `remove`) with an argparse subparser; mill-spawn calls `_worktree.create` directly, but a standalone CLI is convenient for ad-hoc worktree work.

## Constraints

- Plugin scripts always reference `${CLAUDE_PLUGIN_ROOT}` — never source-tree paths (CLAUDE.md "Plugin scripts reference `${CLAUDE_PLUGIN_ROOT}`").
- Wiki writes always go through `_wiki.write_commit_push` (this task codifies the rule in `mill:workflow`).
- Junctions are convenience only; resolution always via `_paths` helpers (CLAUDE.md "Path invariants").
- `.scratch/` is the ONLY place for ephemeral files; never `/tmp/` or `$env:TEMP` (mill:conversation).
- Cross-platform: Windows-first but no PowerShell-only paths in Python; bash/Unix shell rules for any shell snippet (mill:cli).
- LOC targets soft per stored memory: readability wins over per-file size hints.
- `mill:conversation` defer-to-spec: the proposal-spawn-inplace.md wiki file's open questions are answered authoritatively here in `discussion.md`; mill-plan / mill-go should not re-derive them from the proposal file.

## Testing

### Unit tests (`python plugins/mill/unit_tests/run-all.py`)

- `test-spawn-core.py` — `pick_task_single_or_multi` (single, multi, fast-path, empty); `claim_in_wiki` (in-memory wiki + mocked `_subprocess_util.run`); `multi_select_groom_then_claim` (3-into-1 in-memory transaction).
- `test-mill-claim.py` — branch creation in tempdir; assert `_active.write` called with correct branch; assert no worktree path created; dirty-tree prompt branches (option 1 stash, option 2 carry, option 3 abort).
- `test-mill-spawn.py` — adapt existing tests to the refactored shape; assert delegation to `_spawn_core`.
- `test-tasks-md.py` — extend with `append_entry` cases (with proposal, without proposal, into empty Home.md, into Home.md with trailing newline). Plus `set_phase(slug, None)` on multiple entries.
- `test-gitignore-phase.py` — marker-block append (no markers present); idempotent rewrite (markers present); preserve outside-marker user entries; hardlink-entry migration into marker block.
- `test-shortcut-wrapper-template.py` — render template for each module name; verify path resolution logic; verify exit code propagation.
- `test-vscode-title.py` — `_vscode.write_settings` with `(short_name, slug=None)` produces `"MH"`; with `(short_name, slug="foo")` produces `"MH: foo"`; backward-compat with explicit `window_title=` still works.
- `test-mill-merge-inplace.py` — detection logic: branch matches + worktree dir absent → in-place; branch matches + worktree dir present → ask user.
- `test-mill-fetch-issues.py` — CLI thin wrapper over mocked `_gh_issues.fetch`; correct exit codes; JSON output to stdout.

### TDD candidates

- `_spawn_core.multi_select_groom_then_claim` — pure function on text + helpers; full unit coverage before integration.
- gitignore marker-block parser + rewriter — pure string manipulation; TDD-natural.
- `_tasks_md.append_entry` — pure string in/out.
- `_vscode` title-format generalisation — pure render function.

### Integration tests (`plugins/mill/integration_tests/`)

- `test-mill-claim-integration.py` — real git in `.scratch/test-claim-<id>/`, real wiki sibling: claim a task in cwd; verify branch checked out + active marker + status.md + sidebar all written + parent branch correct.
- `test-mill-spawn-multiselect-integration.py` — pick 3 tasks; accept default merged title+slug; assert one new entry in Home.md, three entries removed, sidebar regen reflects merge, worktree spawned at the merged slug.
- `test-mill-merge-inplace-integration.py` — mill-merge from in-place worktree (cwd == hub); squash back; assert no `git worktree remove` invoked; branch deleted.
- `test-mill-setup-shortcuts-integration.py` — fresh `.scratch/test-setup-<id>/` clone; run mill-setup; assert all wrappers present in `.millhouse/`; invoke one wrapper end-to-end.
- `test-mill-setup-gitignore-integration.py` — fresh clone; run mill-setup twice; assert marker block stable; manual edit between markers IS overwritten on second run; manual edit OUTSIDE markers IS preserved.

### Manual smoke tests

- `/mill-claim` from this hub on a fresh slug: pick → branch checked out → status.md + active.slug.md written.
- `/mill-groom` against a wiki with 5+ entries: all listed numbered; action-by-number works for each verb; proposal+approve writes one commit.
- `/mill-ghissues-to-tasks` end-to-end with at least one open issue: numbered prompt; new-task path closes issue with comment.
- VS Code title check: open the hub workspace → title shows `"MH"`. Spawn a worktree for slug `foo` → title shows `"MH: foo"`. mill-claim into the hub for slug `bar` → hub title flips to `"MH: bar"`.

## Q&A log

- **Q:** Remove Home.md HTML comment from template, wiki, or both? **A:** Both (A1=3).
- **Q:** Fix mill-setup PYTHONPATH? **A:** Use `${env:CLAUDE_PLUGIN_ROOT}/scripts` (A2=1).
- **Q:** Gitignore phase shape? **A:** Marker-bracketed block, idempotent rewrite (A3=1).
- **Q:** Wiki-mutation rule wording? **A:** Table row + paragraph (A4=1).
- **Q:** Numbered-list mandate? **A:** Add paragraph in `mill:conversation` AND patch existing skills (A7+/A9). User explicitly: "virket jo som en god ide".
- **Q:** Flag vs script for in-place mode? **A:** New `mill-claim` script with shared `_spawn_core` to avoid duplication (B1; user: "DETTE bør du derfor lage slik at det er gjort smart: jeg vil ikke ha samme kode i to skills").
- **Q:** Uncommitted-changes policy in mill-claim? **A:** Numbered prompt (B2; user: "CC SPØR om hva den skal gjøre. HUSK NUMMERERT liste"): `1) Stash+restore  2) Carry  3) Abort`.
- **Q:** Per-worktree side effects in in-place mode? **A:** Skip VS Code colour bump if same folder; recreate `.active` junction; leave `.millhouse/wiki` alone (B3; user: "IKKE sett ny farge i VS Code hvis det er samme mappe").
- **Q:** Branch prefix in in-place? **A:** Same as mill-spawn (B5=1).
- **Q:** mill-merge / mill-abandon for in-place? **A:** Detect via `_active` + branch+cwd match; skip `git worktree remove`; `git branch -d/-D` instead (B4).
- **Q:** Multi-select for spawn/claim? **A:** When N>1 selected, LLM proposes merged title+slug; user edits; source N folded into the new entry; standard claim+spawn/claim follows (A7; user: "kunne velge FLERE … groome de nevnte sammen til en ny task").
- **Q:** Which v1 entrypoints to port? **A:** All five (mill-color, mill-terminal, mill-vscode, mill-worktree, mill-fetch-issues). User confirmed terminal+vscode as post-spawn quick-access; mill-worktree for proper parent-branch tracking.
- **Q:** mill-groom redesign shape? **A:** List ALL tasks numbered, pick by number, action by number, accumulate, `done` writes proposal+approve (A8; user: "list opp ALLE tasks som er der fra før — nummerert, og jeg kan referere til dem med nummer").
- **Q:** Drop candidate-flagging in mill-groom? **A:** Drop the up-front pass; instead the action menu's "Recommended" tag uses the brevity thresholds.
- **Q:** mill-groom: keep proposal-extraction + Home.md auto-link? **A:** Yes (user: "Noe den Groom også skal gjøre, er å lage 'proposal' docs. Og automatisk linke til den fra 'home.md'") — this matches existing v2 behaviour; preserved.
- **Q:** Repo short name for VS Code title? **A:** New `repo.short_name` config key in wiki/config.yaml; this wiki's value is `MH`; format `"<short>: <slug>"` for tasks, `"<short>"` for hub (A10; user: "kortnavn 'MH', og da blir tittelen 'MH: <short slug for task>'").
- **Q:** Wrappers excluded? **A:** `mill-skills-index` (rare manual), `mill-review-*` (orchestration only), `mill-merge` (slash command only).
- **Q:** Bootstrap path for THIS task itself? **A:** "Fake spawn" treated as in-place mill-claim on `small_enchancements`; mill-merge will see in-place at task end; proposal-spawn-inplace.md is superseded by this discussion (A12).
- **Q:** Slug-file convention mismatch (review subsystem can't find `active.slug.md`)? **A:** In scope. Rewrite `_review_common.find_active_slug` / `load_task_title` to delegate to `_active` against `active.slug.md`; drop the legacy `.<slug>.slug.md` lookup (A13). Surfaced when mill-review-discussion couldn't find the slug for THIS task — workaround was to write a one-shot legacy file at `.millhouse/.mill-polish.slug.md`.
