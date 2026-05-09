# Tasks

### Layer A (parallel)

## 35 (A) — Centralize path resolution across all three modes
[[mill-path-resolution-audit]](proposal-mill-path-resolution-audit.md) [active]

External user hit `ActiveWorktreeNotFound` on Phase: Discussion Review when running mill-claim on a hub clone. Underlying problem: mill supports three orthogonal modes (worktree / in-place / sub-dir hub) but path resolution is scattered. Fix: two centralized helpers (`resolve_active_worktree`, `resolve_active_hub`) plus a full audit of hardcoded `container / "wts" / slug` constructions.

## 36 (A) — Bug-fix batch 3
[[mill-misc-fixes-3]](proposal-mill-misc-fixes-3.md) [active]

Two small mill-side fixes from the 2026-05-09 issue triage: mill-go cleanliness gate must snapshot pre-batch (#206), and `/git-pr` must enforce the task-files contract (#212).

## 37 (A) — Codeguide bug-fix batch 1
[[codeguide-fixes-1]](proposal-codeguide-fixes-1.md) [active]

Two codeguide fixes from the 2026-05-09 issue triage: codeguide root resolver must be discoverable from skills (#203), and `/codeguide-update` no-arg default must cover the full task-branch on a non-base branch (#210).

---

### Layer B

## 33 (B) — Working-dir rename + portals redesign + junction cleanup
[[mill-paths-cleanup]](proposal-mill-paths-cleanup.md)

Coupled cleanup spanning 10 strands: rename `task/` -> `_mill/`, repoint `portals/<slug>` directly at the worktree's working-dir (drop wiki/active mechanism), drop `tasks.md` hardlink and the `.others` legacy junction, add `.portals` junction, document the task-files contract, fix mill-merge teardown, fix Unicode-in-output, set `CLAUDE_PLUGIN_ROOT` Windows env var.

---

### Layer C

## 34 (C) — Config schema cleanup + reviewer registry
[[config-schema-refactor]](proposal-config-schema-refactor.md)

Restructure `wiki/config.yaml` into a clean two-layer architecture (LLM-providers vs reviewer strategies). Add named reviewer registry `wiki/reviewers.yaml`. Replace the `review:` umbrella with `roles:` (symmetric `batch:` / `holistic:` subsections). Move `self_fix_rounds` to `roles.implementer`. Blocks task 31; unblocks task 13.

---

### Layer D

## 31 (D) — Simple Gemini Flash reviewer
[gemini-reviewer]

Add `_llm_gemini.py` (mirrors `_llm_claude.py`) plus reviewer-registry entries for Gemini variants. No new reviewer-strategy module needed once task 34's `_reviewer_single.py` is in place. Goal: offload review work from Sonnet weekly quota.

---

### Layer E

## 13 (E) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py` per task 34's cluster shape: N parallel single-reviewers share a cached-content upload, a handler aggregates their outputs into one verdict. Builds on 31's `_llm_gemini.py` so Gemini Flash can be a worker.

---

### Layer F (isolated — run alone)

## 30 (F) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Major redesign of post-discussion pipeline: Thread A (Opus) handles user discussion, Thread B (Sonnet) is a pure orchestrator that spawns subagents and reads short JSON verdicts. Adds a Planner subagent and a blocked-flow with resumable restart. Run isolated on top of cleaned-up infrastructure (paths, registry, helpers from Layers A-D).
