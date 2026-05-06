# Tasks

## Execution plan

Same-layer tasks safe in parallel (no significant file overlap).

**✓ done:** mill-go-fixes, review-subsystem-fixes, script-invocation-hygiene, dispatch-cli (1), uv-wrapper-enforce (2), codeguide-improvements (3), mill-setup-wiki-url (4), mill-bg (5), plan-reviewer-self-apply (6), mill-fold-issues (7), skill-api-audit (17), mill-go-infra-fixes (19)

**Layer A — aktive/ny:**
8 (disable-per-batch-reviews) [active], 20 (mill-merge-teardown-fix)

**Layer B — safe i parallell (kjør nå):**
9 (wiki-enhance), 10 (plan-template-quality), 11 (review-code-enhancements) [active]

**Layer C — etter Layer B:**
12 (rename-hub-junctions)

**Layer D — etter Layer B:**
13 (cluster-reviewer, additiv), 14 eller 15 (velg én; konflikt med hverandre). 16 (mill-autofix) etter 9.

---

### Layer A

## 1 (A) — Implementer dispatch-CLI + Agent-resume fix [done]

## 2 (A) — Enforce uv run in .millhouse shortcut wrappers [done]

## 3 (A) — codeguide improvements: sibling placement + --branch flag [done]

## 4 (A) — mill-setup: --from-url for separate wiki repo [done]

## 5 (A) — mill-bg.py: project-lokal backgrounding [done]

## 6 (A) — Plan reviewer: detect self-applying layout changes [done]

## 7 (A) — mill-fold-issues: skill for triaging + folding GitHub issues [done]

## 8 (A) — Disable per-batch reviews (config-driven)
[[disable-per-batch-reviews]](proposal-disable-per-batch-reviews.md) [done]

Permanent off-knapp for per-batch reviews — bare holistic kjører. Krever (A) null-håndtering av `review.plan.batch` i `_review_plan.py`, (B) ny `review.code.per_batch: bool`-key og conditional i mill-go SKILL.md step 6, og (C) doc-kommentarer i `wiki/config.yaml` + template. Default beholdes (per-batch på) for back-compat med andre repoer.

## 17 (A) — SKILL.md API accuracy audit + implementer-brief contract fixes [done]

## 19 (A) — mill-go + scripts infra fixes [done]

## 20 (A) — mill UX-fixes: teardown + spawn-integration
[mill-merge-teardown-fix] [done]

To fixes: (A) mill-merge feiler worktree-removal med "Permission denied" fordi CC-sesjonen kjører fra inne i worktree-katalogen (Windows NTFS-lås) — fix: try/except rundt rm, skip på PermissionError, print `git worktree remove --force <path>` for manuell kjøring (#161); (B) `mill-vscode` og `mill-terminal` skal kalle `mill-spawn` automatisk som første steg — spawn kjøres aldri alene, alltid etterfulgt av én av disse (#162).

### Layer B

## 9 (B) — Wiki-enhance: small wiki cleanups
[[wiki-enhance]](proposal-wiki-enhance.md) [active]

Three narrow wiki improvements: config.yaml dead-key cleanup + redundant key consolidation + .md suffix on proposal-links; make bugs/enhancements section split a permanent contract (unblocks mill-autofix); push wiki only at batch-completion to cut 40+ commits per task to ~one.
Folded: #46.

## 10 (B) — Plan-template format-forbedringer
[[plan-template-quality]](proposal-plan-template-quality.md) [active]

Tre forbedringer i plan-template og mill-plan: (A) alle batches nummereres; i `depends-on` brukes nummeret, ikke navn; i oversikten står nummeret først, deretter tittel (#17); (B) skille `Reads:`/`Modifies:` overlapp ved å rename til `Context:`/`Edits:`/`Creates:` (#33); (C) krev stabile identifikatorer (funksjonnavn) i Requirements i stedet for vag prosa (#32).

## 11 (B) — Review-code: configurable holistic effort + diff-scoping via start_sha
[[review-code-enhancements]](proposal-review-code-enhancements.md) [active]

Three review-code improvements: (1) make holistic reviewer effort configurable (currently hardcodes `--effort max`, first to trip rate-limit on large tasks); (2) scope per-batch prompts to git diff hunks instead of full files where change is small; (3) `_reviewer_sonnetmax_tool.py` spawns a visible console window on Windows — fix: `creationflags=subprocess.CREATE_NO_WINDOW`.
Folded: #95, #96, #154.

### Layer C

## 12 (C) — Restructure hub junction layout
[[rename-hub-junctions]](proposal-rename-hub-junctions.md)

Rename `.others` → `.portals` (confirmed name), move `.millhouse/wiki` → `.wiki` at cwd root, make `.active` hub-only. Change `.portals` target: instead of pointing to container `portals/` (worktree junctions), point to `wiki/active/<slug>/` for the current task. Simplify `.gitignore` managed block to three glob-only entries (`**/.millhouse/`, `**/.scratch/`, `**/.portals/`). Also consolidate working-data into one task folder.

### Layer D

## 13 (D) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## 14 (D) — Holistic-fix agent for cross-batch funn (conflicts with 15)
[[holistic-fix-agent]](proposal-holistic-fix-agent.md)

Holistic review-funn er per definisjon cross-batch — ingen enkelt batch-implementer eier dem (e.g. "tre filer i tre batches dupliserer samme helper"). I dag: mill-go surface-er funn til bruker manuelt på REQUEST_CHANGES — nullifiserer automasjonsgevinsten. Forslag: ny holistic-fix-agent som kan fikse på tvers. Runtime-analysen i #26 viser at fix-sykler er 35% av total kjøretid og er dominerende kostnad.

## 15 (D) — Implementer self-spawner reviewer i varm session (conflicts with 14)
[[implementer-self-review]](proposal-implementer-self-review.md)

I dag: Builder dispatcher code-review etter implementer er ferdig → fix-agent starter kaldt (uten kontekst fra implementeringen). Forslag: implementer kaller selv reviewer i samme varme session, og kjører fix-syklus uten Builder-roundtrip. Gir varm kontekst, billigere fix-cycles, krasj-resume mulig. Stor arkitekturell endring i mill-go-modellen.

## 16 (D) — Autonomous bug-fix pipeline (mill-autofix)
[[mill-autofix-bugs]](proposal-mill-autofix-bugs.md)

Single entrypoint in a fresh thread that drains the GitHub bug queue autonomously: fetches open bugs, turns each into a wiki task, then chains mill-spawn / mill-start / mill-plan / mill-go / mill-merge per task. Stuck tasks left [active] for manual continuation. Depends on task 9 (wiki-enhance); mill-start needs a new --autonomous flag.
