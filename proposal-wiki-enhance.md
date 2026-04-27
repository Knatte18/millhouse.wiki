# Wiki-enhance — background

Consolidates wiki-organization concerns into one task. Touches both the **storage backend** (move from GH Wiki to a dedicated standard repo) and the **structural conventions** (subdirs, sections, commit cadence).

## Why

Five concerns accumulated:

1. Dead config keys + proposal-link `.md`-suffix (was task: `wiki-config-cleanup`)
2. Wiki path is too deep to navigate (`.millhouse/wiki/Home.md`); tasks.md hardlink breaks relative proposal links
3. Bugs and enhancements share Home.md but have different work shapes (was task: `split-bugs-tasks-lists`)
4. mill-go produces 40+ wiki commits per task (was task: `wiki-commit-noise`)
5. **NEW (2026-04-27 discussion):** GH Wiki forces all proposals to live flat at the wiki root because subdir rendering is unreliable. With 16+ proposal files, the wiki root is cluttered. A dedicated standard git repo would give us full directory hierarchy support — the codeguide plugin already supports this exact pattern (`<repo>.codeguide` as a sibling repo, with `--from-url` setup).

The five concerns reinforce each other. Migrating off GH Wiki simplifies #5 directly, and unblocks the cleaner directory layout that makes #1-#4 land in a clean tree.

## Scope — 5 batches

### Batch 0: support dedicated wiki repo (instead of GH Wiki convention)

Add `wiki.url:` config-override that lets the wiki sibling-repo be any URL, not just `<origin>.wiki.git`. The codeguide plugin already has this pattern (`--from-url`); we mirror it for wiki.

- `mill-setup` Phase 1: read `wiki.url` from `.millhouse/config.local.yaml` if present, else fall back to `<origin>.wiki.git` derivation. Same pattern as codeguide's `--from-url`.
- `mill-setup` first-run: accept a `--from-url <url>` flag for bootstrapping a fresh clone with a non-GH-Wiki repo.
- `mill-setup` first-run: optional `--create-wiki-repo` flag that runs `gh repo create <owner>/<repo>-tasks --private|--public --source <local-wiki-template>` to bootstrap the dedicated repo. Visibility defaults to matching the parent repo.
- For millhouse itself: migrate from GH Wiki to `Knatte18/millhouse-tasks` (public, matches parent visibility). One-shot migration script that copies wiki content into the new repo and rewires `.millhouse/config.local.yaml`.
- For other projects (incl. private): operator runs `mill-setup --from-url <url>` after creating the dedicated repo with appropriate visibility on GitHub.
- All other mill scripts continue to work unchanged — they use `_paths.resolve_wiki_path` which is already URL-agnostic.

**Why this comes first:** Batches 2 and 3 below assume subdir support. With dedicated repo, subdirs work; with GH Wiki, they don't. Batch 0 unlocks the rest.

### Batch 1: wiki/config.yaml cleanup + proposal-link .md suffix

