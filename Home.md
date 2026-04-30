# Tasks

## Execution plan

Tasks numbered 1..15 in suggested execution order. Per-task `par-X` tag = parallel-group. Same-group tasks can be run concurrently in separate worktrees with no significant file overlap. Cross-group ordering reflects dependencies / cleanup-before-architecture sequence.

**Phase A — foundations (1–5, all 5 safe in parallel):** small fixes blocking nothing else; can saturate 5 worktrees for max throughput.

**Phase B — subsystem hygiene (6–7, both safe in parallel):** mill-go vs review subsystem are disjoint.

**Phase C — extensions (8, 10, 12, 19):** Within C, conflicts: 8 ↔ 12 on mill-go SKILL.md. Tasks 9 and 11 done; task 10 is unblocked. Task 19 unblocked (task 7 done). Safe triples: {8, 10, 19}, {12, 10, 19}.

**Phase D — architectural (13–15):** 13 (cluster-reviewer) purely additive, safe with anyone in D. 14 ↔ 15 conflict on mill-go SKILL.md + `_implementer_*`. Safe pairs: {13, 14} or {13, 15}.

**Phase E — final (16, 18):** 16 (mill-autofix) needs Phase 8 (wiki-enhance Batch 2) shipped first; 18 (migrate-to-uv) is unblocked (task 11 done).

---

## Bugs

## 6 — par-B — mill-go SKILL.md prose + lock-API + lock-coverage + Builder-oppførsel
[[mill-go-fixes]](proposal-mill-go-fixes.md)

