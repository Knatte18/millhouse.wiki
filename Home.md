# Tasks

## Execution plan

Tasks numbered (1..17) in suggested execution order. Each task tagged `[par-X]` for its parallel-group — tasks in the same group can be run concurrently in separate worktrees with **no significant file overlap**. Cross-group ordering is the dependency / cleanup-before-architecture sequence.

**Phase A — foundations (1–5, all 5 safe in parallel):** small fixes blocking nothing else; can saturate 5 worktrees if you want maximum throughput.

**Phase B — subsystem hygiene (6–7, both safe in parallel):** mill-go vs review subsystem are disjoint.

**Phase C — extensions (8–12):** 11 (container-restructure) is parallel-safe with everyone in C. Within C, conflicts: 8 (wiki-enhance) ↔ 12 (dispatch-cli) on mill-go SKILL.md; 9 (review-flow-control) ↔ 10 (plan-template-quality) on mill-plan SKILL.md. Safe parallel triples: {8, 9, 11}, {8, 10, 11}, {12, 9, 11}, {12, 10, 11}.

**Phase D — architectural (13–15):** 13 (cluster-reviewer) is purely additive — safe with anyone in D. 14 (holistic-fix-agent) ↔ 15 (implementer-self-review) conflict on mill-go SKILL.md + `_implementer_*`. Safe parallel pairs: {13, 14} or {13, 15}.

**Phase E — final (16, 17):** 16 (mill-autofix) needs Phase 8 (wiki-enhance Batch 2) shipped first; 17 (rename-scripts-to-millpy) touches every script and must run alone.

Done: (was bug 1) mill-merge-parent-fallback. (was bug 6) mill-setup-skill-bash.

---

## Bugs

## (1) [par-A] YAML-quoting i alle writers
[[yaml-colon-quoting]](proposal-yaml-colon-quoting.md)

Strenger med kolon (`task: mill v2 housekeeping: ...`) skrives ukvalifisert til YAML og krasjer `yaml.safe_load`. Treffer `active.slug.md` (mill-spawn), `status.md` (statusskriver), `00-overview.md` (plan-frontmatter). Fix: alle YAML-writers må quote strenger som kan inneholde kolon. Folded: #40 (`_status.update_field` rejects new keys; mill-plan SKILL.md instruction krasjer på første plan-write) — pre-seed `plan: null` i `templates/status-discussing.md`, samme `_status.py`-område.

## (2) [par-A] Audit & extend worktree-context fix to all _sibling.resolve_path callers
[[worktree-sibling-audit]](proposal-worktree-sibling-audit.md)

Bug 1 fikset `_paths.resolve_wiki_path` sin worktree-context-feil (sibling-resolution fra worktreets eget git_root i stedet for main worktree). Men fixen generaliserte ikke til alle `_sibling.resolve_path` callers — issue #52 viser samme klasse av bug i `_inplace.is_inplace`: kalt fra worktree-kontekst, returnerer feil "worktrees-dir", konkluderer falskt med "no worktree dir for this slug → in-place mode" og ville gjort feil ting i mill-merge. Workaround: `spawn.worktrees_dir:` i `.millhouse/config.local.yaml`. Riktig fix: utvid bug-1-mekanismen (`git rev-parse --git-common-dir` for å walke til main worktree før sibling-resolve) til ALLE callers. Audit `_inplace`, mill-spawn, mill-cleanup, mill-status, og andre helpers som tar sibling-relative stier off git_root. Folded: #52.

## (6) [par-B] mill-go SKILL.md prose + lock-API + Builder-oppførsel
[[mill-go-fixes]](proposal-mill-go-fixes.md)

