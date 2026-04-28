# Container-restructure — background

Layout overhaul for mill-managed projects. Drives the design discussions from 2026-04-27/28 — symmetric worktree placement, portal-based cross-worktree visibility, and moving ephemeral working state (reviews/discussion.md/plan/) OUT of the wiki and ONTO the task branch.

## Why

The current container layout has accumulated asymmetries and design tensions:

1. **`hub/` vs `worktrees/<slug>/`** — main worktree sits at one level, secondary worktrees at another. Asymmetric. Hub is technically also a git worktree but is treated specially because that's where plugins/scripts/CLAUDE.md live.
2. **All task working state in wiki** — `wiki/active/<slug>/{status.md,reviews/,plan/,discussion.md}` accumulates per task, drives wiki commit noise (40+ commits per task), and forces history-rewrite gymnastics if we ever want to clean it up.
3. **No clean cross-worktree visibility mechanism** — today it works because everything is in wiki, but if we move ephemeral state to task branches, we need a different mechanism (and one that doesn't require fetch/checkout-dance).
4. **VS Code window naming ambiguity** — every project's main worktree would show as "main" in VS Code if we naively normalize the layout. Need a naming convention that distinguishes which-project-am-I-in.
5. **Hub-form detection (`repo_root.name == "hub"`)** is brittle — relies on a literal directory name. If user renames `hub/` for any reason, mill breaks.

## Goal

A single coherent layout where every worktree is treated symmetrically, working state lives on the task branch (recoverable via git history), and the wiki holds only the slim task-index (`tasks.md` + `proposal-*.md`).

## Target layout

```
c:/Code/millhouse/                ← container, named after the repo
  wts/                            ← all worktrees (short for "worktrees")
    millhouse/                    ← main worktree, named after repo (never renamed)
    bug-X/                        ← task worktrees, named after slug
    bug-Y/
  wiki/                           ← wiki clone (status quo location)
  codeguide/                      ← codeguide clone (status quo)
  portals/                        ← junctions to all task worktrees
    millhouse -> ../wts/millhouse
    bug-X -> ../wts/bug-X
    bug-Y -> ../wts/bug-Y
```

Inside each worktree:

```
c:/Code/millhouse/wts/bug-X/
  plugins/                        ← (only meaningful in main worktree)
  ... (rest of repo files)
  .millhouse/
    active.slug.md
    config.local.yaml
  .others -> ../../portals/       ← single junction to portals dir
  reviews/                        ← per-task working state, on the branch
  discussion.md
  plan/
  status.md
```

## Why this layout

- **Symmetric:** every worktree is in `wts/`, including the main one. No more "hub is special place" — only "hub is the worktree named after the repo".
- **Identifiable in VS Code:** main worktree window title is `millhouse`, task windows are `bug-X`, `bug-Y`. Different repos have different main names (`other-project`, `norce-stuff`, etc.) so no collision.
- **Single portal entry point per worktree:** `.others/` resolves to `portals/`. From any worktree, `.others/<slug>/` reaches any other worktree. mill-terminal et al. read state via this single junction without needing wiki.
- **Working state on task branch:** `reviews/`, `discussion.md`, `plan/`, `status.md` are tracked on the task's git branch. Other worktrees see them via portal-junction (when checked out locally on the same machine). At mill-merge, the cleanup step (`git rm -r reviews/ discussion.md plan/ status.md`) removes them before squash-merge — parent stays clean. History is preserved in the task branch's commits (kept or tagged).

## Scope — batch sketch

### Batch 1: `wts/` directory + main-worktree rename

- mill-setup creates `<container>/wts/` and moves the existing main worktree into `<container>/wts/<repo-name>/` via `git worktree move`
- Hub-form detection updated: `is_hub_form(repo_root)` becomes "main worktree's directory name equals the repo's short-name OR the bare repo's owning container's name", using `git rev-parse --is-inside-main-worktree` or equivalent (researched in plan-task)
- Existing scripts that hardcode `repo_root.name == "hub"` updated to use the new helper
- Migration script for existing single-developer setup (just one user today): one-shot move of `hub/` → `wts/<repo-name>/`

### Batch 2: `portals/` directory + per-worktree `.others` junction

- mill-spawn adds an entry: junction `<container>/portals/<slug>` → `<container>/wts/<slug>` after creating the worktree
- mill-cleanup removes the entry
- Per-worktree `.others` junction created by mill-spawn (and main worktree gets one too via mill-setup): `.others` → `<container>/portals/`
- mill-status / mill-list / mill-terminal updated to enumerate `<container>/portals/` instead of (or in addition to) `wiki/active/`

### Batch 3: move working state out of wiki, onto task branch

- mill-spawn no longer creates `wiki/active/<slug>/`; instead writes `status.md` + `discussion.md` to the task worktree
- `_paths.resolve_active_dir` (or equivalent) returns the worktree path, not a wiki path
- mill-go writes review files into `<worktree>/reviews/<batch>/r<N>.md`
- mill-merge adds a cleanup commit (`git rm -r reviews/ discussion.md plan/ status.md`) on the task branch BEFORE the squash-merge — parent gets only code changes
- Wiki `active/` directory becomes empty / deprecated; remove it from `wiki/config.yaml` junctions block

### Batch 4: cross-worktree consumers updated

- mill-terminal, mill-status, mill-list adjusted to read state via `.others/<slug>/status.md` (or directly from `<container>/wts/<slug>/status.md`)
- mill-resume reads from task branch's tip rather than wiki
- mill-self-report similarly

### Batch 5: documentation + migration tooling

- CLAUDE.md updated with the new layout
- mill-setup phase 8 (verify) updated to check for `wts/`, `portals/`, and the renamed main worktree
- One-shot `mill-migrate-layout.py` script for existing clones (likely tiny — handles the `hub/` → `wts/<repo>/` move and creates `portals/`)
- Update mill-vscode picker to enumerate `wts/` rather than `worktrees/`

## Tradeoffs

**Pro:**
- Symmetric mental model (all worktrees in `wts/`)
- Wiki stays small forever (just `tasks.md` + `proposal-*.md` + `_Sidebar.md` + `config.yaml`)
- Per-task git history preserves all work on the branch (review/discussion/plan recoverable via `git log` even after squash-merge)
- mill-terminal works without needing to clone wiki on every machine
- Portal junctions give live cross-worktree visibility on a single machine

**Con:**
- Cross-MACHINE visibility lost — to see what worktree-X did from another machine, you must `git fetch` and check the branch. Wiki no longer has the live state.
- Path depth increases by 1 for the main worktree (`<container>/wts/<repo>/plugins/...` vs `<container>/hub/plugins/...`). Can mitigate by adding a `<container>/<repo>` junction → `<container>/wts/<repo>`, but adds a bit of layout complexity.
- One-shot migration required for existing setup (just user's own clone today; minimal real impact)
- mill-resume / mill-status / mill-self-report all need updating — touches several scripts
- Several decisions still open (see below)

## Open decisions

- `wts/` vs `worktrees/` — chose `wts/` (2026-04-28 user feedback) for shorter central path. Confirm during plan-task.
- After squash-merge, should the task branch be deleted, kept, or tagged? `archive/<slug>` tag at branch tip + branch deletion is one option (cheap, persistent, recoverable via `git checkout archive/<slug>`).
- Cross-machine workflow: explicit `mill-checkpoint` to push the task branch (and wiki state-transitions) before machine switch? Or fold into mill-merge / mill-self-report?
- Codeguide layout — leave as `<container>/codeguide/` (sibling of `wts/`), or move under `wts/` as a long-lived branch worktree of the codeguide repo? (Likely keep separate — codeguide has its own repo lifecycle.)
- Naming inside `wts/`: the main worktree gets the repo name (`millhouse/`); task worktrees get the slug (`bug-X/`). What if a slug accidentally matches the repo name? Forbid the repo's short-name as a slug at mill-add time.
- `portals/<slug>` junction naming: same as the slug. Same collision concern handled the same way.

## Related

- `wiki-enhance` (separate task) — narrower wiki-only changes (config cleanup, .md-suffix on links, bugs/enhancements split, push cadence). Lands independently; no blocking dependency in either direction.
- `mill-autofix-bugs` (downstream) — autonomous bug-runner. Consumes the bugs/enhancements split from wiki-enhance Batch 2; doesn't otherwise depend on container-restructure.
- 2026-04-27 GH-Wiki dedicated-repo discussion — explored as Batch 0 of the previous wiki-enhance draft, then dropped because the leaner wiki (after container-restructure moves working state out) makes a dedicated repo unnecessary.
