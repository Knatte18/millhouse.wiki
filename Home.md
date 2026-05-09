# Tasks

## Execution plan

Layers are sequential dependencies (B starts after all of A is merged, etc.). Within a layer, all tasks are parallel-safe — spawn separate worktrees freely.

**Layer A** (parallel):
- 30 (mill-orchestrator) — scoped to mill-go skill redesign
- 36 (mill-misc-fixes-3) — small isolated mill-side bug-fixes
- 37 (codeguide-fixes-1) — codeguide-domain bug-fixes

**Layer B** (after A):
- 35 (mill-path-resolution-audit) — establishes `resolve_active_worktree` + `resolve_active_hub` helpers; would conflict with 32's path-fix in millpy-implement-holistic.py if parallel

**Layer C** (after B):
- 33 (mill-paths-cleanup) — `task/` → `_mill/` rename, portals redesign, junction cleanup; uses 35's helpers so the rename only changes the helper's internal target

**Layer D** (after C):
- 34 (config-schema-refactor) — reviewer registry, schema migration; restructures every reviewer script after 33's path-changes have settled

**Layer E** (after D, parallel):
- 31 (gemini-reviewer) — `_llm_gemini.py` + reviewers.yaml entries
- 13 (cluster-reviewer) — `_reviewer_cluster.py`, uses 34's name resolver

---

### Layer A

## 16 (A) — Autonomous bug-fix pipeline (mill-autofix)
[[mill-autofix-bugs]](proposal-mill-autofix-bugs.md) [done]

Single entrypoint in a fresh thread that drains the GitHub bug queue autonomously: fetches open bugs, turns each into a wiki task, then chains mill-spawn / mill-start / mill-plan / mill-go / mill-merge per task. Stuck tasks left [active] for manual continuation. mill-start needs a new --autonomous flag.

## 30 (A) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Redesign post-discussion pipeline: Thread A (Opus) handles user discussion only, producing a richer `discussion.md` with explicit file scope (affected/unaffected), constraints, and ambiguities. Thread B (Sonnet) is a pure orchestrator — never reads source files, only spawns subagents and reads short JSON verdicts. Phases: (1) discussion review loop, (2) Planner subagent (Opus, no questions), (3) plan review loop, (4) implementation as today. Blocked → `task/blocked.md` + notification + resumable restart via `task/status.md`. Evaluate impact on task 16 (mill-autofix) after this ships.

## 32 (A) — Bug-fix batch 2
[mill-misc-fixes-2] [done]

Small independent fixes from GitHub issue triage 2026-05-08:
- **#200** — `millpy-implement-holistic.py`: prefix `task/` on `status_path` (line 77), `overview_path` (line 91), and `git add` (line 123). Holistic dispatch currently always crashes with `status file not found`.
- **#196** — Doc-only: add `CLAUDE_PLUGIN_ROOT`-warning next to the existing `PYTHONPATH` note in CLAUDE.md so future operators know to hardcode the plugin path when `$CLAUDE_PLUGIN_ROOT` is empty in the Bash subshell.
- **#194** — `mill-plan` SKILL.md: document `--holistic-only` and `--no-holistic` flags in the Plan Review phase invocation.
- **#193** — `_plan_validate`: `all-files-touched-mismatch` must also count paths covered by a card's `Deletes:` field (or document that deleted files belong elsewhere).
- **#192** — `millpy-builder-lock.py` acquire: emit `[builder-lock] acquired by <slug>` on stdout to match the `_wiki._acquire` log pattern.
- **#191** — `mill-spawn`: push the initial `spawn: init status for <slug>` commit and set upstream tracking (`git push --set-upstream origin <branch>`) so the first downstream `git push` from mill-plan/mill-go does not fail.
- **#202** — `_gh_issues.detect_repo`: cwd-sensitive — when caller is in the wiki dir, `gh repo view` returns the wiki's `nameWithOwner` and every `gh issue close --repo …wiki` fails. Fix: resolve repo from `_paths.resolve_git_root()` of the hub, not cwd.