Sju issues sentrert rundt mill-go-flyten: prose-feil i SKILL.md (pseudo-call notasjon, Builder leser source, holistic-asymmetri, feil set_phase-signatur), Builder skriver unødvendig (review-loop wrapper-script og brief-filer som aldri leses), og asymmetriske `_wiki.acquire_lock`/`release_lock` signaturer som forårsaket lock-kaskade i mill-go handoff. Folded: #44 (implementer-brief session_id-placeholder hallusinert) — drop `session_id` fra implementer-brief JSON-shape eller dokumenter som orkestrator-eid. Folded: #38 (mill:cli SKILL.md mangler advarsel om Bash-tool cwd-persistering + parallell-batch cancel-on-first-error) — utvider scope til mill:cli SKILL.md med "Bash cwd-fellen"-seksjon: forby `cd <path> && ...` i parallelle batcher, anbefal `git -C` / absolutt sti. Folded: #49 (bekreftelse av #28 fra bug-1 implementer-tråd: `_tasks_md.set_phase` er `set_phase(text, slug, phase)->text`, ikke `set_phase(home_path, slug, phase)`; krasjer med TypeError som beskrevet). Folded: #51 (bekreftelse av #44 fra bug-1 implementer-tråd: implementer kan ikke vite egen session_id, sender placeholder-strenger; harmless i dag siden Builder bruker `returned_session` fra `_implementer_sonnet.run`, men footgun for fremtidig kode).

## (7) [par-B] Bug-rydding i review-subsystem
[[review-bugs]](proposal-review-bugs.md)

Fem bugs i review-subsystemet: round-counter er slug-globalt i stedet for per-batch i både mill-review-plan.py og mill-review-code.py, `verify: null` tolkes som filsti `<hub>/none`, og bulk-reviewer hevder bulket fil er "not provided" (samme symptom i plan- og code-review). #20 lukkes som duplikat av #7 (per egen kommentar). Folded: #41 (mill-review-plan.py path-resolution + silent skip) og #43 (`_review_common.resolve_ref_paths` dropper `wiki/...` referanser i cards) — felles fix: silent-skip → hard-fail på alle tre review-scripts. Folded: #50 (bekreftelse av #21 fra bug-1 implementer-tråd 2026-04-28; nytt angle: mill-go SKILL.md "Crash-recovery check" forventer per-batch round-N i fil-navn, men CLI skriver global N — crash-recovery vil MISS filen og re-fyre reviewer ved restart mid-batch).

## (12) [par-C, conflicts with 8] Implementer dispatch-CLI + Agent-resume fix
[[dispatch-cli-and-resume]](proposal-dispatch-cli-and-resume.md)

