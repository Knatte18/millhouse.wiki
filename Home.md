# Tasks

## Execution plan

Tasks numbered 1..15 in suggested execution order. Per-task `par-X` tag = parallel-group. Same-group tasks can be run concurrently in separate worktrees with no significant file overlap. Cross-group ordering reflects dependencies / cleanup-before-architecture sequence.

**Phase A — foundations (1–5, all 5 safe in parallel):** small fixes blocking nothing else; can saturate 5 worktrees for max throughput.

**Phase B — subsystem hygiene (6–7, both safe in parallel):** mill-go vs review subsystem are disjoint.

**Phase C — extensions (8–12, 19):** 11 (container-restructure) is parallel-safe with everyone in C. Within C, conflicts: 8 ↔ 12 on mill-go SKILL.md; 9 ↔ 10 on mill-plan SKILL.md. Task 19 follows task 7 (needs creates_union fix from #60); otherwise parallel-safe with all of C. Safe parallel triples: {8, 9, 11}, {8, 10, 11}, {12, 9, 11}, {12, 10, 11}.

**Phase D — architectural (13–15):** 13 (cluster-reviewer) purely additive, safe with anyone in D. 14 ↔ 15 conflict on mill-go SKILL.md + `_implementer_*`. Safe pairs: {13, 14} or {13, 15}.

**Phase E — final (16, 18):** 16 (mill-autofix) needs Phase 8 (wiki-enhance Batch 2) shipped first; 18 (migrate-to-uv) touches every invocation line and bør sekvenseres etter bug 11 (container-restructure).

---

## Bugs

## 6 — par-B — mill-go SKILL.md prose + lock-API + lock-coverage + Builder-oppførsel
[[mill-go-fixes]](proposal-mill-go-fixes.md)

Sju issues sentrert rundt mill-go-flyten: prose-feil i SKILL.md (pseudo-call notasjon, Builder leser source, holistic-asymmetri, feil set_phase-signatur), Builder skriver unødvendig (review-loop wrapper-script og brief-filer som aldri leses), og asymmetriske `_wiki.acquire_lock`/`release_lock` signaturer som forårsaket lock-kaskade i mill-go handoff. Folded: #44 (implementer-brief session_id-placeholder hallusinert) — drop `session_id` fra implementer-brief JSON-shape eller dokumenter som orkestrator-eid. Folded: #38 (mill:cli SKILL.md mangler advarsel om Bash-tool cwd-persistering + parallell-batch cancel-on-first-error) — utvider scope til mill:cli SKILL.md med "Bash cwd-fellen"-seksjon: forby `cd <path> && ...` i parallelle batcher, anbefal `git -C` / absolutt sti. Folded: #49 (bekreftelse av #28 fra bug-1 implementer-tråd: `_tasks_md.set_phase` er `set_phase(text, slug, phase)->text`, ikke `set_phase(home_path, slug, phase)`; krasjer med TypeError som beskrevet). Folded: #51 (bekreftelse av #44 fra bug-1 implementer-tråd: implementer kan ikke vite egen session_id, sender placeholder-strenger; harmless i dag siden Builder bruker `returned_session` fra `_implementer_sonnet.run`, men footgun for fremtidig kode). Folded: 2026-04-28-funn — `_wiki.sync_pull` og `_wiki.write_commit_push` tar IKKE wiki-låsen selv; to parallelle wiki-operasjoner (mill-go state-write i worktree A + mill-spawn fra hub) racer på FETCH_HEAD og krasjer med "Cannot fast-forward to multiple branches". Coverage-bug i lock-modellen — komplementerer #27 sin signatur-bug. Fix: la helpers selv ta/slippe låsen, callers slipper å huske det. Folded: #55 (mill-start SKILL.md Entry step 1 prose `wiki.sync_pull()` fristet til `cd .millhouse/wiki && git pull`; brudd på CLAUDE.md path-invariants) — samme bug-klasse som #15 men i mill-start; fix-audit dekker mill-start, mill-plan og mill-go. Folded: #61 (tredje bekreftelse av #28/#49 — mill-go SKILL.md Handoff `_tasks_md.set_phase(home_path, slug, "done")` krasjer med TypeError fra worktree-sibling-audit-run 2026-04-28; nå sett i tre uavhengige tråder). Folded: #65+#67 (mill-plan SKILL kaller `_status.update_field('plan',...)` men `status-discussing.md`-template mangler `plan:`-nøkkel → ValueError; `update_field` kan kun oppdatere eksisterende nøkler, ikke inserte nye. Fix: legg til `plan:` og `discussion:` i template OG/ELLER gjør update_field til upsert). Folded: #69 (mill-plan SKILL.md Phase: Plan Review gir selvmotsigende instruks for å flippe `approved:true` — sier både «kall `_status.update_field`» OG «via direct Edit», med parentetisk presisering om at feltet er i `00-overview.md` ikke `status.md`. Fix: velg én tilnærming og dokumenter entydig; anbefalt: direct Edit av fenced yaml i `00-overview.md`). Folded: #71 (fjerde sighting av #44/#51 — implementer JSON `session_id` er implementer-valgt streng, ikke builder UUID; harmless i dag men footgun for fremtidig kode). Folded: #72 (mill-go builder lock frigis etter `mill-self-report` i stedet for FØR — lock holdes over hele auto-report/auto-merge-sekvensen. Fix: frigjør lock umiddelbart etter state-write + Home.md-flip, før auto_report/auto_merge invokasjoner). Folded: #74 (mill-go kaller review-scripts relativt worktree `PROJECT_ROOT` i stedet for installert plugin-cache — self-referensiell feil når en task renamer disse scriptene. Brudd på CLAUDE.md «Plugin scripts reference ${CLAUDE_PLUGIN_ROOT}». Fix: resolve review-script-path via plugin cache). Foldet: cache-TTL-forsterking av Lean Builder-regelen — #16-fix skal inkludere eksplisitt forbud: «Builder leser ALDRI .py-script, verken for signaturoppslag eller verifikasjon» med cache-kostnad som begrunnelse (5-min TTL gjør at hvert .py-script Builder leser koster write-price ved neste turn; SCRIPTS.md i task 18 er den strukturelle løsningen som eliminerer triggeren). Folded: #76 (femte sighting av #28/#49/#61 — `_tasks_md.set_phase(home_path, slug, "done")` krasjer med TypeError; observert i NORCE-DrillingAndWells/Models-repo; ny vinkel: set_phase bør alternativt akseptere Path og håndtere I/O internt).

## 7 — par-B — Bug-rydding i review-subsystem
[[review-bugs]](proposal-review-bugs.md) [active]

Fem bugs i review-subsystemet: round-counter er slug-globalt i stedet for per-batch i både mill-review-plan.py og mill-review-code.py, `verify: null` tolkes som filsti `<hub>/none`, og bulk-reviewer hevder bulket fil er "not provided" (samme symptom i plan- og code-review). #20 lukkes som duplikat av #7 (per egen kommentar). Folded: #41 (mill-review-plan.py path-resolution + silent skip) og #43 (`_review_common.resolve_ref_paths` dropper `wiki/...` referanser i cards) — felles fix: silent-skip → hard-fail på alle tre review-scripts. Folded: #50 (bekreftelse av #21 fra bug-1 implementer-tråd 2026-04-28; nytt angle: mill-go SKILL.md "Crash-recovery check" forventer per-batch round-N i fil-navn, men CLI skriver global N — crash-recovery vil MISS filen og re-fyre reviewer ved restart mid-batch). Folded: #62 (tredje bekreftelse av per-slug-vs-per-batch round-counter mismatch; observert i worktree-sibling-audit mill-go-run, batch integration-regression-test fikk r2-fil ved første review fordi tidligere batch hadde brent r1). Folded: #60 (komplementerer #41 — mill-review-plan.py emitterer noisy "referenced path not found" warnings for plan-internal Creates og cross-batch Reads; falske positiver dekker over ekte planning-feil. Fix: pre-compute `creates_union` og suppress warning når path er i union; emitt kun for genuint manglende paths). Folded: #63 (fjerde sighting av per-slug round-counter mismatch + ny vinkel: caps-sjekken bruker også global teller så holistic feiler med "Round 4 exceeds max 3" etter 3 per-batch-rounds. Fix: scope counter by `(review_type, batch_name | "holistic")` både i `_review_common.discover_round` OG i rounds-cap-sjekken `_review_code.run`).

## 19 — par-C — Surface deleted/renamed refs to reviewer prompt
[[review-deleted-refs]](proposal-review-deleted-refs.md)

`resolve_ref_paths` silently skips files deleted or renamed by a prior batch, emitting only a stderr warning. Reviewer proceeds without context about the missing files and cannot flag stale plan references. Fix: when a referenced path is not found AND is not in the plan's Creates-union, include an explicit note in the reviewer prompt: «Følgende plan-refererte filer ble ikke funnet — kan ha blitt omdøpt/slettet av en tidligere batch: [liste]». Complements #60 (suppress false-positive warnings for Creates) from the opposite direction. Depends on task 7 for the creates_union helper. Folded: #77 (millpy-review-code: observed in NORCE-DrillingAndWells/Models, branch collapse-rediscretization-trio).

## 12 — par-C — Implementer dispatch-CLI + Agent-resume fix (conflicts with 8)
[[dispatch-cli-and-resume]](proposal-dispatch-cli-and-resume.md)

Ny `mill-run-batch.py` (eller tilsvarende) som kapsler 10-stegs implementer-dispatch så Builder slipper ad-hoc Python (#18). Og fix for at Agent-tool-dispatch ikke støtter `resume=True` — fix-syklus krasjer i dag (#23).

## Enhancements

## 4 — par-A — Codeguide seed for the hub repo
[[codeguide-seed]](proposal-codeguide-seed.md)

One-shot /codeguide-setup + /codeguide-generate run to seed the hub's _codeguide/ tree. Deferred until mill-go can orchestrate its first real task — the codeguide plugin is already shipped, only the seeding remains.

## 5 — par-A — mill-bg.py: project-lokal backgrounding
[[mill-bg-helper]](proposal-mill-bg-helper.md)

Bash-tool's `run_in_background: true` skriver stdout/stderr til `AppData\Local\Temp\claude\<session>\tasks\<id>.output` — bryter mill:conversation-regelen om at ephemerals hører til `.scratch/`. Ny `mill-bg.py` som wrapper en prosess og skriver output til `.scratch/<slug>.output`.

## 8 — par-C — Wiki-enhance: small wiki cleanups (conflicts with 12)
[[wiki-enhance]](proposal-wiki-enhance.md)

Three narrow wiki improvements: (1) wiki/config.yaml dead-key cleanup (#13) + redundant implementer-key consolidation (#12) + .md-suffix on proposal-links (stops the recurring manual-patching pain since no script writes the suffix today), (2) make bugs/enhancements section split in tasks.md a permanent contract with auto-classification in mill-ghissues-to-tasks (unblocks mill-autofix-bugs), (3) push wiki only at batch-completion (#34) to reduce 40+ commits per task to ~one per batch. Folded: #46 (mill-spawn merge-flow `prompt_merged_entry` ber bruker skrive body line-by-line via stdin i stedet for å auto-konstruere fra source-taskenes summary + proposal-content) — relatert UX-fix på samme task-creation-flyt som Batch 2 berører; auto-build body fra source proposals, åpne `$EDITOR` for redigering. Layout/junction-restructure og move av working state ut av wiki onto task branches lever nå i separat container-restructure task.

## 9 — par-C — Round-cap CLI + konvergensregel + pre-validator (conflicts with 10)
[[review-flow-control]](proposal-review-flow-control.md)

Tre forbedringer i plan-review-flyten: `--max-rounds N` flag i de tre review-script (#4), dokument 0-BLOCKING konvergensregel i mill-plan SKILL.md (#6), og statisk pre-review validator som fanger mekaniske NITs før LLM-reviewer kalles (#10). Folded: #39 (mill-start SKILL.md kaller review-script med ikke-eksisterende `--slug`/`--round` flags) — fix sammen med argparse-utvidelsen. Folded: #48 (samme mønster som #39: mill-start SKILL.md prescribes `--slug/--round` på `mill-review-discussion.py`, scriptet aksepterer ingen args og krasjer; fix-valg: drop fra SKILL.md prose ELLER add accept-and-ignore i argparse). Folded: #59 (tredje bekreftelse av #39/#48 fra worktree-sibling-audit-run 2026-04-28). Folded: 2026-04-28-funn — `_review_plan.run()` har ingen per-batch state across rounds; globber alle `??-*.md` filer hver runde og fyrer review for hver, uavhengig av at en batch kanskje har APPROVE'd i forrige runde. Pluss holistic på toppen. Sløs (~2× LLM-kostnad). Fix: les status.md (eller scratch-fil) for å hoppe over allerede-approved batcher, force-re-review hvis batch-content endret seg. Sjekk samme mønster i `_review_code.run`; bundle hvis det er der. Folded: #64 (fjerde sighting av #39/#48/#59 — mill-start SKILL.md `--slug/--round` flags avvist av CLI; høy fix-prioritet). Folded: #66 (mill-plan non-progress sjekk tvetydig når begge runder har tom Pushed Back — to tomme sett teknisk identiske men signaliserer «fikset alt», ikke «stuck». Fix: skip sjekken når siste rundes Pushed Back er tom; legg til presisering i SKILL.md ved konvergensregel-seksjonen). Folded: #68 (mill-review-plan.py: ingen flag for å hoppe over per-batch reviews og kun kjøre holistic. Forslag: legg til `--holistic-only` + `--no-holistic`; bundle i Batch 1 med `--max-rounds N`).

## 10 — par-C — Plan-template format-forbedringer (conflicts with 9)
[[plan-template-quality]](proposal-plan-template-quality.md)

Tre forbedringer i plan-template og mill-plan: batch-nummer i `depends-on` og overview (#17), skille `Reads:`/`Modifies:` overlapp ved å rename til `Context:`/`Edits:`/`Creates:` (#33), og krev stabile identifikatorer (funksjonnavn) i Requirements i stedet for vag prosa (#32).

## 11 — par-C — Container layout overhaul + cwd-as-hub everywhere + gitignore-split
[[container-restructure]](proposal-container-restructure.md)

Restructure the container layout for mill-managed projects: every worktree (including the main one, named after the repo) lives in <container>/wts/, with a portals/ sibling holding junctions to all worktrees and a per-worktree .others junction pointing back. Working state (reviews/, discussion.md, plan/, status.md) moves OUT of the wiki and ONTO the task branch in the hub repo — preserved in git history, removed before squash-merge so parent stays clean. Wiki shrinks to just tasks.md + proposal-*.md + _Sidebar.md + config.yaml. Five batches: wts/+main-rename, portals/+.others, move-state-to-branch, update-cross-worktree-consumers, docs+migration. Drives the design discussions from 2026-04-27/28. Folded: #53 (mill-setup must operate relative to cwd, not git rev-parse --show-toplevel; downstream consumer NORCE-DrillingAndWells/Models hit dette når mill installeres i subfolder av eksisterende repo — bug 11 omskriver hub-form-detection allerede). Folded: #54 (mill-managed .gitignore block plasserer /-anchored entries i feil .gitignore; tett koblet til #53 — split blocken i to lokasjoner: globs til repo-root, anchored til cwd-hub). Folded: 2026-04-28-funn — samme cwd-vs-toplevel-feil i mill-spawn (`.millhouse/`, `.vscode/`, `.active` plasseres i nye worktrees ved git toplevel, ikke ved cwd-equivalent path) OG i mill-vscode (åpner VS Code i worktree-root, ikke i cwd-equivalent). Utvider scope: ALLE mill-scripts må bruke cwd-as-hub, ikke bare mill-setup. Single helper `_paths.resolve_hub_relative_path` brukt av mill-spawn, mill-claim, mill-cleanup, mill-merge, mill-status, mill-list, mill-inspect, mill-vscode, mill-terminal. Folded: 2026-04-28 mill-spawn skipper hardlinks helt (worktrees får ikke `tasks.md` hardlink) — mill-spawn.py:197 leser kun `read_junctions`, ikke `read_hardlinks`. Faktorer ut til delt `_setup.create_hub_links`-helper brukt av både mill-setup Phase 4.5 og mill-spawn. Side-bug oppdaget: hub/tasks.md er heller ikke hardlinket lenger (skadet av filter-repo + mill-setup idempotency-skip) — fix idempotency-sjekken til å oppdage "exists but not hardlinked" i samme slengen. Folded: spawn-inplace — `mill-spawn --inplace` eller `mill-claim`-sibling for in-place checkout uten worktree-mappe; samme wiki-side-flyt, `git checkout -b` i stedet for `git worktree add`, hopper over VS Code-farge og junction-setup; åpne spørsmål: flag vs eget script, håndtering av uncommitted changes, mill-merge/mill-abandon branch-cleanup uten worktree.

## 13 — par-D — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## 14 — par-D — Holistic-fix agent for cross-batch funn (conflicts with 15)
[[holistic-fix-agent]](proposal-holistic-fix-agent.md)

Holistic review-funn er per definisjon cross-batch — ingen enkelt batch-implementer eier dem (e.g. "tre filer i tre batches dupliserer samme helper"). I dag: mill-go surface-er funn til bruker manuelt på REQUEST_CHANGES — nullifiserer automasjonsgevinsten. Forslag: ny holistic-fix-agent som kan fikse på tvers. Runtime-analysen i #26 viser at fix-sykler er 35% av total kjøretid og er dominerende kostnad.

## 15 — par-D — Implementer self-spawner reviewer i varm session (conflicts with 14)
[[implementer-self-review]](proposal-implementer-self-review.md)

I dag: Builder dispatcher code-review etter implementer er ferdig → fix-agent starter kaldt (uten kontekst fra implementeringen). Forslag: implementer kaller selv reviewer i samme varme session, og kjører fix-syklus uten Builder-roundtrip. Gir varm kontekst, billigere fix-cycles, krasj-resume mulig. Stor arkitekturell endring i mill-go-modellen.

## 16 — par-E — Autonomous bug-fix pipeline (mill-autofix)
[[mill-autofix-bugs]](proposal-mill-autofix-bugs.md)

Single entrypoint invoked in a fresh thread that drains the GitHub bug queue and fixes them autonomously: fetches open bugs (label-filtered, skips enhancements), turns each into a wiki task with auto-derived slug + verbatim issue body as proposal, then chains mill-spawn / mill-start (autonomous mode — needs new flag) / mill-plan / mill-go / mill-merge per task. Stuck tasks left as [active] for manual continuation. Reports summary to .scratch/autofix-report.md. Dependencies: mill-start needs an --autonomous mode that skips clarifying questions; _gh_issues.fetch needs a label_filter param. Open questions on grouping aggressiveness, killswitch, and cost cap. Depends on (8) wiki-enhance Batch 2.

## 18 — par-E — Migrate Python invocation to `uv run`
[[migrate-to-uv]](proposal-migrate-to-uv.md)

Bytt fra `python plugins/mill/scripts/mill-X.py` (~100–200ms oppstart på Windows) til `uv run plugins/mill/scripts/mill-X.py` (~10ms). Lav-risiko: uv kjører eksisterende Python-kode uten endring. Legg til `pyproject.toml` for venv/dependency-håndtering, oppdater alle SKILL.md prose-eksempler, shortcut-wrappers, tester. Sekundær gevinst: fjerner PYTHONPATH-trikset som er kilde til recurring PowerShell-vs-Bash-friction (#35). Blir særlig relevant hvis mill noen gang beveger seg mot subprocess-CLI-arkitektur (jf. ports-and-adapters-diskusjonen 2026-04-28). Sekvenser etter bug 17 (rename) og bug 11 (container-restructure) for å unngå overlappende invocation-endringer. Foldet: #70 (alle SKILL.md call-shapes ut av sync med ekte helper-signaturer — fire TypeErrors i én run; fikses naturlig i same sweep som uv-migreringen berører alle invocation-linjer og SKILL.md-prosa). Foldet: SCRIPTS.md referansedok — lister alle millpy-*.py CLI-signaturer så CC kan slå opp signatur uten å lese .py-kildekode; genereres fra --help-output.
