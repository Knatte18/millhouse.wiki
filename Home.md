# Tasks

## Execution plan

Same-layer tasks safe in parallel (no significant file overlap).

**Layer A:**
34 (config-schema-refactor) → unblocks 31 (gemini-reviewer); 33 (mill-paths-cleanup); 30 (mill-orchestrator), 32 (mill-misc-fixes-2), 13 (cluster-reviewer)

---

### Layer A

## 16 (A) — Autonomous bug-fix pipeline (mill-autofix)
[[mill-autofix-bugs]](proposal-mill-autofix-bugs.md) [done]

Single entrypoint in a fresh thread that drains the GitHub bug queue autonomously: fetches open bugs, turns each into a wiki task, then chains mill-spawn / mill-start / mill-plan / mill-go / mill-merge per task. Stuck tasks left [active] for manual continuation. mill-start needs a new --autonomous flag.

## 30 (A) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Redesign post-discussion pipeline: Thread A (Opus) handles user discussion only, producing a richer `discussion.md` with explicit file scope (affected/unaffected), constraints, and ambiguities. Thread B (Sonnet) is a pure orchestrator — never reads source files, only spawns subagents and reads short JSON verdicts. Phases: (1) discussion review loop, (2) Planner subagent (Opus, no questions), (3) plan review loop, (4) implementation as today. Blocked → `task/blocked.md` + notification + resumable restart via `task/status.md`. Evaluate impact on task 16 (mill-autofix) after this ships.

## 13 (A) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends. Note: Gemini API is blocked on employer network — home use only.

## 31 (A) — Simple Gemini Flash reviewer [gemini-reviewer] [blocked by 34]

After task 34 lands, this reduces to: add `_llm_gemini.py` (thin API wrapper exposing `run_bulk` + `run_tool_use`, mirroring `_llm_claude.py`) plus reviewer-registry entries (`g25flash`, `g25flash_lo`, `g25flash_tool`, etc.) in `wiki/reviewers.yaml`. No new reviewer-strategy modules needed — `_reviewer_single.py` from task 34 handles all single Gemini reviewers. Goal: offload review work from Sonnet weekly quota. Verify non-cached Gemini endpoints reach from NORCE network before deciding "home only" scope.

## 34 (A) — Config schema cleanup + reviewer registry
[[config-schema-refactor]](proposal-config-schema-refactor.md)

Restructure `wiki/config.yaml` and reviewer modules into clean two-layer architecture: LLM-providers (one file per provider, multi-model — `_llm_claude.py`, `_llm_gemini.py`) and reviewer strategies (only `_reviewer_single.py` and `_reviewer_cluster.py` long-term). Reviewer specs live in a new named registry `wiki/reviewers.yaml`; `wiki/config.yaml` references reviewers by name under a new `roles:` umbrella (replacing `review:`) with symmetric `batch:`/`holistic:` subsections. `tooluse:` becomes a config flag, `self_fix_rounds` moves to `roles.implementer`. Blocks task 31 (gemini-reviewer) and unblocks task 13 (cluster-reviewer). See proposal for full design.

## 32 (A) — Bug-fix batch 2 [mill-misc-fixes-2]

Small independent fixes from GitHub issue triage 2026-05-08:
- **#200** — `millpy-implement-holistic.py`: prefix `task/` on `status_path` (line 77), `overview_path` (line 91), and `git add` (line 123). Holistic dispatch currently always crashes with `status file not found`.
- **#196** — Doc-only: add `CLAUDE_PLUGIN_ROOT`-warning next to the existing `PYTHONPATH` note in CLAUDE.md so future operators know to hardcode the plugin path when `$CLAUDE_PLUGIN_ROOT` is empty in the Bash subshell.
- **#194** — `mill-plan` SKILL.md: document `--holistic-only` and `--no-holistic` flags in the Plan Review phase invocation.
- **#193** — `_plan_validate`: `all-files-touched-mismatch` must also count paths covered by a card's `Deletes:` field (or document that deleted files belong elsewhere).
- **#192** — `millpy-builder-lock.py` acquire: emit `[builder-lock] acquired by <slug>` on stdout to match the `_wiki._acquire` log pattern.
- **#191** — `mill-spawn`: push the initial `spawn: init status for <slug>` commit and set upstream tracking (`git push --set-upstream origin <branch>`) so the first downstream `git push` from mill-plan/mill-go does not fail.
- **#202** — `_gh_issues.detect_repo`: cwd-sensitive — when caller is in the wiki dir, `gh repo view` returns the wiki's `nameWithOwner` and every `gh issue close --repo …wiki` fails. Fix: resolve repo from `_paths.resolve_git_root()` of the hub, not cwd.

