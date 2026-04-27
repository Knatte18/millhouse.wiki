# Tasks

## Bugs

## (bug 1) Worktree context-fixes: parent.txt fallback + path resolution
[[mill-merge-parent-fallback]](proposal-mill-merge-parent-fallback.md) [active]

`mill-merge` og `mill-cleanup` leser parent-branch utelukkende fra `status.md`. Worktrees laget av `mill-worktree` har ingen `status.md` og kan dermed ikke merges/cleanup-es automatisk. Fix: les `.millhouse/parent.txt` som fallback. Folded: #42 (`_paths.resolve_wiki_path` returnerer feil sti fra worktree — faller til prefix-form `<container>/worktrees/<slug>.wiki`, påvirker 13+ mill-scripts) — `_paths.resolve_git_root` (eller ny `resolve_hub_root`) må bruke `git rev-parse --git-common-dir` for å detektere worktree-state og resolve siblings mot hub.

## (bug 2) YAML-quoting i alle writers
[[yaml-colon-quoting]](proposal-yaml-colon-quoting.md)

Strenger med kolon (`task: mill v2 housekeeping: ...`) skrives ukvalifisert til YAML og krasjer `yaml.safe_load`. Treffer `active.slug.md` (mill-spawn), `status.md` (statusskriver), `00-overview.md` (plan-frontmatter). Fix: alle YAML-writers må quote strenger som kan inneholde kolon. Folded: #40 (`_status.update_field` rejects new keys; mill-plan SKILL.md instruction krasjer på første plan-write) — pre-seed `plan: null` i `templates/status-discussing.md`, samme `_status.py`-område.

## (bug 3) Bug-rydding i review-subsystem
[[review-bugs]](proposal-review-bugs.md)

Fem bugs i review-subsystemet: round-counter er slug-globalt i stedet for per-batch i både mill-review-plan.py og mill-review-code.py, `verify: null` tolkes som filsti `<hub>/none`, og bulk-reviewer hevder bulket fil er "not provided" (samme symptom i plan- og code-review). #20 lukkes som duplikat av #7 (per egen kommentar). Folded: #41 (mill-review-plan.py path-resolution + silent skip) og #43 (`_review_common.resolve_ref_paths` dropper `wiki/...` referanser i cards) — felles fix: silent-skip → hard-fail på alle tre review-scripts.

## (bug 4) mill-go SKILL.md prose + lock-API + Builder-oppførsel
[[mill-go-fixes]](proposal-mill-go-fixes.md)

Sju issues sentrert rundt mill-go-flyten: prose-feil i SKILL.md (pseudo-call notasjon, Builder leser source, holistic-asymmetri, feil set_phase-signatur), Builder skriver unødvendig (review-loop wrapper-script og brief-filer som aldri leses), og asymmetriske `_wiki.acquire_lock`/`release_lock` signaturer som forårsaket lock-kaskade i mill-go handoff. Folded: #44 (implementer-brief session_id-placeholder hallusinert) — drop `session_id` fra implementer-brief JSON-shape eller dokumenter som orkestrator-eid.

## (bug 5) Implementer dispatch-CLI + Agent-resume fix
[[dispatch-cli-and-resume]](proposal-dispatch-cli-and-resume.md)

