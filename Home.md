# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

### Layer A (parallel)

## 43 (A) — Discussion-review gaps in batches + NOTE-finding handling
[discussion-review-gap-batching]

Two related fixes to mill-start's Phase: Discussion Review:
- Currently presents each `GAPS_FOUND` finding one at a time. Should batch instead — present up to 5 gaps at once, wait for user to answer all five, then update discussion.md and continue (remaining gaps roll over). Matches task 39's question-batching rule (max 5 per batch, recommended option always #1).
- #222: undefined behavior for NOTE-findings on APPROVE verdict. SKILL.md spec what to do with NOTEs (likely: write to discussion.md as informational, do not block APPROVE).

Touches `plugins/mill/skills/mill-start/SKILL.md`, Phase Discussion Review step 5 + APPROVE branch. Builds on task 39's UX work.

## 44 (A) — Bug-fix batch 4
[mill-misc-fixes-4]

Six small fixes from the 2026-05-09 issue triage:
- **#214** mill-go SKILL.md: replace bare `status.md` with `task/status.md` in two git-add commands
- **#216** mill-go: cleanliness gate references nonexistent `_cleanliness` module
- **#217** mill-go: `.claude/scheduled_tasks.lock` shows as untracked despite `.gitignore` entry — extend gitignore or move the lockfile location
- **#221** mill-start/mill-plan SKILL.md: name the config-loading helper inline (callers shouldn't need to `inspect`)
- **#153** (older) `_llm_claude`: `cmd /c claude` exits 1 immediately after session interrupt — investigate root cause, document, or wrap
- mill-go TodoWrite items must include batch numbers, not just names — e.g. "Implement batch 1 (foundations)" instead of "Implement batch foundations". Makes it trivial to correlate progress with plan files (01-foundations.md, 02-…). SKILL.md tweak in mill-go's Execute loop where todos are emitted.
- mill-go's Implement step (SKILL.md step 1) invokes `millpy-implement.py` directly with implicit blocking — but Claude Code's Bash-tool max foreground timeout (~10 min) is shorter than `implementer_timeout` (30 min), so the Builder thread always falls back to `run_in_background: true` which routes output to `%TEMP%/claude/...` instead of the worktree's `.scratch/`. Wrap the invocation in `millpy-bg.py` per the same pattern reviewer-CLIs already use. Output then lands in `.scratch/bg-<ts>-implement-<batch_name>.log` and polling works the same way as `review-code-r<N>` polling.
- Reviewer-spawn flashes a brief terminal window on Windows even though CREATE_NO_WINDOW + DETACHED_PROCESS flags are set on millpy-bg's worker spawn. Source is the `cmd /c claude` chain in `_llm_claude._claude_argv_prefix` — claude.cmd shim or node.exe child can spawn its own console regardless of parent's flags. Investigate: try `pythonw.exe` for worker, or PowerShell `Start-Process -WindowStyle Hidden` instead of `cmd /c`, or locate `claude.exe` directly without the cmd-wrapper.

## 45 (A) — Machine-level config layer
[machine-level-config]

Add a third deep-merge layer between wiki/config.yaml and `.millhouse/config.local.yaml` (per-worktree). The new layer at `~/.millhouse/config.yaml` is true per-machine config — write once on Gaming-PC vs NORCE-PC, and all current and future worktrees pick it up. Removes the friction of editing every worktree's local config when you want to switch reviewer modes (e.g. cluster-gemini on Gaming-PC, sonnet on NORCE-PC). Touches `_config.load_config` (one extra read + merge) and mill-setup (optional prompt to seed the file on first machine run). No migration — missing file = layer falls away, existing setups keep working.

## 46 (A) — Home.md state machine + split mill-merge teardown into mill-cleanup
[[home-md-states-teardown-split]](proposal-home-md-states-teardown-split.md)

Utvid Home.md state-maskinen fra `[active]/[done]` til `[active]/[ready-to-merge]/[pr-pending]/[done]/[abandoned]` slik at mill-go's premature `[done]`-flip elimineres. Samtidig flytt mill-merge sitt teardown-ansvar (steg 8–10: worktree, branch, portal, active-dir) over til mill-cleanup, som kjøres fra parent og kan trygt fjerne child-worktrees. mill-cleanup absorberer også PR-reap: poll `gh pr view` for `[pr-pending]` tasks og finalize teardown når PR er merged. Fjerner self-deleting-worktree-design-smellen og lar mill-go's self-report se kildefiler. Blokker task 40 (mill-finalize).

## 31 (A) — Simple Gemini Flash reviewer
[gemini-reviewer]

Add `_llm_gemini.py` (mirrors `_llm_claude.py`) plus reviewer-registry entries for Gemini variants. No new reviewer-strategy module needed once task 34's `_reviewer_single.py` is in place. Goal: offload review work from Sonnet weekly quota.

---

### Layer B (parallel)

## 40 (B) — mill-finalize: lift PR decision out of mill-merge
[[mill-finalize]](proposal-mill-finalize.md)

`mill-merge` lover *merge* men oppretter også PR-er, halter på `pr-pending`, og bærer en re-entry-path. Innfør nytt skill `mill-finalize` som er orchestrator-callable end-of-task: avgjør PR-vs-direkte basert på config, dispatcher til `/git-pr` (i PR-modus, etter `mill-merge-in` + push) eller `/mill-merge` (direkte). `mill-merge` reduseres til mill-spesifikke sjekker + squash. mill-go's Handoff Step 5 bytter `/mill-merge` mot `/mill-finalize`. Venter på 46 (home-md-states-teardown-split — ansvarsfordelingen mellom mill-merge og mill-cleanup endres der). ⚠ **Inneholder en config-key-rename-strand (`git.require-pr-to-base` → `git.require_pr_to_base`) — bruk backwards-compat-rollout** (les begge stavemåter under transition). Se top-level wiki-rule.

---

### Layer C (parallel)

## 33 (C) — Working-dir rename + portals redesign + junction cleanup
[[mill-paths-cleanup]](proposal-mill-paths-cleanup.md)

Coupled cleanup spanning 9 strands: rename `task/` -> `_mill/`, repoint `portals/<slug>` directly at the worktree's working-dir (drop wiki/active mechanism), drop `tasks.md` hardlink and the `.others` legacy junction, add `.portals` junction, document the task-files contract, fix Unicode-in-output, set `CLAUDE_PLUGIN_ROOT` Windows env var. Venter på 40 (mill-merge edits landet). ⚠ **Fjerner `hardlinks: { tasks.md: ... }` fra wiki/config.yaml — sjekk at all kode bruker `cfg.get("hardlinks", {})` (forgivable read) før wiki-flippen, ellers kjør backwards-compat-rollout.**

## 13 (C) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py` per task 34's cluster shape: N parallel single-reviewers share a cached-content upload, a handler aggregates their outputs into one verdict. Builds on 31's `_llm_gemini.py` so Gemini Flash can be a worker. Venter på 31.

---

### Layer D (isolated — run alone)

## 30 (D) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Major redesign of post-discussion pipeline: Thread A (Opus) handles user discussion, Thread B (Sonnet) is a pure orchestrator that spawns subagents and reads short JSON verdicts. Adds a Planner subagent and a blocked-flow with resumable restart. Run isolated on top of cleaned-up infrastructure (paths, registry, helpers from Layers A-C).
