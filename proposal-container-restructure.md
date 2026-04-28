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
- Folded #53 (mill-setup cwd vs git toplevel) and #54 (gitignore /-anchored entries in wrong file) — see below. Both are mill-setup hub-detection / hub-relative bugs surfaced by a downstream consumer (NORCE-DrillingAndWells/Models) where hub is a subfolder of an existing repo, not a standalone clone. Container-restructure is rewriting hub-form detection anyway (point 5 in Why above), so these belong here.

---

## Folded: #53 — mill-setup must operate relative to cwd, not git rev-parse --show-toplevel

**Labels:** bug
**Filed:** 2026-04-28T08:22:14Z
**Source repo:** NORCE-DrillingAndWells/Models — downstream consumer of mill plugins, hub-as-subfolder-of-repo

### What this issue says

mill-setup must operate relative to cwd, not `git rev-parse --show-toplevel`.

Context: user ran `/mill-setup` from a subfolder cwd (`<repo>/src/csharp/NORCE.Models`). The skill's Phase 3.5 derives `<HUB_PATH>` via `git rev-parse --show-toplevel`, which resolved to the repo root and not the cwd. As a result:

- The wiki was cloned as a sibling of the repo root
- `.millhouse/` directory and shortcut wrappers were created at the repo root
- `tasks.md` hardlink was created at the repo root
- `.vscode/settings.json` and the `.gitignore` mill-managed block were written at the repo root
- None of these landed in the cwd the user was working from

Expected behaviour: when mill-setup is invoked from a subfolder, ALL setup output (junctions, hardlinks, `.millhouse/`, `.vscode/`, `.gitignore` block, wiki sibling location) should be relative to cwd, not the git toplevel. The cwd is the user's effective hub for that session.

This also means `_sibling.py wiki <path>` should be passed cwd rather than the git toplevel — otherwise the wiki ends up beside the repo root instead of beside the user's working directory.

Workaround applied: ran the skill once at repo root, then manually created `.millhouse/wiki` junction in cwd. The pre-existing tracked `tasks.md` in the cwd subfolder also blocks the hardlink phase from running there safely — the skill should at minimum detect that conflict and prompt rather than silently fail or clobber.

### Why this fits container-restructure

Container-restructure is already rewriting hub-form detection (point 5 in Why) because `repo_root.name == "hub"` is brittle. #53 is a related symptom of the same underlying problem: the hub is wherever-the-user-is, not wherever-the-git-toplevel-is. The two fixes are in the same code area (mill-setup phase 3 / hub detection) and should land together.

The new hub-form detection (per container-restructure design) is "main worktree's directory name equals the repo's short-name OR cwd" — which #53 directly informs. Cwd-as-hub is a legitimate use case for downstream consumers where the mill plugins are installed but the project isn't a standalone mill clone.

---

## Folded: #54 — mill-managed .gitignore block places /-anchored entries in the wrong .gitignore

**Labels:** bug
**Filed:** 2026-04-28T08:28:07Z
**Related:** #53
**Source repo:** NORCE-DrillingAndWells/Models — same downstream consumer

### What this issue says

The mill-managed marker block in `_gitignore.py` always writes its full entry list to a single `.gitignore`. Two of those entries are root-anchored:

- `/.active`
- `/tasks.md` (and any other hardlink from `wiki/config.yaml`, prefixed with `/`)

Root-anchored patterns only ignore files in the same directory as the `.gitignore` they appear in. So when the actual `.active` junction or `tasks.md` hardlink lives at a different location than the `.gitignore`, the entries silently do nothing.

This bites hard in combination with #53:

1. mill-setup writes `.gitignore` at the git toplevel with `/tasks.md` and `/.active`.
2. The user's effective hub is a subfolder, so the actual `tasks.md` hardlink and `.active` junction belong in that subfolder.
3. The toplevel `.gitignore` entries do nothing for the subfolder paths.
4. If a tracked `tasks.md` already exists at the subfolder (as in the NORCE project — a hand-written task list), the hardlink either gets tracked or shows as a modification, depending on prior state.

### Expected behaviour

The mill-managed block should split itself across two locations — or at minimum, the root-anchored entries should land in the same `.gitignore` as the files they describe:

