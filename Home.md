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

Prose fixes and lock-API bugs in mill-go SKILL.md: pseudo-call notation, Builder reading source files, asymmetric `_wiki.acquire_lock`/`release_lock` signatures causing lock cascades in handoff, and Builder writing unnecessary files. Also covers mill-start/mill-plan path-invariant violations (status.md committed to wiki instead of task branch, obsolete `wiki/active/<slug>/plan/` refs), `set_phase` TypeError (six confirmations across repos), millpy-validate-plan standalone CLI TypeError, and session_id hallucination in implementer-brief.
Folded: #38, #44, #49, #51, #55, #61, #65, #67, #69, #71, #72, #74, #76, #81, #82, #88, #89, #91, #92, #97, #98, #99, #101, #102, #105.

## 19 — par-C — Surface deleted/renamed refs to reviewer prompt
[[review-deleted-refs]](proposal-review-deleted-refs.md)

`resolve_ref_paths` silently skips files deleted or renamed by a prior batch; the reviewer gets no context and cannot flag stale plan references. Fix: when a path is missing and not in Creates-union, include an explicit note in the reviewer prompt. Also: hard-fail when a file in `Reads:` was deleted within the same card — track a `deletes_union` so the resolver can distinguish intentional deletion from stale refs.
Folded: #77, #78, #103.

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

Three narrow wiki improvements: config.yaml dead-key cleanup + redundant key consolidation + .md suffix on proposal-links; make bugs/enhancements section split a permanent contract (unblocks mill-autofix); push wiki only at batch-completion to cut 40+ commits per task to ~one.
Folded: #46.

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

Single entrypoint in a fresh thread that drains the GitHub bug queue autonomously: fetches open bugs, turns each into a wiki task, then chains mill-spawn / mill-start / mill-plan / mill-go / mill-merge per task. Stuck tasks left [active] for manual continuation. Depends on task 8 (wiki-enhance Batch 2); mill-start needs a new --autonomous flag.

## 20 — par-C — Review subprocess: holistic timeout, ERROR-only retry, mid-round resume
[[review-execution-infra]](proposal-review-execution-infra)

Six issues around review subprocess execution quality: separate holistic timeout config, fix SIGTERM not reliably killing claude.CMD on Windows (~200s overshoot), add mid-round resume (skip completed per-batch reviews on restart), add ERROR-only retry path, surface rate-limit info from CLI failures, and improve ReviewError reporting (no clear ERROR: prefix when resolve_ref_paths raises).
Folded: #80, #83, #84, #86, #87, #93, #104.

## 21 — par-C — Review-code: configurable holistic effort + diff-scoping via start_sha
[[review-code-enhancements]](proposal-review-code-enhancements)

Two review-code improvements: (1) make holistic reviewer effort configurable (currently hardcodes `--effort max`, first to trip rate-limit on large tasks); (2) scope per-batch prompts to git diff hunks instead of full files where change is small.
Folded: #95, #96.

## 23 — par-C — Plan reviewer: detect self-applying layout changes that strand in-flight state
[[plan-reviewer-self-apply]](proposal-plan-reviewer-self-apply)

Plan reviewer approved a container-restructure plan that retargeted wiki/config.yaml paths in batch 03 and gated migration on no-in-flight tasks in batch 05 — the task was itself in-flight and immediately stranded its own state. mill-go had to manually bootstrap the transition. Fix: add reviewer rule to scan for wiki/config.yaml paths: mutations cross-checked against halt-on-in-flight migration logic; flag if both present without an explicit bootstrap card. Folded: #94.

## 24 — par-A — mill-fold-issues: skill for triaging + folding GitHub issues into wiki tasks
[[mill-fold-issues]](proposal-mill-fold-issues)

Recurring operation: fetch all open GitHub issues, classify each as (a) fold into existing task, (b) create new task, or (c) close as fixed-in-done-task. Currently done manually in each session from scratch. A dedicated skill (SKILL.md + optional Python helper) would encode the judgment rules, the mechanics of appending fold notes to Home.md and proposal files, running mill-add for new tasks, and closing GH issues with comments. Must skip any task currently marked [active].

## Restructure hub junction layout
[[rename-hub-junctions]](proposal-rename-hub-junctions)

Rename `.others` → `.portals` (confirmed name), move `.millhouse/wiki` → `.wiki` at cwd root, make `.active` hub-only. Change `.portals` target: instead of pointing to container `portals/` (worktree junctions), point to `wiki/active/<slug>/` for the current task. Simplify `.gitignore` managed block to three glob-only entries (`**/.millhouse/`, `**/.scratch/`, `**/.portals/`). Also consolidate working-data into one task folder.

## mill-setup: --from-url for separate wiki repo
[[mill-setup-wiki-url]](proposal-mill-setup-wiki-url)

mill-setup Phase 1 hardcodes <origin>.wiki.git (GitHub wiki convention). Add --from-url <url> + --branch <name> CLI flags (and/or config keys) so a dedicated separate repo can be used as wiki, with one-repo-many-branches pattern (one branch per project's wiki). Phase 2 also handles orphan-branch creation when branch doesn't exist on remote. Phase 3-8 unchanged.

## codeguide-setup: --branch flag for one-repo-many-branches
[[codeguide-setup-branch]](proposal-codeguide-setup-branch)

codeguide-setup --sibling --from-url only clones default branch. Add --branch <name> flag so a shared repo with one branch per project can be used. Mirrors mill-setup-wiki-url's --branch addition. When branch is missing on remote, init as orphan branch.

## codeguide-generate: specify doc placement in sibling mode
[[codeguide-generate-sibling]](proposal-codeguide-generate-sibling)

codeguide-generate SKILL.md does not tell agents where to place _codeguide/ dirs in sibling mode. Design intent: sibling and inline produce identical structures, each source project gets its own _codeguide/ at the mirrored path under the sibling anchor. Agents defaulted to placing all docs under a single repo-level _codeguide/modules/ instead. Fix: add an explicit placement rule with a worked multi-project example.

## Enforce uv run in .millhouse shortcut wrappers
[[uv-wrapper-enforce]](proposal-uv-wrapper-enforce)

The .millhouse/millpy-*.py wrapper scripts generated by mill-setup use runpy.run_path, bypassing uv. When Claude calls a wrapper directly without loading a skill, it falls back to bare python. Fix: rewrite _shortcuts.py to generate wrappers that invoke via uv run --project so the uv constraint is enforced at the wrapper level regardless of how Claude invokes it.