Ny `mill-run-batch.py` (eller tilsvarende) som kapsler 10-stegs implementer-dispatch så Builder slipper ad-hoc Python (#18). Og fix for at Agent-tool-dispatch ikke støtter `resume=True` — fix-syklus krasjer i dag (#23).

## [done] (was bug 1) Worktree context-fixes: parent.txt fallback + path resolution
[[mill-merge-parent-fallback]](proposal-mill-merge-parent-fallback.md) [done]

`mill-merge` og `mill-cleanup` leser parent-branch utelukkende fra `status.md`. Worktrees laget av `mill-worktree` har ingen `status.md` og kan dermed ikke merges/cleanup-es automatisk. Fix: les `.millhouse/parent.txt` som fallback. Folded: #42 (`_paths.resolve_wiki_path` returnerer feil sti fra worktree — faller til prefix-form `<container>/worktrees/<slug>.wiki`, påvirker 13+ mill-scripts) — `_paths.resolve_git_root` (eller ny `resolve_hub_root`) må bruke `git rev-parse --git-common-dir` for å detektere worktree-state og resolve siblings mot hub. Folded: #47 (samme rotårsak som #42, mer detaljert reproducer fra hanf/mill-merge-parent-fallback worktree). Folded: #45 (mill-merge Step 10 kjører `git worktree remove --force <self>` som GUARANTEED feiler på Windows fra inne i target-worktreet — drop steget fra mill-merge SKILL.md helt, branch-deletion er nok; worktree-cleanup hører hjemme i en separat post-session flow).

## [done] (was bug 6) PowerShell → bash i mill-setup SKILL.md
[[mill-setup-skill-bash]](proposal-mill-setup-skill-bash.md) [done]

mill-setup SKILL.md bruker PowerShell-syntaks (`$env:PYTHONPATH = (Resolve-Path ...)` og `${env:CLAUDE_PLUGIN_ROOT}`) som krasjer i Bash-tool-et. Allerede rapportert to ganger (#3 lukket uten fix, #35 ny). Søk-og-erstatt i én SKILL.md.

## Enhancements

## (3) [par-A] _gh_issues.fetch() inkluderer kommentarer
[[gh-issues-comments]](proposal-gh-issues-comments.md)

`_gh_issues.fetch()` henter kun `number,title,body,labels,createdAt`. Kommentarer på issues er ikke med, så kontekst lagt til i diskusjonstråder mistes når mill-ghissues-to-tasks gjør triage. Fix: legg til `comments`-felt med liste av `{author, body, createdAt}`.

## (4) [par-A] Codeguide seed for the hub repo
[[codeguide-seed]](proposal-codeguide-seed.md)

One-shot /codeguide-setup + /codeguide-generate run to seed the hub's _codeguide/ tree. Deferred until mill-go can orchestrate its first real task — the codeguide plugin is already shipped, only the seeding remains.

## (5) [par-A] mill-bg.py: project-lokal backgrounding
[[mill-bg-helper]](proposal-mill-bg-helper.md)

Bash-tool's `run_in_background: true` skriver stdout/stderr til `AppData\Local\Temp\claude\<session>\tasks\<id>.output` — bryter mill:conversation-regelen om at ephemerals hører til `.scratch/`. Ny `mill-bg.py` som wrapper en prosess og skriver output til `.scratch/<slug>.output`.

## (8) [par-C, conflicts with 12] Wiki-enhance: small wiki cleanups
[[wiki-enhance]](proposal-wiki-enhance.md)

Three narrow wiki improvements: (1) wiki/config.yaml dead-key cleanup (#13) + redundant implementer-key consolidation (#12) + .md-suffix on proposal-links (stops the recurring manual-patching pain since no script writes the suffix today), (2) make bugs/enhancements section split in tasks.md a permanent contract with auto-classification in mill-ghissues-to-tasks (unblocks mill-autofix-bugs), (3) push wiki only at batch-completion (#34) to reduce 40+ commits per task to ~one per batch. Folded: #46 (mill-spawn merge-flow `prompt_merged_entry` ber bruker skrive body line-by-line via stdin i stedet for å auto-konstruere fra source-taskenes summary + proposal-content) — relatert UX-fix på samme task-creation-flyt som Batch 2 berører; auto-build body fra source proposals, åpne `$EDITOR` for redigering. Layout/junction-restructure og move av working state ut av wiki onto task branches lever nå i separat container-restructure task.

## (9) [par-C, conflicts with 10] Round-cap CLI + konvergensregel + pre-validator
[[review-flow-control]](proposal-review-flow-control.md)

Tre forbedringer i plan-review-flyten: `--max-rounds N` flag i de tre review-script (#4), dokument 0-BLOCKING konvergensregel i mill-plan SKILL.md (#6), og statisk pre-review validator som fanger mekaniske NITs før LLM-reviewer kalles (#10). Folded: #39 (mill-start SKILL.md kaller review-script med ikke-eksisterende `--slug`/`--round` flags) — fix sammen med argparse-utvidelsen. Folded: #48 (samme mønster som #39: mill-start SKILL.md prescribes `--slug/--round` på `mill-review-discussion.py`, scriptet aksepterer ingen args og krasjer; fix-valg: drop fra SKILL.md prose ELLER add accept-and-ignore i argparse).

## (10) [par-C, conflicts with 9] Plan-template format-forbedringer
[[plan-template-quality]](proposal-plan-template-quality.md)

Tre forbedringer i plan-template og mill-plan: batch-nummer i `depends-on` og overview (#17), skille `Reads:`/`Modifies:` overlapp ved å rename til `Context:`/`Edits:`/`Creates:` (#33), og krev stabile identifikatorer (funksjonnavn) i Requirements i stedet for vag prosa (#32).

## (11) [par-C, safe with all] Container layout overhaul: wts/, portals/, working state on task branch
[[container-restructure]](proposal-container-restructure.md)

Restructure the container layout for mill-managed projects: every worktree (including the main one, named after the repo) lives in <container>/wts/, with a portals/ sibling holding junctions to all worktrees and a per-worktree .others junction pointing back. Working state (reviews/, discussion.md, plan/, status.md) moves OUT of the wiki and ONTO the task branch in the hub repo — preserved in git history, removed before squash-merge so parent stays clean. Wiki shrinks to just tasks.md + proposal-*.md + _Sidebar.md + config.yaml. Five batches: wts/+main-rename, portals/+.others, move-state-to-branch, update-cross-worktree-consumers, docs+migration. Drives the design discussions from 2026-04-27/28.

## (13) [par-D, safe with all] Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## (14) [par-D, conflicts with 15] Holistic-fix agent for cross-batch funn
[[holistic-fix-agent]](proposal-holistic-fix-agent.md)

Holistic review-funn er per definisjon cross-batch — ingen enkelt batch-implementer eier dem (e.g. "tre filer i tre batches dupliserer samme helper"). I dag: mill-go surface-er funn til bruker manuelt på REQUEST_CHANGES — nullifiserer automasjonsgevinsten. Forslag: ny holistic-fix-agent som kan fikse på tvers. Runtime-analysen i #26 viser at fix-sykler er 35% av total kjøretid og er dominerende kostnad.

## (15) [par-D, conflicts with 14] Implementer self-spawner reviewer i varm session
[[implementer-self-review]](proposal-implementer-self-review.md)

I dag: Builder dispatcher code-review etter implementer er ferdig → fix-agent starter kaldt (uten kontekst fra implementeringen). Forslag: implementer kaller selv reviewer i samme varme session, og kjører fix-syklus uten Builder-roundtrip. Gir varm kontekst, billigere fix-cycles, krasj-resume mulig. Stor arkitekturell endring i mill-go-modellen.

## (16) [par-E] Autonomous bug-fix pipeline (mill-autofix)
[[mill-autofix-bugs]](proposal-mill-autofix-bugs.md)

Single entrypoint invoked in a fresh thread that drains the GitHub bug queue and fixes them autonomously: fetches open bugs (label-filtered, skips enhancements), turns each into a wiki task with auto-derived slug + verbatim issue body as proposal, then chains mill-spawn / mill-start (autonomous mode — needs new flag) / mill-plan / mill-go / mill-merge per task. Stuck tasks left as [active] for manual continuation. Reports summary to .scratch/autofix-report.md. Dependencies: mill-start needs an --autonomous mode that skips clarifying questions; _gh_issues.fetch needs a label_filter param. Open questions on grouping aggressiveness, killswitch, and cost cap. Depends on (8) wiki-enhance Batch 2.

## (17) [serial, alone] Rename mill-* scripts to millpy-* to disambiguate from skills
[[rename-scripts-to-millpy]](proposal-rename-scripts-to-millpy.md)

Both Python scripts in plugins/mill/scripts/ and skills in plugins/mill/skills/ share the mill-* prefix, causing recurring confusion (CC reflexively looks for a script when user means a skill, and vice versa). Rename all 17 scripts from mill-X.py to millpy-X.py so the suffix unambiguously signals "Python script". Skills keep mill-X. Touches: 17 script files, _shortcuts.py SHORTCUT_SCRIPTS, all SKILL.md script-invocation examples, .millhouse/ shortcut wrappers (re-generated by mill-setup Phase 4.7). Folded: #37 (mill-add proposal-body backticks lost in bash heredoc) — add `--proposal-body-file <path>` flag to millpy-add.py during the rename. Must run alone — touches every script in the repo.