From task `wiki-config-cleanup` (folds GitHub issues #12, #13).

- Remove `pipeline.builder` (dead config — no script reads it; verified by `grep -rn`)
- Consolidate `implementers.code` and `pipeline.implementer` into a single key (over-engineered for the single-role state today)
- Update `mill-add.py` line ~86: `slug_line = f"[[{slug}]](proposals/{slug}.md)"` (NEW path under proposals/, with `.md` suffix)
- Update `_sidebar.py` line ~100: `lines.append(f"- [{task['title']}](proposals/{task['slug']}.md)")` (same)
- Migrate existing Home.md links — regex-replace `(proposal-<slug>)` → `(proposals/<slug>.md)`
- Sidebar regenerates via `_sidebar.regenerate`

### Batch 2: dedicated repo layout + `.wiki/` junction

With Batch 0 in place (subdir support), reorganize the wiki repo into a clean hierarchy:

```
<wiki-repo>/
  Home.md
  _Sidebar.md
  config.yaml
  proposals/
    cluster-reviewer.md       (was proposal-cluster-reviewer.md at root)
    yaml-colon-quoting.md
    ...
  active/
    <slug>/
      status.md
      reviews/
  done/
    <slug>/                   (added by Layer 2 of Batch 4 if/when implemented)
```

Subdir rationale:
- `proposals/` — long-form background, browsed by humans
- `active/<slug>/` — current task working state, written by mill-spawn/mill-go
- `done/<slug>/` — archived task summaries (deferred to Batch 4 Layer 2)
- Top-level: only `Home.md`, `_Sidebar.md`, `config.yaml` — three files, easy to scan

Implementation:
- `.wiki/` junction at hub root (replaces `.millhouse/wiki/` for short-path navigation, OR keep both — `.wiki` for human use, `.millhouse/wiki` as legacy alias for any script that hardcodes the deep path during transition)
- Drop `tasks.md` hardlink entirely (rendered redundant)
- Update `mill-setup` Phase 4 (junction creation) to add the `.wiki/` junction
- Update `mill-setup` Phase 4.5 (hardlinks) to skip `tasks.md`
- Update `wiki/config.yaml` `junctions:` block default: `.wiki: <WIKI_PATH>`, remove `tasks.md` from `hardlinks:`
- Migration script (one-shot, runs as part of Batch 0's GH-Wiki → dedicated-repo move): `mv proposal-*.md proposals/` and rename to drop the `proposal-` prefix; keep `active/<slug>/` structure as-is.
- Update mill-spawn / mill-claim / mill-merge / mill-cleanup / `_paths.resolve_active_dir` (or equivalent) for the proposals path change.

**`active/` stays:** dropping it (Sub-batch 2b in earlier draft) gets cleaner with subdir support — `active/` separates working state from long-form proposals. Keeping it makes `done/<slug>/` symmetric later.

### Batch 3: bugs/enhancements split + auto-classification

From task `split-bugs-tasks-lists`.

- Make the existing `## Bugs` / `## Enhancements` section split in Home.md a permanent contract (added 2026-04-27 as ad-hoc grouping)
- Update `_sidebar.py` to render two sections matching the Home.md structure
- Update `mill-add.py` to take a `--bug` flag (default: enhancement) that places the new task under the correct section
- Update `mill-ghissues-to-tasks` to auto-classify incoming GitHub issues by label (`label:bug` → bugs section; everything else → enhancements). Heuristic-only — user can move manually if wrong
- `_tasks_md` parser already tolerates non-task `##` headings (verified during 2026-04-27 regroup) — no changes needed there
- Document the section contract in `_tasks_md` module docstring

This unblocks the `mill-autofix-bugs` task (already on backlog) — autofix needs to filter for bugs only and the section split is the obvious data model.

### Batch 4: commit cadence — per-batch + per-task collapsing

From task `wiki-commit-noise` (folds GitHub issue #34).

**Constraint discovered 2026-04-27:** Alt B (split wiki vs ephemeral storage) is not feasible. Cross-worktree visibility is load-bearing — `mill-terminal.py` and similar tools rely on reading `wiki/active/<slug>/status.md` from one worktree to track another worktree's progress. Moving working state to per-branch storage breaks this.

So scope reduces to **Alt A only**, with two layers:

#### Layer 1: per-batch squash during mill-go

- mill-go commits locally after every state transition (running, reviewing rN, fixing rN — crash-resilience preserved on disk)
- mill-go pushes the wiki ONLY at batch-completion (state=`approved`), bundling all batch commits + review files into one push
- Result: remote wiki history becomes one meaningful entry per approved batch instead of 40+

#### Layer 2: per-task append-only `done/<slug>/`

The wiki is a shared single-branch repo with concurrent commits from different worktrees — squashing past history (collapse `active/<slug>/` commits into one) requires `git filter-repo` + force-push, which is unsafe with concurrent writers.

Honest alternative — append-only "done log":

- At mill-merge time: write a single new commit that adds `done/<slug>/<task-final.md>` (summary of status.md final state, plan overview, list of merged commits) and deletes `active/<slug>/`. The deletion commit IS the canonical per-task entry.
- The chatty `active/<slug>/` history stays in git but is no longer load-bearing — readers consult `done/<slug>/` for the per-task record. Wiki history grows linearly but `done/` browsing is clean.
- No history rewrite, no force-push, no concurrency hazard.

#### Open design question (multi-machine sync, from issue #34)

Local squash before push creates a problem on multi-machine setups if the remote already has some local commits. Three options:

1. Never push mid-batch — local commits only until `approved`. Simple, but mid-batch crash on machine B can't resume from remote.
2. Push squashed with `--force-with-lease` — safe under builder-lock single-machine assumption.
3. Explicit `mill-checkpoint` command for cross-machine sync — user calls before switching machines.

Recommend option 3 (explicit checkpoint). Pairs well with builder lock: only one machine runs mill-go at a time, so checkpoint is always called from the lock-holding machine.

## Reading affordances (with dedicated repo)

- **GitHub web UI:** `github.com/<owner>/<wiki-repo>` shows file tree + markdown rendering. Subdirs and relative links work. Browse `proposals/`, `active/<slug>/`, `done/<slug>/` like any standard repo.
- **`.wiki/` junction in VS Code:** local clone, full IDE navigation, click-to-navigate links, edit-in-place. Best for deep work.
- **Multi-root VS Code workspace:** mill-setup can generate a `.code-workspace` file that includes BOTH hub AND wiki as root folders — one window, both trees in sidebar.
- **mill CLI:** `mill-list`, `mill-status`, `mill-vscode` etc. continue to work — they use `_paths.resolve_wiki_path` which is path-agnostic.

## Visibility (public vs private wiki repo)

Match the parent repo's visibility:

- millhouse is public → `Knatte18/millhouse-tasks` is public. Consistent, no surprises, task discussions are continuations of already-open code.
- For private parent repos (e.g. NORCE codebase) → corresponding `<repo>-tasks` repo is private. Operator creates with `gh repo create --private` before running `mill-setup --from-url`.

mill-setup can ask at first-run, OR default to matching parent visibility via `gh repo view --json visibility` (and the user overrides with `--public`/`--private` flags).

**Caveat for any public wiki repo:** task discussions sometimes contain self-observations and half-baked design ideas. Verify no proposal includes PAT fragments, internal-team references, or other leakage before pushing. (Same risk applies to GH Wiki today — this isn't a new exposure.)

## Dependencies / open questions

- Batch 0 is a prerequisite for Batches 1-4 (subdir support unlocks the rest).
- Migration of in-flight `active/<slug>/` tasks: needs a one-shot move script OR a clean cutoff (complete/abandon all in-flight before running wiki-enhance).
- Slug-namespace: with proposals/ subdir, slug-collision concerns disappear (no more clash with `Home`/`_Sidebar`/etc. at root).
- Should the dedicated wiki repo also have a README pointing to Home.md? Probably yes — first-time visitors landing on `github.com/.../millhouse-tasks` need an entry point.
- Should mill-setup auto-create the dedicated repo via `gh repo create`, or require manual creation first? Manual is safer (operator confirms visibility); auto is more convenient. Likely a `--create-wiki-repo` flag.

## Related

- Codeguide plugin's sibling-mode (`done-00-codeguide-sibling-mode.md`) — exact same pattern, already shipped. wiki-enhance Batch 0 mirrors it.
- Memory `feedback_skill_first_not_script.md` (background on script-vs-skill confusion in mill repo)
- Existing `mill-autofix-bugs` task (downstream consumer of bugs/enhancements split in Batch 3)
- 2026-04-27 ad-hoc Home.md regroup that created the current `## Bugs` / `## Enhancements` sections

---

## Original GitHub issues (verbatim)

### Issue #12 — wiki/config.yaml has redundant implementer config: implementers.code AND pipeline.implementer

**Labels:** enhancement

`wiki/config.yaml` has TWO keys controlling which implementer module is used:

```yaml
implementers:
  code: sonnet               # the "default" implementer for the "code" role

pipeline:
  builder: sonnet
  implementer: null          # if set, OVERRIDES implementers.code; null = inherit
```

This is over-engineered for current usage:

1. `implementers:` is a top-level block presumably designed for multiple implementer roles (e.g. `code`, `test`, `refactor`). But only ONE role exists today (`code`), so the block is effectively a single key-value pair behind an extra layer of indirection.
2. `pipeline.implementer` is an "override" for `implementers.code`. With one role, the override is the same as the value — there's no meaningful indirection happening, just two places to remember to look at.
3. New contributors look at this and ask "why two keys?" — confusion penalty without functional benefit.

### Issue #13 — wiki/config.yaml: pipeline.builder is dead — builder is the session running mill-go, not config

**Labels:** bug

`wiki/config.yaml` has:

```yaml
pipeline:
  builder: sonnet
  ...
```

With the in-line comment:

> builder — module name that orchestrates batches. Legit values today: sonnet | opus — picked by the builder role in mill-go SKILL.md.

But this key is conceptually broken AND practically dead:

**Conceptually:** the "builder" is the agent session that executes `/mill-go`. Whatever model Claude Code is running in that session IS the builder. The wiki config cannot downgrade or upgrade the agent's model — it has no spawn-mechanism for a different builder.

**Practically:** `grep -rn "pipeline.builder|cfg.*builder" plugins/mill/scripts plugins/mill/skills` returns ZERO matches. No script or skill reads `pipeline.builder`. The value `sonnet` sits there inert.

### Issue #34 — wiki: reduce commit noise — push only at batch-completion, not every state transition

**Labels:** enhancement

mill-go commits and pushes the wiki after every state transition: `running`, `reviewing r1`, `fixing r1`, `reviewing r2`, `approved`. A single 9-batch task produces 40+ wiki commits. Review files are written to disk but not committed at all (separate issue). The result: remote wiki history is unreadable, and untracked review files are invisible to other machines.

**Proposed model:**

- Commit locally after every state transition (crash-resilience preserved on disk)
- Push only at batch-completion (state=`approved`), bundling all local batch commits + review files into the push

#### Comment from Knatte18

Alternative design: split wiki vs ephemeral storage. The wiki repo's original purpose was cross-branch task visibility — all branches see all tasks. But review files, discussion drafts, and status micro-transitions are ephemeral working data that no other branch needs.

Proposed split:
- Wiki repo — shared task state only
- Hub repo (or dedicated path) — ephemeral session data

**Why this is now ruled out (2026-04-27):** mill-terminal.py and similar tools read `wiki/active/<slug>/status.md` from one worktree to track another worktree's progress. Moving working state to per-branch storage breaks cross-worktree visibility. Constraint discovered during the wiki-enhance consolidation discussion.
