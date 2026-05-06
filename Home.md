# Tasks

## Execution plan

Same-layer tasks safe in parallel (no significant file overlap).

**Layer A — nye:**
21 (mill-cleanliness-gate-fixes), 22 (skill-md-fixes-2), 23 (mill-infra-bugfix-batch)

**Layer B:**
10 (plan-template-quality) [active], 11 (review-code-enhancements) [pending mill-merge]

**Layer C — etter Layer B:**
12 (rename-hub-junctions)

**Layer D — etter Layer B:**
13 (cluster-reviewer, additiv), 14 eller 15 (velg én; konflikt med hverandre). 16 (mill-autofix).

Note: Task 23 (`_yaml_writer.quote_scalar` fix) overlapper med endringer i task 11's branch — kjør mill-merge for 11 først, eller ta 23 etter 11.

---

### Layer A

## 21 (A) — mill-go cleanliness gate fixes
[mill-cleanliness-gate-fixes] [done]

mill-go cleanliness gate har 3 relaterte defekter: (A) `git status --porcelain` flagger untracked-dirs som dirty (#166); (B) APPROVE-path lar nye `reviews/*.md` stå untracked → false-positive på neste batch (#165); (C) mill-plan committer aldri sine egne review-outputs → worktree skitten ved mill-go entry (#170). Fix: gate bruker `--untracked-files=no` eller filtrerer `??`-linjer og ekskluderer `reviews/`; APPROVE committer review-fila ved siden av `status.md`; mill-plan committer `reviews/` før handoff.
Folded: #170, #166, #165.

## 22 (A) — SKILL.md round-2 fixes
[skill-md-fixes-2] [done]

Round 2 etter task 17. (A) mill-plan SKILL.md step-1.5 fix-table mangler `wiki-config-mutation`-rad — pek på `--skip-validate` for provably-unused-key removals med påkrevd justification i fixer-rapport (#164); (B) "never passes --skip-validate"-linja motsier validator-meldingen — løs i favør av kontekstuell bruk (#169); (C) mill-start SKILL.md dokumenterer `_paths.resolve_git_root(Path.cwd())` (zero positional args) og `_wiki.sync_pull(wiki_path, slug=...)` (no slug kwarg) — begge raiser TypeError ved første kjøring (#163).
Folded: #169, #164, #163.

## 23 (A) — mill infra bugfix-batch
[mill-infra-bugfix-batch] [active]

Fire urelaterte småbugger samlet: (A) `_yaml_writer.quote_scalar` line-wrapper lange Windows-paths via `yaml.safe_dump` default 80-char width → korrupt Batches YAML — fix: `width=float("inf")` (#159); (B) millpy-implement sin doble `set_batch_field` lar status.md stå halvskrevet på fail — fix: én read-modify-write (#160); (C) `commit_sha`-format inkonsistent (40-char vs 7-char) i JSON-rapport — fix via eksplisitt `git rev-parse HEAD` (#168); (D) millpy-bg.py bruker deprecated `datetime.utcnow()` — fix: `datetime.now(datetime.UTC)` (#156). #167 lukket som dup av #156.
Folded: #159, #160, #168, #156, #167.

### Layer B

## 10 (B) — Plan-template format-forbedringer
[[plan-template-quality]](proposal-plan-template-quality.md) [done]

Tre forbedringer i plan-template og mill-plan: (A) alle batches nummereres; i `depends-on` brukes nummeret, ikke navn; i oversikten står nummeret først, deretter tittel (#17); (B) skille `Reads:`/`Modifies:` overlapp ved å rename til `Context:`/`Edits:`/`Creates:` (#33); (C) krev stabile identifikatorer (funksjonnavn) i Requirements i stedet for vag prosa (#32).

## 11 (B) — Review-code: configurable holistic effort + diff-scoping via start_sha
[[review-code-enhancements]](proposal-review-code-enhancements.md) [pending mill-merge]

Three review-code improvements: (1) make holistic reviewer effort configurable (currently hardcodes `--effort max`, first to trip rate-limit on large tasks); (2) scope per-batch prompts to git diff hunks instead of full files where change is small; (3) `_reviewer_sonnetmax_tool.py` spawns a visible console window on Windows — fix: `creationflags=subprocess.CREATE_NO_WINDOW`.
Implementation done on branch `review-code-enhancements`; worktree alive; needs `/mill-merge` to land on main.
Folded: #95, #96, #154.

### Layer C

## 12 (C) — Restructure hub junction layout
[[rename-hub-junctions]](proposal-rename-hub-junctions.md) [active]

Rename `.others` → `.portals` (confirmed name), move `.millhouse/wiki` → `.wiki` at cwd root, make `.active` hub-only. Change `.portals` target: instead of pointing to container `portals/` (worktree junctions), point to `wiki/active/<slug>/` for the current task. Simplify `.gitignore` managed block to three glob-only entries (`**/.millhouse/`, `**/.scratch/`, `**/.portals/`). Also consolidate working-data into one task folder.

### Layer D

## 13 (D) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## 14 (D) — Holistic-fix agent for cross-batch funn (conflicts with 15)
[[holistic-fix-agent]](proposal-holistic-fix-agent.md) [active]

Holistic review-funn er per definisjon cross-batch — ingen enkelt batch-implementer eier dem (e.g. "tre filer i tre batches dupliserer samme helper"). I dag: mill-go surface-er funn til bruker manuelt på REQUEST_CHANGES — nullifiserer automasjonsgevinsten. Forslag: ny holistic-fix-agent som kan fikse på tvers. Runtime-analysen i #26 viser at fix-sykler er 35% av total kjøretid og er dominerende kostnad.

## 15 (D) — Implementer self-spawner reviewer i varm session (conflicts with 14)
[[implementer-self-review]](proposal-implementer-self-review.md)

I dag: Builder dispatcher code-review etter implementer er ferdig → fix-agent starter kaldt (uten kontekst fra implementeringen). Forslag: implementer kaller selv reviewer i samme varme session, og kjører fix-syklus uten Builder-roundtrip. Gir varm kontekst, billigere fix-cycles, krasj-resume mulig. Stor arkitekturell endring i mill-go-modellen.

## 16 (D) — Autonomous bug-fix pipeline (mill-autofix)
[[mill-autofix-bugs]](proposal-mill-autofix-bugs.md)

Single entrypoint in a fresh thread that drains the GitHub bug queue autonomously: fetches open bugs, turns each into a wiki task, then chains mill-spawn / mill-start / mill-plan / mill-go / mill-merge per task. Stuck tasks left [active] for manual continuation. mill-start needs a new --autonomous flag.