## 33 (A) — Working-dir rename + portals redesign + junction cleanup [mill-paths-cleanup]

Coupled cleanup of working-state location, portals semantics, and hub junctions. Six related strands consolidated into one task because they all touch the same surface (mill-spawn/merge/cleanup, wiki/config.yaml, CLAUDE.md, every SKILL.md):

1. **Rename `task/` → `_mill/`** (originally GitHub #201). Underscore prefix signals "system file" — git-tracked, but mill-managed and removed by mill-merge before squash. The name `task/` was vague; `_mill/` makes ownership explicit. Mechanical string-replace across skills, scripts, templates, tests, CLAUDE.md.

2. **Portals redesign back to original intent.** `portals/<slug>` points directly at `wts/<slug>/_mill/` (the worktree's working-state dir). Drop the wiki/active mechanism entirely: stop writing `wiki/active/<slug>/task.md` from mill-spawn; remove existing `wiki/active/` content; remove the directory from wiki/config.yaml's resolution path. Wiki has zero involvement in portals.

3. **Hub junction inventory cleanup.**
   - Drop `.others` (legacy name; not in wiki/config.yaml junctions list).
   - Drop hub-self-portal `portals/<repo> → wts/<repo>` (mill-setup Phase 3.7); `portals/X` always means `wiki/active/X/` semantically — except per (2) above, the new semantic is `wts/X/_mill/`. Hub doesn't have its own portal entry unless it has an in-place active task.
   - Keep hub's `.active` (singleton pointing to last-spawned task), but mill-merge must clear it when merging the task it points to.
   - Add `.portals` junction at hub root (and task-worktree root) — points to `<container>/portals/`. Lets any worktree browse all active tasks via `cd .portals/<slug>`.

4. **Drop `tasks.md` hardlink.** The hub's hardlink to `wiki/Home.md` looks fine, but the markdown links inside (`(proposal-X.md)`) resolve relative to hub-root, where the sibling files don't exist — every link is dead. With `.wiki/` junction at hub root (created by mill-setup), operator opens `.wiki/Home.md` directly and all links work because the file's neighbours are present in the wiki repo. Remove the `hardlinks: { tasks.md: ... }` block from wiki/config.yaml + templates/wiki-config.yaml; remove `/tasks.md` from .gitignore mill-managed block; update mill-setup Phase 4.5b/Phase 8.

5. **mill-cleanup extension.** Orphan-scan must rydde stale `portals/<slug>` when `wts/<slug>/` is gone (currently leaks portal entries when a worktree is removed without going through mill-merge).

6. **mill-merge teardown.** When a task merges, defensively clear hub's `.active` if it points to that task. Prevents the "stale `.active` pointing at [done] task" we just observed.

7. **CLAUDE.md update.** Path-invariants block: new junction inventory diagram, `_mill/` instead of `task/`, no tasks.md, no wiki/active.

Slug renamed from `task-dir-rename` to `mill-paths-cleanup` to reflect broader scope. Promoted from Layer Z because it's now coupled with active design work (config-schema-refactor in 34, gemini-reviewer in 31).

## mill-claim leaves hub-in-place; review scripts fail on missing worktree path
[[mill-claim-no-worktree-breaks-review]](proposal-mill-claim-no-worktree-breaks-review.md)

After mill-claim on a hub clone, the hub is checked out to the task branch and active.slug.md is written, but no sibling worktree at <container>/<slug>/ is created. mill-start succeeds through the discussion phase, then Phase: Discussion Review fails because millpy-review-discussion.py calls _paths.resolve_active_worktree which expects the directory to exist. Repro: NORCE-DrillingAndWells, slug backward-temp-energy-conservation, mill@2.0.0. Either mill-claim should create the worktree (parallel to mill-spawn), path resolution should fall back to hub-on-branch detection, or mill-claim should hard-error when no worktree is present.