Ny `mill-run-batch.py` (eller tilsvarende) som kapsler 10-stegs implementer-dispatch så Builder slipper ad-hoc Python (#18). Og fix for at Agent-tool-dispatch ikke støtter `resume=True` — fix-syklus krasjer i dag (#23).

## (bug 6) PowerShell → bash i mill-setup SKILL.md
[[mill-setup-skill-bash]](proposal-mill-setup-skill-bash.md) [done]

mill-setup SKILL.md bruker PowerShell-syntaks (`$env:PYTHONPATH = (Resolve-Path ...)` og `${env:CLAUDE_PLUGIN_ROOT}`) som krasjer i Bash-tool-et. Allerede rapportert to ganger (#3 lukket uten fix, #35 ny). Søk-og-erstatt i én SKILL.md.

## Enhancements

## Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## Codeguide seed for the hub repo
[[codeguide-seed]](proposal-codeguide-seed.md)

One-shot /codeguide-setup + /codeguide-generate run to seed the hub's _codeguide/ tree. Deferred until mill-go can orchestrate its first real task — the codeguide plugin is already shipped, only the seeding remains.

## Wiki-housekeeping: døde config-nøkler + VS-Code-friendly proposal-lenker
[[wiki-config-cleanup]](proposal-wiki-config-cleanup.md)

Tre wiki-housekeeping-fixes: fjerne `pipeline.builder` (død config-nøkkel — ingen script leser den), konsolidere `implementers.code` og `pipeline.implementer` til én nøkkel, og legge til `.md`-suffiks i proposal-lenker så VS Code kan navigere dem (oppdaget 2026-04-27 — i dag fungerer lenkene kun i GH-wiki).

## Round-cap CLI + konvergensregel + pre-validator
[[review-flow-control]](proposal-review-flow-control.md)

Tre forbedringer i plan-review-flyten: `--max-rounds N` flag i de tre review-script (#4), dokument 0-BLOCKING konvergensregel i mill-plan SKILL.md (#6), og statisk pre-review validator som fanger mekaniske NITs før LLM-reviewer kalles (#10). Folded: #39 (mill-start SKILL.md kaller review-script med ikke-eksisterende `--slug`/`--round` flags) — fix sammen med argparse-utvidelsen.

## Plan-template format-forbedringer
[[plan-template-quality]](proposal-plan-template-quality.md)

Tre forbedringer i plan-template og mill-plan: batch-nummer i `depends-on` og overview (#17), skille `Reads:`/`Modifies:` overlapp ved å rename til `Context:`/`Edits:`/`Creates:` (#33), og krev stabile identifikatorer (funksjonnavn) i Requirements i stedet for vag prosa (#32).

## mill-bg.py: project-lokal backgrounding
[[mill-bg-helper]](proposal-mill-bg-helper.md)

Bash-tool's `run_in_background: true` skriver stdout/stderr til `AppData\Local\Temp\claude\<session>\tasks\<id>.output` — bryter mill:conversation-regelen om at ephemerals hører til `.scratch/`. Ny `mill-bg.py` som wrapper en prosess og skriver output til `.scratch/<slug>.output`.

## _gh_issues.fetch() inkluderer kommentarer
[[gh-issues-comments]](proposal-gh-issues-comments.md)

`_gh_issues.fetch()` henter kun `number,title,body,labels,createdAt`. Kommentarer på issues er ikke med, så kontekst lagt til i diskusjonstråder mistes når mill-ghissues-to-tasks gjør triage. Fix: legg til `comments`-felt med liste av `{author, body, createdAt}`.

## Holistic-fix agent for cross-batch funn
[[holistic-fix-agent]](proposal-holistic-fix-agent.md)

Holistic review-funn er per definisjon cross-batch — ingen enkelt batch-implementer eier dem (e.g. "tre filer i tre batches dupliserer samme helper"). I dag: mill-go surface-er funn til bruker manuelt på REQUEST_CHANGES — nullifiserer automasjonsgevinsten. Forslag: ny holistic-fix-agent som kan fikse på tvers. Runtime-analysen i #26 viser at fix-sykler er 35% av total kjøretid og er dominerende kostnad.

## Implementer self-spawner reviewer i varm session
[[implementer-self-review]](proposal-implementer-self-review.md)

I dag: Builder dispatcher code-review etter implementer er ferdig → fix-agent starter kaldt (uten kontekst fra implementeringen). Forslag: implementer kaller selv reviewer i samme varme session, og kjører fix-syklus uten Builder-roundtrip. Gir varm kontekst, billigere fix-cycles, krasj-resume mulig. Stor arkitekturell endring i mill-go-modellen.

## Reduser wiki commit-støy
[[wiki-commit-noise]](proposal-wiki-commit-noise.md)

mill-go committer og pusher wiki etter hver state-transisjon (running, reviewing r1, fixing r1, ...) → 40+ wiki-commits per task, uleselig historikk. Forslag (lett): commit lokalt per transisjon, push kun ved batch-completion. Forslag (tungt, fra kommentar på #34): split wiki vs ephemeral storage — wiki for delt task-state, hub/`.scratch/` for review-filer og micro-transisjoner. Bør designes som plan-task.

## Rename mill-* scripts to millpy-* to disambiguate from skills
[[rename-scripts-to-millpy]](proposal-rename-scripts-to-millpy.md)

Both Python scripts in plugins/mill/scripts/ and skills in plugins/mill/skills/ share the mill-* prefix, causing recurring confusion (CC reflexively looks for a script when user means a skill, and vice versa). Rename all 17 scripts from mill-X.py to millpy-X.py so the suffix unambiguously signals "Python script". Skills keep mill-X. Touches: 17 script files, _shortcuts.py SHORTCUT_SCRIPTS, all SKILL.md script-invocation examples, .millhouse/ shortcut wrappers (re-generated by mill-setup Phase 4.7). Folded: #37 (mill-add proposal-body backticks lost in bash heredoc) — add `--proposal-body-file <path>` flag to millpy-add.py during the rename.

## Separate bugs and enhancements in the wiki
[[split-bugs-tasks-lists]](proposal-split-bugs-tasks-lists)

Bugs and enhancements have different work shapes: bugs are quick-fixes CC can resolve autonomously (pick → plan → go → merge), while enhancements are design changes requiring user discussion in mill-start. They share Home.md today under temporary `## Bugs` / `## Enhancements` headings (added 2026-04-27). A permanent split — distinct data model, sidebar shape, spawn flow, ghissues routing — would unblock an autonomous bug-runner without derailing the human-driven enhancement flow.

## Autonomous bug-fix pipeline (mill-autofix)
[[mill-autofix-bugs]](proposal-mill-autofix-bugs.md)

Single entrypoint invoked in a fresh thread that drains the GitHub bug queue and fixes them autonomously: fetches open bugs (label-filtered, skips enhancements), turns each into a wiki task with auto-derived slug + verbatim issue body as proposal, then chains mill-spawn / mill-start (autonomous mode — needs new flag) / mill-plan / mill-go / mill-merge per task. Stuck tasks left as [active] for manual continuation. Reports summary to .scratch/autofix-report.md. Dependencies: mill-start needs an --autonomous mode that skips clarifying questions; _gh_issues.fetch needs a label_filter param. Open questions on grouping aggressiveness, killswitch, and cost cap.

## Wiki-enhance: structure, organization, commit-hygiene
[[wiki-enhance]](proposal-wiki-enhance)

Consolidates four wiki-organization concerns into one task: (1) wiki/config.yaml dead-key cleanup + .md-suffix on proposal links (folds wiki-config-cleanup, issues #12 #13), (2) replace deep .millhouse/wiki/ + tasks.md hardlink with a .wiki/ junction at hub root (so Home.md is shallow-navigable AND its proposal links resolve correctly), (3) make the bugs/enhancements section split in Home.md a permanent contract with auto-classification in mill-ghissues-to-tasks (folds split-bugs-tasks-lists), (4) reduce wiki commit noise by pushing only at batch-completion plus an explicit mill-checkpoint command for cross-machine sync (folds wiki-commit-noise, issue #34; Alt B split-storage ruled out because it breaks cross-worktree visibility for mill-terminal et al).