Sju issues sentrert rundt mill-go-flyten: prose-feil i SKILL.md (pseudo-call notasjon, Builder leser source, holistic-asymmetri, feil set_phase-signatur), Builder skriver unødvendig (review-loop wrapper-script og brief-filer som aldri leses), og asymmetriske `_wiki.acquire_lock`/`release_lock` signaturer som forårsaket lock-kaskade i mill-go handoff. Folded: #44 (implementer-brief session_id-placeholder hallusinert) — drop `session_id` fra implementer-brief JSON-shape eller dokumenter som orkestrator-eid. Folded: #38 (mill:cli SKILL.md mangler advarsel om Bash-tool cwd-persistering + parallell-batch cancel-on-first-error) — utvider scope til mill:cli SKILL.md med "Bash cwd-fellen"-seksjon: forby `cd <path> && ...` i parallelle batcher, anbefal `git -C` / absolutt sti. Folded: #49 (bekreftelse av #28 fra bug-1 implementer-tråd: `_tasks_md.set_phase` er `set_phase(text, slug, phase)->text`, ikke `set_phase(home_path, slug, phase)`; krasjer med TypeError som beskrevet). Folded: #51 (bekreftelse av #44 fra bug-1 implementer-tråd: implementer kan ikke vite egen session_id, sender placeholder-strenger; harmless i dag siden Builder bruker `returned_session` fra `_implementer_sonnet.run`, men footgun for fremtidig kode). Folded: 2026-04-28-funn — `_wiki.sync_pull` og `_wiki.write_commit_push` tar IKKE wiki-låsen selv; to parallelle wiki-operasjoner (mill-go state-write i worktree A + mill-spawn fra hub) racer på FETCH_HEAD og krasjer med "Cannot fast-forward to multiple branches". Coverage-bug i lock-modellen — komplementerer #27 sin signatur-bug. Fix: la helpers selv ta/slippe låsen, callers slipper å huske det. Folded: #55 (mill-start SKILL.md Entry step 1 prose `wiki.sync_pull()` fristet til `cd .millhouse/wiki && git pull`; brudd på CLAUDE.md path-invariants) — samme bug-klasse som #15 men i mill-start; fix-audit dekker mill-start, mill-plan og mill-go. Folded: #61 (tredje bekreftelse av #28/#49 — mill-go SKILL.md Handoff `_tasks_md.set_phase(home_path, slug, "done")` krasjer med TypeError fra worktree-sibling-audit-run 2026-04-28; nå sett i tre uavhengige tråder). Folded: #65+#67 (mill-plan SKILL kaller `_status.update_field('plan',...)` men `status-discussing.md`-template mangler `plan:`-nøkkel → ValueError; `update_field` kan kun oppdatere eksisterende nøkler, ikke inserte nye. Fix: legg til `plan:` og `discussion:` i template OG/ELLER gjør update_field til upsert). Folded: #69 (mill-plan SKILL.md Phase: Plan Review gir selvmotsigende instruks for å flippe `approved:true` — sier både «kall `_status.update_field`» OG «via direct Edit», med parentetisk presisering om at feltet er i `00-overview.md` ikke `status.md`. Fix: velg én tilnærming og dokumenter entydig; anbefalt: direct Edit av fenced yaml i `00-overview.md`). Folded: #71 (fjerde sighting av #44/#51 — implementer JSON `session_id` er implementer-valgt streng, ikke builder UUID; harmless i dag men footgun for fremtidig kode). Folded: #72 (mill-go builder lock frigis etter `mill-self-report` i stedet for FØR — lock holdes over hele auto-report/auto-merge-sekvensen. Fix: frigjør lock umiddelbart etter state-write + Home.md-flip, før auto_report/auto_merge invokasjoner). Folded: #74 (mill-go kaller review-scripts relativt worktree `PROJECT_ROOT` i stedet for installert plugin-cache — self-referensiell feil når en task renamer disse scriptene. Brudd på CLAUDE.md «Plugin scripts reference ${CLAUDE_PLUGIN_ROOT}». Fix: resolve review-script-path via plugin cache). Foldet: cache-TTL-forsterking av Lean Builder-regelen — #16-fix skal inkludere eksplisitt forbud: «Builder leser ALDRI .py-script, verken for signaturoppslag eller verifikasjon» med cache-kostnad som begrunnelse (5-min TTL gjør at hvert .py-script Builder leser koster write-price ved neste turn; SCRIPTS.md i task 18 er den strukturelle løsningen som eliminerer triggeren). Folded: #76 (femte sighting av #28/#49/#61 — `_tasks_md.set_phase(home_path, slug, "done")` krasjer med TypeError; observert i NORCE-DrillingAndWells/Models-repo; ny vinkel: set_phase bør alternativt akseptere Path og håndtere I/O internt). Folded: #81 (Builder leser hjelpemoduler unødvendig — signaturer mangler i SKILL.md). Folded: #82 (stale lock ved uncaught exception — trengs context-manager API). Folded: #88 (ingen transient-retry-sti for subprocess-krasj i mill-go). Folded: #89 (session_id hallusinert i JSON-rapport, nok en sighting). Folded: #91 (Builder sender HTML-kommentar fra implementer-brief — _render striper ikke). Folded: #92 (implementer-brief report-shape og git-commit-skill protocol håndheves ikke). Folded: #97 (git-commit skill er ikke nåbar — Skill-tool mangler fra run_implementer → codeguide-update kjøres aldri).

## 19 — par-C — Surface deleted/renamed refs to reviewer prompt
[[review-deleted-refs]](proposal-review-deleted-refs.md)

`resolve_ref_paths` silently skips files deleted or renamed by a prior batch, emitting only a stderr warning. Reviewer proceeds without context about the missing files and cannot flag stale plan references. Fix: when a referenced path is not found AND is not in the plan's Creates-union, include an explicit note in the reviewer prompt: «Følgende plan-refererte filer ble ikke funnet — kan ha blitt omdøpt/slettet av en tidligere batch: [liste]». Complements #60 (suppress false-positive warnings for Creates) from the opposite direction. Depends on task 7 for the creates_union helper. Folded: #77 (millpy-review-code: observed in NORCE-DrillingAndWells/Models, branch collapse-rediscretization-trio). Folded: #78 (millpy-review-code.py hard-failer på batch-plan-refs med omdøpte CLI-scripts — auto-detect millpy-variant eller bedre feilmelding).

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

