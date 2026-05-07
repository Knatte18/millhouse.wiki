# Tasks

## Execution plan

Same-layer tasks safe in parallel (no significant file overlap).

**Layer A — nye:**
24 (mill-misc-fixes), 26 (auto-report-auto-submit), 27 (prune-millhouse)

**Layer C:**
12 (rename-hub-junctions) [active]

**Layer D — etter Layer C:**
13 (cluster-reviewer, additiv), 14 eller 15 (velg én; konflikt med hverandre). 16 (mill-autofix).

---

### Layer A

## 24 (A) — mill-misc-fixes
[mill-misc-fixes] [active]

Fire småfeil samlet: (A) `plan-batch.md` template bruker fortsatt `Reads:`/`Modifies:` men validator forventer `Context:`/`Edits:`/`Creates:` — alle `mill-plan`-kjøringer feiler med 18 valideringsfeil (#179); (B) `$CLAUDE_PLUGIN_ROOT` ekspanderes ikke i Bash-subshell på Windows — SKILL.md bruker `${CLAUDE_PLUGIN_ROOT}`-formen som feiler med "a value is required for '--project'" (#177); (C) rate-limit-feil fra Claude CLI logger tom feilmelding — `ERROR: claude rate-limited (exit 1): ` uten innhold; stderr ikke fanget (#175); (D) Monitor-tool i mill-go kjører bash, ikke PowerShell — PS-syntaks gir exit 127 uten varsel (#180).
Folded: #179, #177, #175, #180.

## 26 (A) — auto-report-auto-submit
[auto-report-auto-submit]

Når `auto_report: true` skal sesjonen rapportere alle funn automatisk uten å vente på brukerbekreftelse. I dag: sesjonen reflekterer og foreslår issues → manuell godkjenning per funn. Ønsket: oppdager issue → oppretter GitHub issue direkte (#176).
Folded: #176.

## 27 (A) — Prune unused skills and scripts
[prune-millhouse]

Audit og fjern ubrukte skills og tilhørende scripts fra `plugins/mill/`. Kandidater: `mill-list` (dekket av `mill-status`), `mill-fetch-issues` (tynn wrapper; erstattet av `mill-ghissues-to-tasks`), `git-clone` (bare-clone-strategi abandonert), `mill-claim` (dekket av `mill-spawn`), `mill-worktree` (generisk worktree-mgmt uten wiki-integrasjon). Per kandidat: verifiser ingen kryssreferanser, slett SKILL.md-folder og tilhørende scripts, oppdater `SKILLS.md`. Kjør unit-testene til slutt.

### Layer C

## 12 (C) — Restructure hub junction layout
[[rename-hub-junctions]](proposal-rename-hub-junctions.md) [active]

Rename `.others` → `.portals` (confirmed name), move `.millhouse/wiki` → `.wiki` at cwd root, make `.active` hub-only. Change `.portals` target: instead of pointing to container `portals/` (worktree junctions), point to `wiki/active/<slug>/` for the current task. Simplify `.gitignore` managed block to three glob-only entries (`**/.millhouse/`, `**/.scratch/`, `**/.portals/`). Also consolidate working-data into one task folder.

### Layer D

## 13 (D) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## 14 (D) — Holistic-fix agent for cross-batch funn (conflicts with 15)
[[holistic-fix-agent]](proposal-holistic-fix-agent.md) [done]

Holistic review-funn er per definisjon cross-batch — ingen enkelt batch-implementer eier dem (e.g. "tre filer i tre batches dupliserer samme helper"). I dag: mill-go surface-er funn til bruker manuelt på REQUEST_CHANGES — nullifiserer automasjonsgevinsten. Forslag: ny holistic-fix-agent som kan fikse på tvers. Runtime-analysen i #26 viser at fix-sykler er 35% av total kjøretid og er dominerende kostnad.

## 15 (D) — Implementer self-spawner reviewer i varm session (conflicts with 14)
[[implementer-self-review]](proposal-implementer-self-review.md)

I dag: Builder dispatcher code-review etter implementer er ferdig → fix-agent starter kaldt (uten kontekst fra implementeringen). Forslag: implementer kaller selv reviewer i samme varme session, og kjører fix-syklus uten Builder-roundtrip. Gir varm kontekst, billigere fix-cycles, krasj-resume mulig. Stor arkitekturell endring i mill-go-modellen.

## 16 (D) — Autonomous bug-fix pipeline (mill-autofix)
[[mill-autofix-bugs]](proposal-mill-autofix-bugs.md)

Single entrypoint in a fresh thread that drains the GitHub bug queue autonomously: fetches open bugs, turns each into a wiki task, then chains mill-spawn / mill-start / mill-plan / mill-go / mill-merge per task. Stuck tasks left [active] for manual continuation. mill-start needs a new --autonomous flag.
