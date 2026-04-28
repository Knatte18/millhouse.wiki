# Wiki-enhance — background

Three small wiki improvements bundled together. Scope deliberately narrowed (2026-04-28) — most of what was originally in this task moved to the separate `container-restructure` task, which handles the deeper layout overhaul that drives reviews/discussion/plan files OUT of the wiki and ONTO task branches.

With that overhaul in mind, the wiki ends up holding only `tasks.md` + `proposal-*.md` + `_Sidebar.md` + `config.yaml` — no `active/<slug>/` clutter — so the dedicated-repo and subdir-reorganization ideas explored earlier are unnecessary. Wiki stays on GH Wiki.

## Why

1. Two dead/redundant config keys in `wiki/config.yaml` (issues #12, #13)
2. Proposal links in `tasks.md` (Home.md) lack `.md`-suffix → VS Code can't navigate them; manual patching every mill-add invocation
3. Bugs and enhancements share `tasks.md` but have different work shapes — no permanent contract for the section split
4. mill-go produces 40+ wiki commits per task, making remote history unreadable

## Scope — 3 batches

### Batch 1: wiki/config.yaml cleanup + proposal-link .md suffix

Folds GitHub issues #12, #13.

- Remove `pipeline.builder` (#13) — dead key, no script reads it (`grep -rn` returns zero matches)
- Consolidate `implementers.code` and `pipeline.implementer` into a single key (#12) — over-engineered for the single-role state today
- Update `mill-add.py` link writing: `slug_line = f"[[{slug}]](proposal-{slug}.md)"` (add `.md` suffix)
- Update `_sidebar.py` link writing: `lines.append(f"- [{task['title']}](proposal-{task['slug']}.md)")` (same)
- Migrate existing `tasks.md` (Home.md) links — regex-replace `(proposal-<slug>)` → `(proposal-<slug>.md)`
- Sidebar regenerates via `_sidebar.regenerate`

Config-laster must handle the dropped/renamed keys gracefully — either ignore silently or warn once.

### Batch 2: bugs/enhancements split + auto-classification

Permanent contract for the `## Bugs` / `## Enhancements` section structure currently sitting in `tasks.md` as ad-hoc 2026-04-27 grouping.

- Document the section contract in `_tasks_md` module docstring
- `_tasks_md` parser already tolerates non-task `##` headings (verified during the 2026-04-27 regroup) — no parser changes
- Update `_sidebar.py` to render two sections matching the `tasks.md` structure
- Update `mill-add.py` to take a `--bug` flag (default: enhancement) that places the new task under the correct section
- Update `mill-ghissues-to-tasks` to auto-classify incoming GitHub issues by label (`label:bug` → bugs section; everything else → enhancements). Heuristic-only — user can move manually if wrong

Unblocks the `mill-autofix-bugs` task (already on backlog) — autofix needs to filter for bugs only and the section split is the obvious data model.

### Batch 3: commit cadence — push wiki only at batch-completion

Folds GitHub issue #34. Reduced from earlier draft: only Layer 1 here. Layer 2 (`done/<slug>/` archive) is dropped — git log retains review/discussion history once they live on the task branch (handled by container-restructure), so the wiki doesn't need an archive layer.

- mill-go commits locally after every state transition (running, reviewing rN, fixing rN — crash-resilience preserved on disk)
- mill-go pushes the wiki ONLY at batch-completion (state=`approved`), bundling all batch commits into one push
- Result: remote wiki history becomes one meaningful entry per approved batch instead of 40+

#### Open design question (multi-machine sync)

Local-only commits before push create a sync issue if the user switches machines mid-batch. Three options:

1. Never push mid-batch — local commits only until `approved`. Simple, but mid-batch crash on machine B can't resume from remote.
2. Push squashed with `--force-with-lease` — safe under builder-lock single-machine assumption.
3. Explicit `mill-checkpoint` command for cross-machine sync — user calls before switching machines.

Recommend option 3 (explicit checkpoint). Pairs well with the builder lock: only one machine runs mill-go at a time, so checkpoint is always called from the lock-holding machine.

## Dependencies / open questions

- Batch 1 stops the recurring manual `.md`-suffix patching that's been done 5+ times in 2026-04-27 alone. High-value low-cost fix.
- Batch 2 is a soft prerequisite for `mill-autofix-bugs` — autofix needs the bug-filtered queue.
- Batch 3 design question (above) decided in plan-task.
- Container-restructure (separate task) is what actually moves reviews/discussion/plan files OUT of the wiki onto task branches. Wiki-enhance is independent of that task — both can land in either order.

## Related

- `container-restructure` — separate task that does the layout overhaul (worktrees/<repo>/, portals/, reviews-on-task-branch, etc.). Discussed and approved 2026-04-27/28.
- Existing `mill-autofix-bugs` task (downstream consumer of bugs/enhancements split in Batch 2)
- Memory `feedback_skill_first_not_script.md`
- 2026-04-27 ad-hoc tasks.md regroup that created the current `## Bugs` / `## Enhancements` sections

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

#### Comment from Knatte18 (rendered moot 2026-04-28)

The comment proposed splitting wiki vs ephemeral storage. With container-restructure moving reviews/discussion/plan files entirely OUT of the wiki and onto the task branch, the original wiki commit-noise problem is largely solved at its source. Batch 3 here only handles the residual noise from the remaining wiki state transitions (status.md updates, sidebar regenerations).
