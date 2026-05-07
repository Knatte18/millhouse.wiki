# Tasks

## Execution plan

Same-layer tasks safe in parallel (no significant file overlap).

**Layer A:**
30 (mill-orchestrator), 13 (cluster-reviewer), 15 (implementer-self-review), 16 (mill-autofix)

---

### Layer A

## 13 (A) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## 15 (A) — Implementer self-spawner reviewer i varm session
[[implementer-self-review]](proposal-implementer-self-review.md)

I dag: Builder dispatcher code-review etter implementer er ferdig → fix-agent starter kaldt (uten kontekst fra implementeringen). Forslag: implementer kaller selv reviewer i samme varme session, og kjører fix-syklus uten Builder-roundtrip. Gir varm kontekst, billigere fix-cycles, krasj-resume mulig. Stor arkitekturell endring i mill-go-modellen.

## 16 (A) — Autonomous bug-fix pipeline (mill-autofix)
[[mill-autofix-bugs]](proposal-mill-autofix-bugs.md) [active]

Single entrypoint in a fresh thread that drains the GitHub bug queue autonomously: fetches open bugs, turns each into a wiki task, then chains mill-spawn / mill-start / mill-plan / mill-go / mill-merge per task. Stuck tasks left [active] for manual continuation. mill-start needs a new --autonomous flag.

## 30 (A) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Redesign post-discussion pipeline: Thread A (Opus) handles user discussion only, producing a richer `discussion.md` with explicit file scope (affected/unaffected), constraints, and ambiguities. Thread B (Sonnet) is a pure orchestrator — never reads source files, only spawns subagents and reads short JSON verdicts. Phases: (1) discussion review loop, (2) Planner subagent (Opus, no questions), (3) plan review loop, (4) implementation as today. Blocked → `task/blocked.md` + notification + resumable restart via `task/status.md`. Evaluate impact on tasks 15 (implementer-self-review) and 16 (mill-autofix) after this ships.