## 36 (A) — Bug-fix batch 3
[mill-misc-fixes-3]

Small independent fixes from GitHub issue triage 2026-05-09:
- **#206** — mill-go cleanliness gate flags pre-existing dirt as implementer-caused. Fix: snapshot `git status --porcelain` BEFORE invoking the implementer, only flag NEW or NEWLY-MODIFIED entries that appeared after the run. Pre-existing tracked-file modifications no longer trip the gate.
- **#212** — `/git-pr` doesn't enforce the task-files contract — PRs created via `/git-pr` on a task branch include all of `task/` in the diff (PR #108 on NORCE-DrillingAndWells). Fix: when `task/` (or the renamed `_mill/` post-task-33) is detected on the branch, either auto-strip via cleanup commit before push, or refuse and redirect to `/mill-merge`. Recommendation: refuse + redirect — keeps PR-creation paths from diverging.

## 37 (A) — Codeguide bug-fix batch 1
[codeguide-fixes-1]

Codeguide-domain fixes from GitHub issue triage 2026-05-09:
- **#203** — Codeguide skills give the agent no obvious way to find the codeguide root in sibling-mode setups. Fix: every `codeguide-*` SKILL.md should pre-resolve the root via `${CLAUDE_PLUGIN_ROOT}/scripts/resolve.py` and inject it into the prompt context, OR the SKILL body explicitly tells the agent to run the resolver first.
- **#210** — `/codeguide-update` no-arg invocation defaults to current git diff (staged + unstaged), which is empty after per-card commits land. End-of-task workflow runs codeguide-update before PR; default scope returns nothing. Fix: when on a non-base branch, default scope = `<parent-branch>..HEAD ∪ current-diff`. Read parent from `task/status.md` or `git merge-base origin/main HEAD`. On `main`/`master`, fall back to current-diff-only (today's behavior).

---

### Layer B

## 35 (B) — Centralize path resolution across all three modes
[[mill-path-resolution-audit]](proposal-mill-claim-no-worktree-breaks-review.md)

External user reproduced the symptom: `mill-claim` puts hub on task branch + writes `active.slug.md`, but no worktree at `<container>/<slug>/`. Review scripts hardcode that path → `ActiveWorktreeNotFound` on Phase: Discussion Review. mill-merge already handles in-place via `_inplace.is_inplace`; reviewers and implementers don't.

**Underlying problem:** mill supports three orthogonal modes today, but path resolution is scattered:

| Mode | Worktree root | Hub dir |
|---|---|---|
| 1. Worktree (default) | `<container>/wts/<slug>/` | same |
| 1 + sub-dir hub | `<container>/wts/<slug>/` | `<wt>/<hub_relative_path>/` |
| 2. In-place | `<git_root>/` | same |
| 2 + sub-dir hub | `<git_root>/` | `<root>/<hub_relative_path>/` |

Hardcoded `container / "wts" / slug` only handles row 1. The other three break silently when triggered.

**Fix: two centralized helpers, one audit:**

```python
def resolve_active_worktree(container, slug, *, cfg) -> Path:
    """Top-level git checkout (for git-ops, branch ops)."""
    if _inplace.is_inplace(...): return git_root
    return container / "wts" / slug

def resolve_active_hub(container, slug, *, cfg) -> Path:
    """Where .millhouse/ lives (for reading task/_mill state)."""
    wt = resolve_active_worktree(container, slug, cfg=cfg)
    return resolve_hub_relative_path(wt, cfg.get("hub_relative_path", "."))
```

Callers that do git-ops use `resolve_active_worktree`. Callers that read state files use `resolve_active_hub`. No caller needs to know which mode it's in.