## 10 — par-C — Plan-template format-forbedringer (conflicts with 9)
[[plan-template-quality]](proposal-plan-template-quality.md)

Tre forbedringer i plan-template og mill-plan: batch-nummer i `depends-on` og overview (#17), skille `Reads:`/`Modifies:` overlapp ved å rename til `Context:`/`Edits:`/`Creates:` (#33), og krev stabile identifikatorer (funksjonnavn) i Requirements i stedet for vag prosa (#32).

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

## 20 — par-C — Review subprocess: holistic timeout, ERROR-only retry, mid-round resume
[[review-execution-infra]](proposal-review-execution-infra)

Six issues around review subprocess execution quality. Separate holistic timeout config (holistic prompts are 2-3× larger than per-batch); fix SIGTERM not reliably killing claude.CMD on Windows (~200s overshoot); add mid-round resume (skip already-completed per-batch reviews on restart); add ERROR-only-aggregate retry path to mill-plan SKILL.md; surface rate-limit info from CLI failures instead of empty stderr. Folded: #80 (holistic_timeout config), #83 (bulk_timeout 600s too tight default), #84 (no guidance for ERROR-only aggregate verdict), #86 (subprocess timeout overshoots on Windows), #87 (no mid-round resume path), #93 (CLI failures surface as empty stderr).

## 21 — par-C — Review-code: configurable holistic effort + diff-scoping via start_sha
[[review-code-enhancements]](proposal-review-code-enhancements)

Two review-code improvements. (1) Holistic reviewer hardcodes --effort max — on token-rich tasks this is the single most expensive call and first to trip rate-limit; add review.code.holistic_effort config key (default max) with optional auto-fallback on LLMRateLimitError. (2) Per-batch reviewer bundles full files instead of git diff hunks, making per-batch prompts nearly as large as holistic; use git diff start_sha..HEAD for files where change is <25% of file size (review.code.diff_scope_threshold). Folded: #95 (holistic effort hardcoded), #96 (per-batch not scoped via start_sha).

## 22 — par-A — mill-merge: auto-switch to PR path on branch-protection rejection
[[mill-merge-pr-fallback]](proposal-mill-merge-pr-fallback)

When mill-merge's direct-path git push is rejected by branch protection, it halts with a fatal error and leaves an orphaned local squash commit. Fix: detect rejection language in push output, soft-reset the local squash, and switch to the existing PR path (push child branch, gh pr create, set pr-pending phase). Also add a commented git: stanza to the default wiki/config.yaml template so operators know require-pr-to-base exists. Folded: #90.

## 23 — par-C — Plan reviewer: detect self-applying layout changes that strand in-flight state
[[plan-reviewer-self-apply]](proposal-plan-reviewer-self-apply)

Plan reviewer approved a container-restructure plan that retargeted wiki/config.yaml paths in batch 03 and gated migration on no-in-flight tasks in batch 05 — the task was itself in-flight and immediately stranded its own state. mill-go had to manually bootstrap the transition. Fix: add reviewer rule to scan for wiki/config.yaml paths: mutations cross-checked against halt-on-in-flight migration logic; flag if both present without an explicit bootstrap card. Folded: #94.

## 24 — par-A — mill-fold-issues: skill for triaging + folding GitHub issues into wiki tasks
[[mill-fold-issues]](proposal-mill-fold-issues)

Recurring operation: fetch all open GitHub issues, classify each as (a) fold into existing task, (b) create new task, or (c) close as fixed-in-done-task. Currently done manually in each session from scratch. A dedicated skill (SKILL.md + optional Python helper) would encode the judgment rules, the mechanics of appending fold notes to Home.md and proposal files, running mill-add for new tasks, and closing GH issues with comments. Must skip any task currently marked [active].
