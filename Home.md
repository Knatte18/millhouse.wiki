# Tasks

## Execution plan

Same-layer tasks safe in parallel (no significant file overlap).

**Layer A:**
34 (config-schema-refactor) → unblocks 31 (gemini-reviewer); 30 (mill-orchestrator), 32 (mill-misc-fixes-2), 13 (cluster-reviewer)

**Layer Z — lav pri / parkert:**
33 (task-dir-rename)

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

---

### Layer Z

## 33 (Z) — Rename task/ → .task/ (hidden working-state dir) [task-dir-rename]

[#201] Rename the per-task working-state directory from `task/` to `.task/` to follow the same hidden-dir convention as `.millhouse/`. Touches every skill, script, and CLAUDE.md path reference. Big surface, low urgency — parked.
