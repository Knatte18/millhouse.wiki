# Wiki-enhance — background

Consolidates four wiki-organization concerns into one task. All touch wiki structure or wiki-related conventions; doing them together avoids context-switching and keeps the wiki revision in one logical change.

## Why

Four small-to-medium concerns accumulated:

1. Dead config keys + proposal-link `.md`-suffix (was task: `wiki-config-cleanup`)
2. Wiki path is too deep to navigate (`.millhouse/wiki/Home.md`); tasks.md hardlink breaks relative proposal links
3. Bugs and enhancements share Home.md but have different work shapes (was task: `split-bugs-tasks-lists`)
4. mill-go produces 40+ wiki commits per task (was task: `wiki-commit-noise`)

Each is small individually. The wiki structure is the common denominator — touching it once is cheaper than four separate revisions.

## Scope — 4 batches

### Batch 1: wiki/config.yaml cleanup + proposal-link .md suffix

From task `wiki-config-cleanup` (folds GitHub issues #12, #13).

- Remove `pipeline.builder` (dead config — no script reads it; verified by `grep -rn`)
- Consolidate `implementers.code` and `pipeline.implementer` into a single key (over-engineered for the single-role state today)
- Update `mill-add.py` line ~86: `slug_line = f"[[{slug}]](proposal-{slug}.md)"` (add `.md` suffix)
- Update `_sidebar.py` line ~100: `lines.append(f"- [{task['title']}](proposal-{task['slug']}.md)")` (same)
- Migrate existing Home.md links — regex-replace `(proposal-<slug>)` → `(proposal-<slug>.md)`
- Sidebar regenerates via `_sidebar.regenerate`

### Batch 2: `.wiki/` junction at hub root + drop tasks.md hardlink

The current setup has two wiki access mechanisms:

- `.millhouse/wiki/` — junction to wiki repo (deep path, but lets scripts resolve via `_paths.resolve_wiki_path`)
- `tasks.md` — hardlink to `wiki/Home.md` (short path, but breaks relative proposal links because hardlinks share content not directory context)

User feedback 2026-04-27: `.millhouse/wiki/Home.md` is "too deep to bother navigating to", and tasks.md proposal-links resolve to `hub/proposal-X.md` (which doesn't exist) instead of `wiki/proposal-X.md`.

Replace both with a single `.wiki/` junction at the hub root:

- `.wiki/` → junction to the wiki repo (short path, navigable, relative links resolve correctly because `.wiki/Home.md` lives in `.wiki/` and proposal files are in the same dir)
- Drop `tasks.md` hardlink entirely (rendered redundant)
- Update `mill-setup` Phase 4 (junction creation) to add the `.wiki/` junction
- Update `mill-setup` Phase 4.5 (hardlinks) to skip `tasks.md`
- Update `wiki/config.yaml` `junctions:` block default to include `.wiki: <WIKI_PATH>` and remove `tasks.md` from `hardlinks:`
- Migration: existing clones run `/mill-setup` which is idempotent — adds `.wiki/`, removes stale `tasks.md` hardlink (or leaves it as gitignored leftover)
- Keep `.millhouse/wiki/` as alias if useful for scripts that reference it, OR drop it too if `_paths.resolve_wiki_path` already handles via origin URL

#### Sub-batch 2b: drop `active/` directory layer

Currently task workdirs live at `wiki/active/<slug>/`. The `active/` parent was meaningful when we anticipated a sibling `archive/` or `done/` directory, but in practice every slug-dir at `active/` IS active (mill-merge deletes the dir at completion). The extra path component is noise.

Proposal: collapse `wiki/active/<slug>/` → `wiki/<slug>/`. So `.wiki/<slug>/status.md` instead of `.wiki/active/<slug>/status.md`.

- Update `wiki/config.yaml` per-worktree junction template: `.active: <WIKI_PATH>/<SLUG>/` (drop `active/`)
- Update mill-spawn / mill-claim to write to `wiki/<slug>/` instead of `wiki/active/<slug>/`
- Update mill-merge cleanup to delete `wiki/<slug>/` instead
- Update every script that resolves task workdirs (`_paths.resolve_active_dir` or equivalent) — likely a single helper
- Update `_sidebar.py` if it reads `active/*/status.md` for any sidebar-rendering
- Migration: existing in-flight tasks (`active/<slug>/`) need to be moved one-shot. Either: (a) Batch 2 includes a migration script that moves them, OR (b) declare a clean cutoff: complete or abandon all in-flight tasks before the wiki-enhance task ships. (b) is simpler if the in-flight count is small.

**Tradeoff:** wiki-root namespace becomes more crowded — `Home.md`, `_Sidebar.md`, `config.yaml`, `proposal-*.md`, AND now `<slug>/` directories all at the same level. Slug names like `home` or `sidebar` would collide with reserved files; document the slug-pattern restriction (`[a-z][a-z0-9-]*` already excludes uppercase, but also forbid the literal reserved names).

If we later add Layer-2 option 3 (append-only `done/<slug>/`), `done/` becomes another top-level dir alongside the active `<slug>/` dirs — slightly asymmetric but tolerable. Alternatively, keep the `active/` layer for that future symmetry. User judgment: drop `active/` now (cleaner today), add `done/` if/when needed (asymmetric but not painful).

### Batch 3: bugs/enhancements split + auto-classification

From task `split-bugs-tasks-lists`.

- Make the existing `## Bugs` / `## Enhancements` section split in Home.md a permanent contract (added 2026-04-27 as ad-hoc grouping)
- Update `_sidebar.py` to render two sections matching the Home.md structure
- Update `mill-add.py` to take a `--bug` flag (default: enhancement) that places the new task under the correct section
- Update `mill-ghissues-to-tasks` to auto-classify incoming GitHub issues by label (`label:bug` → bugs section; everything else → enhancements). Heuristic-only — user can move manually if wrong
- `_tasks_md` parser already tolerates non-task `##` headings (verified during 2026-04-27 regroup) — no changes needed there
- Document the section contract in `_tasks_md` module docstring

This unblocks the `mill-autofix-bugs` task (already on backlog) — autofix needs to filter for bugs only and the section split is the obvious data model.

### Batch 4: commit cadence — per-batch + per-task squashing

From task `wiki-commit-noise` (folds GitHub issue #34).

**Constraint discovered 2026-04-27:** Alt B (split wiki vs ephemeral storage) is not feasible. Cross-worktree visibility is load-bearing — `mill-terminal.py` and similar tools rely on reading `wiki/active/<slug>/status.md` from one worktree to track another worktree's progress. Moving working state to per-branch storage breaks this.

So scope reduces to **Alt A only**, with two layers of squashing:

#### Layer 1: per-batch squash during mill-go

- mill-go commits locally after every state transition (running, reviewing rN, fixing rN — crash-resilience preserved on disk)
- mill-go pushes the wiki ONLY at batch-completion (state=`approved`), bundling all batch commits + review files into one push
- Result: remote wiki history becomes one meaningful entry per approved batch instead of 40+

#### Layer 2: per-task collapse at mill-merge — design constraint

The user proposed: by analogy with squash-merging task branches into parent, collapse the entire `active/<slug>/` history into one wiki commit at mill-merge time.

**The problem with naive squash:** the wiki has only ONE branch (master). Multiple worktrees push to it concurrently. The N commits that touched `active/<slug>/` are interleaved with commits from other tasks (other slugs, mill-add operations, sidebar regenerations). You cannot squash slug A's commits without rewriting wiki history that spans both slugs — which requires `git filter-repo` + force-push, breaking every other clone's state. There is no per-slug branch to squash off of, because all mill-go writes land on wiki master.

So a clean Layer-2 squash on a shared branch is not free. Three honest options:

1. **Accept the noise as the cost of shared visibility.** Per-batch squashing in Layer 1 already reduces N from "40+ per task" to "~1 per batch + completion deletion". A 9-batch task contributes ~10-12 wiki commits instead of 40+. That may be tolerable.

2. **Periodic batch rewrite** — separate `mill-wiki-squash` command run by ONE designated machine when no other mill-go is active. Uses `git filter-repo` to collapse all `active/<slug>/`-touching commits per completed slug into one squash commit. Force-pushes wiki. Requires coordination — every other clone must `git fetch && git reset --hard origin/master` afterwards. Risky on a busy team but workable for a single-developer setup.

3. **Append-only "done log" instead of squash** — at mill-merge, write a single new commit that adds `done/<slug>/<task-final.md>` summarising the task (status.md final, plan overview, list of merged commits) and deletes `active/<slug>/`. The chatty `active/<slug>/` history stays in git but is no longer load-bearing; readers consult `done/<slug>/` for the canonical record. No history rewrite, no force-push. Wiki history grows linearly but `done/` browsing is clean.

Recommend (1) for the initial scope of this task. (2) and (3) become follow-up tasks if Layer 1 alone proves insufficient. (3) is also useful even with (1) — `done/<slug>/<final.md>` gives a cleaner archive than scrolling through interleaved active commits.

#### Open design question (from issue #34, multi-machine sync)

Local squash before push creates a problem on multi-machine setups if the remote already has some local commits. Three options:

1. Never push mid-batch — local commits only until `approved`. Simple, but mid-batch crash on machine B can't resume from remote.
2. Push squashed with `--force-with-lease` — safe under builder-lock single-machine assumption.
3. Explicit `mill-checkpoint` command for cross-machine sync — user calls before switching machines.

Recommend option 3 (explicit checkpoint). Pairs well with builder lock: only one machine runs mill-go at a time, so checkpoint is always called from the lock-holding machine.

## Dependencies / open questions

- Batch 2 changes the standard mill-setup junction layout — every existing clone needs a `/mill-setup` re-run. Document in CHANGELOG.
- Batch 3 is a soft prerequisite for `mill-autofix-bugs` (autofix needs the bug-filtered queue).
- Batch 4 needs the explicit-checkpoint command (`mill-checkpoint` or a flag on existing skills) decided in design phase before implementation.
- Should the bugs section also support some form of priority ordering (e.g. the current `(bug N)` numbering convention)? Or is "newest first" enough? Decide during plan-task.

## Related

- Memory `feedback_skill_first_not_script.md` (background on why mill-add etc are skill-vs-script confusion)
- Existing `mill-autofix-bugs` task (downstream consumer of bugs/enhancements split)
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