**Scope:**
- Implement both helpers in `_paths.py`. `resolve_active_worktree` already exists; refactor to use `_inplace.is_inplace`. `resolve_active_hub` is new.
- Audit every script for hardcoded `container / "wts" / slug` or `container / slug` and replace with helper calls. At minimum: all `millpy-review-*.py`, `millpy-implement*.py`, `millpy-merge*.py`, `millpy-cleanup.py`, `millpy-spawn.py`, `millpy-claim.py`. `_review_common.resolve_path` (`_review_common.py:182`) is one of the broken sites in the reported repro.
- Add unit tests covering all four scenarios per helper (mode 1, 1+sub-dir, 2, 2+sub-dir).
- Update CLAUDE.md path-invariants to mandate both helpers; ban hardcoded path constructions.
- Document the three modes explicitly in `mill-claim/SKILL.md` (currently confused with mill-spawn).

Reproduced by external user on NORCE-DrillingAndWells repo with `mill@2.0.0`. Affects every consumer who runs mill-claim or has a sub-dir hub. See proposal for stack trace and Options A/B/C discussion (Option B = this entry's recommendation).

**GitHub issues consolidated:**
- **#205** — `millpy-review-code.py` crashes on hub_relative_path setups (canonical reproduction of the underlying bug).
- **#207** — `millpy-abandon.py` hardcodes `wiki/active/<slug>/status.md` (line 53). After the audit lands, the helper resolves to `task/status.md` (or `_mill/status.md` post-task-33) on the active worktree across all three modes.

---

### Layer C

## 33 (C) — Working-dir rename + portals redesign + junction cleanup
[mill-paths-cleanup]

Coupled cleanup of working-state location, portals semantics, and hub junctions. Six related strands consolidated into one task because they all touch the same surface (mill-spawn/merge/cleanup, wiki/config.yaml, CLAUDE.md, every SKILL.md):

1. **Rename `task/` → `_mill/`** (originally GitHub #201). Underscore prefix signals "system file" — git-tracked, but mill-managed and removed by mill-merge before squash. The name `task/` was vague; `_mill/` makes ownership explicit. Mechanical string-replace across skills, scripts, templates, tests, CLAUDE.md.

2. **Portals redesign back to original intent.** `portals/<slug>` points directly at `wts/<slug>/_mill/` (the worktree's working-state dir). Drop the wiki/active mechanism entirely: stop writing `wiki/active/<slug>/task.md` from mill-spawn; remove existing `wiki/active/` content; remove the directory from wiki/config.yaml's resolution path. Wiki has zero involvement in portals.

3. **Hub junction inventory cleanup.**
   - Drop `.others` (legacy name; not in wiki/config.yaml junctions list).
   - Drop hub-self-portal `portals/<repo> → wts/<repo>` (mill-setup Phase 3.7); `portals/X` always means `wts/X/_mill/` per (2). Hub doesn't have its own portal entry unless it has an in-place active task.
   - Keep hub's `.active` (singleton pointing to last-spawned task), but mill-merge must clear it when merging the task it points to.
   - Add `.portals` junction at hub root (and task-worktree root) — points to `<container>/portals/`. Lets any worktree browse all active tasks via `cd .portals/<slug>`.

4. **Drop `tasks.md` hardlink.** The hub's hardlink to `wiki/Home.md` looks fine, but the markdown links inside (`(proposal-X.md)`) resolve relative to hub-root, where the sibling files don't exist — every link is dead. With `.wiki/` junction at hub root (created by mill-setup), operator opens `.wiki/Home.md` directly and all links work because the file's neighbours are present in the wiki repo. Remove the `hardlinks: { tasks.md: ... }` block from wiki/config.yaml + templates/wiki-config.yaml; remove `/tasks.md` from .gitignore mill-managed block; update mill-setup Phase 4.5b/Phase 8.

5. **mill-cleanup extension.** Orphan-scan must rydde stale `portals/<slug>` when `wts/<slug>/` is gone (currently leaks portal entries when a worktree is removed without going through mill-merge).

6. **mill-merge teardown.** When a task merges, defensively clear hub's `.active` if it points to that task. Prevents the "stale `.active` pointing at [done] task" we just observed.

7. **CLAUDE.md update.** Path-invariants block: new junction inventory diagram, `_mill/` instead of `task/`, no tasks.md, no wiki/active.

8. **Unicode-in-output cleanup + rule.** `millpy-cleanup.py:215` prints `→` (right-arrow) which crashes on Windows default cp1252 stdout (`UnicodeEncodeError: 'charmap' codec can't encode`). `millpy-migrate-layout.py` has the same issue at lines 118, 120, 471, 483, 523, 541. Sweep every `print(...)` and `_log(...)` call across `plugins/mill/scripts/` for non-ASCII characters (arrows, check-marks, etc.) and replace with ASCII. Docstrings and comments may keep them; only output-path strings are at risk. **Add to CLAUDE.md:** rule banning Unicode in stdout/stderr/log output — Windows default cp1252 encoding crashes on it. ASCII-only for any string that may end up printed.

9. **Document the task-files contract** (#213). Write `plugins/mill/doc/task-files-contract.md` formalising the invariant: per-task working state is git-tracked on the task branch, never merged to main, never written to the wiki. Pin from `mill:workflow` and `mill:mill-merge` SKILL.md. Document the recovery path (archive tag, `git fsck --lost-found`).

10. **`$CLAUDE_PLUGIN_ROOT` empty in Bash subshell** (#209). Beyond #196's doc-fix in task 32, address the underlying issue: mill-setup Phase 4.7 must also set `CLAUDE_PLUGIN_ROOT` as a Windows user env var (same mechanism it already uses for `PYTHONPATH`). Update SKILL.md examples to derive plugin root from `PYTHONPATH` as fallback when `$CLAUDE_PLUGIN_ROOT` is empty.

Slug renamed from `task-dir-rename` to `mill-paths-cleanup` to reflect broader scope.

**GitHub issues consolidated:**
- **#204, #208, #211** — wiki/active mechanism leaks (covered by item 2: drop wiki/active entirely).
- **#213** — task-files contract documentation (item 9).
- **#209** — CLAUDE_PLUGIN_ROOT subshell (item 10, deeper than #196's doc-only).

---

### Layer D

## 34 (D) — Config schema cleanup + reviewer registry
[[config-schema-refactor]](proposal-config-schema-refactor.md)

Restructure `wiki/config.yaml` and reviewer modules into clean two-layer architecture: LLM-providers (one file per provider, multi-model — `_llm_claude.py`, `_llm_gemini.py`) and reviewer strategies (only `_reviewer_single.py` and `_reviewer_cluster.py` long-term). Reviewer specs live in a new named registry `wiki/reviewers.yaml`; `wiki/config.yaml` references reviewers by name under a new `roles:` umbrella (replacing `review:`) with symmetric `batch:`/`holistic:` subsections. `tooluse:` becomes a config flag, `self_fix_rounds` moves to `roles.implementer`. Blocks task 31 (gemini-reviewer) and unblocks task 13 (cluster-reviewer). See proposal for full design.

---

### Layer E

## 31 (E) — Simple Gemini Flash reviewer
[gemini-reviewer]

Add `_llm_gemini.py` (thin API wrapper exposing `run_bulk` + `run_tool_use`, mirroring `_llm_claude.py`) plus reviewer-registry entries (`g25flash`, `g25flash_lo`, `g25flash_tool`, etc.) in `wiki/reviewers.yaml`. No new reviewer-strategy modules needed — `_reviewer_single.py` from task 34 handles all single Gemini reviewers. Goal: offload review work from Sonnet weekly quota. Verify non-cached Gemini endpoints reach from NORCE network before deciding "home only" scope.

## 13 (E) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py` per the cluster shape defined in task 34's reviewer registry: N parallel single-reviewers (`workers:` block) share a cached-content upload, a handler reviewer aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends. Note: Gemini API is blocked on employer network — home use only.
