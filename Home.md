# Tasks

## Execution plan

Same-layer tasks safe in parallel (no significant file overlap).

**Layer A:**
27 (prune-millhouse), 28 (review-plan-robustness), 29 (mill-merge-subagent), 30 (mill-orchestrator), 13 (cluster-reviewer), 15 (implementer-self-review), 16 (mill-autofix)

---

### Layer A

## 27 (A) — Prune unused skills and scripts
[prune-millhouse] [done]

Audit og fjern ubrukte skills og tilhørende scripts fra `plugins/mill/`. Kandidater: `mill-list` (dekket av `mill-status`), `mill-fetch-issues` (tynn wrapper; erstattet av `mill-ghissues-to-tasks`), `mill-worktree` (generisk worktree-mgmt uten wiki-integrasjon). Inkluderer skill-disiplin: `mill:workflow` lastes ikke konsistent ved start, og language-skills (f.eks. `csharp-testing`) auto-invokes ikke ved filredigering — audit hvilke skills holder seg «stikk» i lange sesjoner og hvilke degraderer, og foreslå strukturelle fikser (#183). Per kandidat: verifiser ingen kryssreferanser, slett SKILL.md-folder og tilhørende scripts, oppdater `SKILLS.md`. Kjør unit-testene til slutt.
Folded: #183.

## 28 (A) — review-plan robustness
[review-plan-robustness] [done]

Fem relaterte bugs i `millpy-review-plan.py` og mill-plan skill: (A) Plan Review CLI invokes `millpy-review-plan.py` direkte uten `millpy-bg`-wrapper — output mistes hvis CC auto-backgrounder (#185); (B) holistic verdict-parse feiler på prose output i stedet for yaml-fence — script exit 1 (#184); (C) resumption etter holistic-error inkluderer stale per-batch findings i JSON-aggregat og teller dem som live blockings (#187); (D) single-scope holistic ERROR teller som full review-runde istedenfor retry (#186); (E) `--skip-validate` er alt-eller-ingenting — mangler per-check skip-flag (#188).
Folded: #185, #184, #187, #186, #188.

## 29 (A) — mill-merge-in: delegate konflikter og verify-feil til sub-agent
[mill-merge-subagent] [done]

mill-merge-in forventer i dag at Builder leser filer, diagnostiserer og fikser kode-konflikter og verify-feil inline — brenner Builder-kontekst og bryter «lean Builder»-prinsippet. Redesign: spawn dedikert Sonnet implementer sub-agent for konfliktløsning og verify-fix (returnerer kun JSON-verdict til Builder), speil av hvordan mill-go delegerer per-batch implementering (#190).
Folded: #190.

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
