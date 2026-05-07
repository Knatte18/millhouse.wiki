# Tasks

## Execution plan

Same-layer tasks safe in parallel (no significant file overlap).

**Layer A — nye:**
26 (auto-report-auto-submit), 27 (prune-millhouse), 28 (review-plan-robustness), 29 (mill-merge-subagent)

**Layer C:**
12 (rename-hub-junctions) [active]

**Layer D — etter Layer C:**
13 (cluster-reviewer, additiv), 15 (implementer-self-review). 16 (mill-autofix).

---

### Layer A

## 26 (A) — auto-report-auto-submit
[auto-report-auto-submit] [done]

Når `auto_report: true` skal sesjonen rapportere alle funn automatisk uten å vente på brukerbekreftelse. I dag: sesjonen reflekterer og foreslår issues → manuell godkjenning per funn. Ønsket: oppdager issue → oppretter GitHub issue direkte (#176).
Folded: #176.

## 27 (A) — Prune unused skills and scripts
[prune-millhouse] [active]

Audit og fjern ubrukte skills og tilhørende scripts fra `plugins/mill/`. Kandidater: `mill-list` (dekket av `mill-status`), `mill-fetch-issues` (tynn wrapper; erstattet av `mill-ghissues-to-tasks`), `mill-worktree` (generisk worktree-mgmt uten wiki-integrasjon). Inkluderer skill-disiplin: `mill:workflow` lastes ikke konsistent ved start, og language-skills (f.eks. `csharp-testing`) auto-invokes ikke ved filredigering — audit hvilke skills holder seg «stikk» i lange sesjoner og hvilke degraderer, og foreslå strukturelle fikser (#183). Per kandidat: verifiser ingen kryssreferanser, slett SKILL.md-folder og tilhørende scripts, oppdater `SKILLS.md`. Kjør unit-testene til slutt.
Folded: #183.

## 28 (A) — review-plan robustness
[review-plan-robustness] [active]

Fem relaterte bugs i `millpy-review-plan.py` og mill-plan skill: (A) Plan Review CLI invokes `millpy-review-plan.py` direkte uten `millpy-bg`-wrapper — output mistes hvis CC auto-backgrounder (#185); (B) holistic verdict-parse feiler på prose output i stedet for yaml-fence — script exit 1 (#184); (C) resumption etter holistic-error inkluderer stale per-batch findings i JSON-aggregat og teller dem som live blockings (#187); (D) single-scope holistic ERROR teller som full review-runde istedenfor retry (#186); (E) `--skip-validate` er alt-eller-ingenting — mangler per-check skip-flag (#188).
Folded: #185, #184, #187, #186, #188.

## 29 (A) — mill-merge-in: delegate konflikter og verify-feil til sub-agent
[mill-merge-subagent]

mill-merge-in forventer i dag at Builder leser filer, diagnostiserer og fikser kode-konflikter og verify-feil inline — brenner Builder-kontekst og bryter «lean Builder»-prinsippet. Redesign: spawn dedikert Sonnet implementer sub-agent for konfliktløsning og verify-fix (returnerer kun JSON-verdict til Builder), speil av hvordan mill-go delegerer per-batch implementering (#190).
Folded: #190.

### Layer C

## 12 (C) — Restructure hub junction layout
[[rename-hub-junctions]](proposal-rename-hub-junctions.md) [done]

Rename `.others` → `.portals` (confirmed name), move `.millhouse/wiki` → `.wiki` at cwd root, make `.active` hub-only. Change `.portals` target: instead of pointing to container `portals/` (worktree junctions), point to `wiki/active/<slug>/` for the current task. Simplify `.gitignore` managed block to three glob-only entries (`**/.millhouse/`, `**/.scratch/`, `**/.portals/`). Also consolidate working-data into one task folder.

### Layer D

## 13 (D) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## 15 (D) — Implementer self-spawner reviewer i varm session
[[implementer-self-review]](proposal-implementer-self-review.md)

I dag: Builder dispatcher code-review etter implementer er ferdig → fix-agent starter kaldt (uten kontekst fra implementeringen). Forslag: implementer kaller selv reviewer i samme varme session, og kjører fix-syklus uten Builder-roundtrip. Gir varm kontekst, billigere fix-cycles, krasj-resume mulig. Stor arkitekturell endring i mill-go-modellen.

## 16 (D) — Autonomous bug-fix pipeline (mill-autofix)
[[mill-autofix-bugs]](proposal-mill-autofix-bugs.md)

Single entrypoint in a fresh thread that drains the GitHub bug queue autonomously: fetches open bugs, turns each into a wiki task, then chains mill-spawn / mill-start / mill-plan / mill-go / mill-merge per task. Stuck tasks left [active] for manual continuation. mill-start needs a new --autonomous flag.