- Glob entries (`**/.millhouse/`, `**/.scratch/`, `**/worktrees/`) → repo-root `.gitignore` (they apply globally).
- Anchored entries (`/.active`, `/tasks.md`, every hardlink) → the `.gitignore` co-located with the actual files (the hub directory, which under #53's fix would be cwd).

`upsert` would then need a target-directory parameter and would maintain a separate marker block per location — or, equivalently, accept a list of `(path, entries)` tuples.

### Workaround applied

Manually:

1. Removed `/.active` and `/tasks.md` from the repo-root mill-managed block.
2. Created a second `.gitignore` at the cwd subfolder with its own mill-managed block containing only `/.active` and `/tasks.md`.
3. Staged the pre-existing tracked `tasks.md` rename so the path is removed from the index, then created the hardlink at the cwd path.

This works but will be wiped the next time `mill-setup` runs — it regenerates the marker block from the hardcoded `STANDARD_ENTRIES` list and the wiki hardlinks.

### Why this fits container-restructure

Same surface area as #53 (mill-setup gitignore + hub-detection). With cwd-as-hub fixed (#53), the gitignore block needs to know there are TWO target directories: repo-root for globs, cwd-hub for anchored entries. Both fixes touch `_gitignore.py` and mill-setup phase 4.5b. Bundle them.

---

## Folded: cwd-vs-toplevel symptoms beyond mill-setup (mill-spawn + mill-vscode)

**Reported:** 2026-04-28 (downstream consumer NORCE-DrillingAndWells/Models, same hub-as-subfolder context as #53/#54)
**Labels:** bug

### What happens

User ran `mill-spawn` from a subfolder cwd in the NORCE repo (where the hub lives in a subfolder of the git toplevel, not at the toplevel itself). Worktree creation succeeded, but the per-worktree setup landed in the WRONG location inside the new worktree:

- `.millhouse/` ended up at the new worktree's git toplevel, not at the cwd-equivalent path inside the worktree
- `.vscode/` same — at toplevel, not cwd-equivalent
- `.active` (junction marking the worktree as a mill-managed task) — same

In addition: `mill-vscode.py` opened VS Code with the worktree's git toplevel as the workspace folder, not the cwd-equivalent path. The user's effective hub inside the new worktree is the cwd-equivalent subfolder, not the toplevel — but mill-vscode opened the wrong directory.

### Root cause — same as #53

Identical pattern to #53: mill operations resolve "the hub" via `git rev-parse --show-toplevel` rather than cwd-equivalent. #53 catches this in mill-setup; this instance catches it in mill-spawn (per-worktree directory placement) and mill-vscode (workspace-folder argument).

The "cwd is the user's effective hub" rule needs to apply EVERYWHERE mill writes hub-relative state, not just in mill-setup. The new hub-form detection (per the container-restructure design) must be the single source of truth, used by every mill script that asks "where is the hub". Audit candidates:

- `mill-spawn` — places `.millhouse/`, `.vscode/`, `.active` inside the new worktree. Needs to derive the cwd-equivalent path inside the worktree (same relative subfolder as in the source hub) and place state there.
- `mill-vscode` — opens VS Code at the workspace root. Should open at the cwd-equivalent subfolder.
- `mill-claim` — same per-worktree setup, in-place flavor.
- `mill-cleanup` — removes `.millhouse/`, `.vscode/`, `.active`. Needs to find them at the cwd-equivalent path.
- `mill-merge`, `mill-merge-in` — read state from `.millhouse/` and `.active`. Needs cwd-equivalent path.
- `mill-status`, `mill-list`, `mill-inspect` — same.
- `mill-terminal` — opens a shell in the worktree. Should cwd into the cwd-equivalent subfolder.

Effectively every mill script that touches per-worktree state needs the same cwd-equivalent helper. Pull it into `_paths.resolve_hub_relative_path(worktree_root, source_hub_relative_path)` or similar — single helper, every caller routes through it.

### Why this fits container-restructure (vs filing as a separate task)

Container-restructure is already the umbrella task for hub-detection rewrite. The original bug-11 scope was layout-overhaul (wts/, portals/, working-state-on-branch); #53/#54 added "mill-setup must respect cwd"; this finding adds "every mill script must respect cwd, not just mill-setup". All three are symptoms of the same root cause — `git rev-parse --show-toplevel` used as a proxy for "the hub" — and the fix is the same single helper applied consistently.

The new effective scope of bug 11 is therefore: **layout overhaul + cwd-as-hub everywhere**. The two are entangled because the layout overhaul itself rewrites how hub detection works (point 5 in Why), and cwd-as-hub is the right rule for the new layout.

### Should this be filed as its own GH issue?

Optional — the symptom is described above and the root cause is shared with #53/#54 which are already filed. Adding a GH issue for tracking is fine; the task itself already covers the fix scope.

---

## Folded: mill-spawn skips hardlinks (worktrees lack tasks.md hardlink)

**Reported:** 2026-04-28
**Labels:** bug

### What happens

User invoked `mill-spawn` to create a new worktree. The worktree was created and got the expected junctions (`.millhouse/wiki`, `.active`, etc), but it did NOT get a `tasks.md` hardlink at its root. The hub gets `tasks.md` (hardlinked to `wiki/Home.md`) via mill-setup Phase 4.5, but mill-spawn never replicates the hardlink for new worktrees.

Verified by code inspection: `mill-spawn.py:197` reads `_wiki.read_junctions(wiki_path)` and creates each junction in the new worktree, but there is no parallel `_wiki.read_hardlinks(wiki_path)` call. Compare with `mill-setup` SKILL.md Phase 4.5, which DOES read both `read_junctions` and `read_hardlinks` and creates entries from both.

`wiki/config.yaml` defines:

```yaml
hardlinks:
  tasks.md: <WIKI_PATH>/Home.md
```

This entry is honoured at the hub but ignored at every worktree.

### Why this matters

`tasks.md` is the file the operator opens to see the backlog. Inside the hub, the workflow is "open tasks.md to find what to work on, then `/mill-spawn` to start one". Inside a worktree, the operator can't see the backlog without going back to the hub or to the wiki — a usability regression that makes worktrees feel less self-contained than they should.

It also breaks symmetry with the cwd-as-hub principle (#53): if every worktree should be a peer of the hub for hub-relative state, every worktree should get the same hardlinks.

### Side bug discovered during investigation

The hub's own `tasks.md` is no longer a hardlink to `wiki/Home.md` — `fsutil hardlink list` returns only the hub path, and inodes (per Cygwin `stat`) differ between hub/tasks.md and wiki/Home.md. Likely cause: filter-repo run + mill-setup idempotency-skip. Phase 4.5 step 1 says "if <link-path> already exists and its inode matches <resolved-target>'s inode: skip". The skip may have triggered on a non-hardlinked existing file, leaving the broken state in place. Worth re-examining the idempotency check during this fix — should it detect "exists but not hardlinked" and remediate, not just skip.

### Suggested fix

In mill-spawn, after `read_junctions(wiki_path)` (line 197 of mill-spawn.py), add a parallel block:

```python
hardlink_templates = _wiki.read_hardlinks(wiki_path)
for link_rel, target_template in hardlink_templates.items():
    target = Path(_junction.resolve_target(target_template, tokens))
    link_path = worktree_path / link_rel
    link_path.hardlink_to(target)
```

(Or factor into a helper `_setup.create_hub_links(worktree_path, wiki_path, tokens)` so mill-setup Phase 4.5 and mill-spawn share the same code path. Reduces drift.)

Same audit applies to `mill-claim` — in-place mode also creates hub-relative state and would hit the same omission. mill-cleanup needs the inverse: remove hardlinks at teardown, not just junctions.

### Why this fits container-restructure

mill-spawn / mill-claim per-worktree setup is already getting overhauled here (the cwd-as-hub fold above). Adding hardlink-creation to the same overhaul costs nothing extra and avoids two passes through the same code. The unified helper that handles cwd-relative path-resolution should also be the single owner of "create hub junctions + hardlinks for this worktree".

### Open question

Should hardlinks be replicated to EVERY worktree, or should worktrees get junctions to the hub's hardlink instead? Tradeoff:

- **Hardlinks per worktree (proposed):** symmetric — every worktree is fully self-contained. Cost: each new worktree creates an extra hardlink (negligible). Tasks.md content stays identical across worktrees because they all hardlink to the same source inode (`wiki/Home.md`).
- **Junction to hub's tasks.md:** smaller diff — worktree just gets a junction to `<hub>/tasks.md`. Cost: indirection, plus the side-bug above (hub's tasks.md isn't currently hardlinked) propagates to worktrees.

Recommend **hardlinks per worktree** — simpler model, matches the symmetry principle of container-restructure (`wts/<repo>/` is just another worktree).
