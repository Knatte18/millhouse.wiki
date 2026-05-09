# Tasks

### Layer A (parallel)

## 35 (A) — Centralize path resolution across all three modes
[[mill-path-resolution-audit]](proposal-mill-path-resolution-audit.md) [done]

External user hit `ActiveWorktreeNotFound` on Phase: Discussion Review when running mill-claim on a hub clone. Underlying problem: mill supports three orthogonal modes (worktree / in-place / sub-dir hub) but path resolution is scattered. Fix: two centralized helpers (`resolve_active_worktree`, `resolve_active_hub`) plus a full audit of hardcoded `container / "wts" / slug` constructions.

## 36 (A) — Bug-fix batch 3
[[mill-misc-fixes-3]](proposal-mill-misc-fixes-3.md) [done]

Two small mill-side fixes from the 2026-05-09 issue triage: mill-go cleanliness gate must snapshot pre-batch (#206), and `/git-pr` must enforce the task-files contract (#212).

## 37 (A) — Codeguide bug-fix batch 1
[[codeguide-fixes-1]](proposal-codeguide-fixes-1.md) [done]

Two codeguide fixes from the 2026-05-09 issue triage: codeguide root resolver must be discoverable from skills (#203), and `/codeguide-update` no-arg default must cover the full task-branch on a non-base branch (#210).

## 39 (A) — mill-start question-format UX
[mill-start-question-ux] [done]

Two improvements to mill-start's discussion phase: (1) when presenting 1-3 alternatives, the recommended option must always be number 1 — currently inconsistent, forcing the user to read all options before picking the obvious choice. (2) Cap question batches at 5; conversations have a 5-min TTL and batches of 10-12 questions stall the flow. Extra questions roll over to the next batch.

---

### Layer B

## 38 (B) — Drop active.slug.md marker
[[drop-active-marker]](proposal-drop-active-marker.md)

Replace the `.millhouse/active.slug.md` file marker with branch-name + Home.md lookup as the authoritative "this is a mill-managed worktree" signal. Removes a maintenance burden (the file we hit when spawn failed before write_active_marker was called). Touches `_inplace.is_inplace`, `_spawn_core.discover_active_worktrees`, mill-spawn / mill-claim / mill-merge / mill-cleanup. Builds on task 35's helpers.

## 40 (B) — mill-finalize: lift PR decision out of mill-merge
[[mill-finalize]](proposal-mill-finalize.md)

`mill-merge` lover *merge* men oppretter også PR-er, halter på `pr-pending`, og bærer en re-entry-path. Innfør nytt skill `mill-finalize` som er orchestrator-callable end-of-task: avgjør PR-vs-direkte basert på config, dispatcher til `/git-pr` (i PR-modus, etter `mill-merge-in` + push) eller `/mill-merge` (direkte). `mill-merge` reduseres til mill-spesifikke sjekker + squash + teardown. mill-go's Handoff Step 5 bytter `/mill-merge` mot `/mill-finalize`.

---

### Layer C

## 33 (C) — Working-dir rename + portals redesign + junction cleanup
[[mill-paths-cleanup]](proposal-mill-paths-cleanup.md)

Coupled cleanup spanning 10 strands: rename `task/` -> `_mill/`, repoint `portals/<slug>` directly at the worktree's working-dir (drop wiki/active mechanism), drop `tasks.md` hardlink and the `.others` legacy junction, add `.portals` junction, document the task-files contract, fix mill-merge teardown, fix Unicode-in-output, set `CLAUDE_PLUGIN_ROOT` Windows env var.

---

### Layer D

## 34 (D) — Config schema cleanup + reviewer registry
[[config-schema-refactor]](proposal-config-schema-refactor.md)

Restructure `wiki/config.yaml` into a clean two-layer architecture (LLM-providers vs reviewer strategies). Add named reviewer registry `wiki/reviewers.yaml`. Replace the `review:` umbrella with `roles:` (symmetric `batch:` / `holistic:` subsections). Move `self_fix_rounds` to `roles.implementer`. Blocks task 31; unblocks task 13.

---

### Layer E

## 31 (E) — Simple Gemini Flash reviewer
[gemini-reviewer]

Add `_llm_gemini.py` (mirrors `_llm_claude.py`) plus reviewer-registry entries for Gemini variants. No new reviewer-strategy module needed once task 34's `_reviewer_single.py` is in place. Goal: offload review work from Sonnet weekly quota.

---

### Layer F

## 13 (F) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py` per task 34's cluster shape: N parallel single-reviewers share a cached-content upload, a handler aggregates their outputs into one verdict. Builds on 31's `_llm_gemini.py` so Gemini Flash can be a worker.

---

### Layer G (isolated — run alone)

## 30 (G) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Major redesign of post-discussion pipeline: Thread A (Opus) handles user discussion, Thread B (Sonnet) is a pure orchestrator that spawns subagents and reads short JSON verdicts. Adds a Planner subagent and a blocked-flow with resumable restart. Run isolated on top of cleaned-up infrastructure (paths, registry, helpers from Layers A-D).
