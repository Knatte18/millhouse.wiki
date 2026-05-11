# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

### Layer A (parallel)

## 43 (A) — Discussion-review gaps in batches + NOTE-finding handling
[discussion-review-gap-batching] [done]

Two related fixes to mill-start's Phase: Discussion Review:
- Currently presents each `GAPS_FOUND` finding one at a time. Should batch instead — present up to 5 gaps at once, wait for user to answer all five, then update discussion.md and continue (remaining gaps roll over). Matches task 39's question-batching rule (max 5 per batch, recommended option always #1).
- #222: undefined behavior for NOTE-findings on APPROVE verdict. SKILL.md spec what to do with NOTEs (likely: write to discussion.md as informational, do not block APPROVE).

Touches `plugins/mill/skills/mill-start/SKILL.md`, Phase Discussion Review step 5 + APPROVE branch. Builds on task 39's UX work.

## 44 (A) — Bug-fix batch 4
[mill-misc-fixes-4] [active]

Fixes accumulated from the 2026-05-09 og 2026-05-11 issue triages:
- **#214** mill-go SKILL.md: replace bare `status.md` with `task/status.md` in two git-add commands
- **#216** mill-go: cleanliness gate references nonexistent `_cleanliness` module
- **#217** mill-go: `.claude/scheduled_tasks.lock` shows as untracked despite `.gitignore` entry — extend gitignore or move the lockfile location
- **#221** mill-start/mill-plan SKILL.md: name the config-loading helper inline (callers shouldn't need to `inspect`)
- **#153** (older) `_llm_claude`: `cmd /c claude` exits 1 immediately after session interrupt — investigate root cause, document, or wrap
- mill-go TodoWrite items must include batch numbers, not just names — e.g. "Implement batch 1 (foundations)" instead of "Implement batch foundations". Makes it trivial to correlate progress with plan files (01-foundations.md, 02-…). SKILL.md tweak in mill-go's Execute loop where todos are emitted.
- mill-go's Implement step (SKILL.md step 1) invokes `millpy-implement.py` directly with implicit blocking — but Claude Code's Bash-tool max foreground timeout (~10 min) is shorter than `implementer_timeout` (30 min), so the Builder thread always falls back to `run_in_background: true` which routes output to `%TEMP%/claude/...` instead of the worktree's `.scratch/`. Wrap the invocation in `millpy-bg.py` per the same pattern reviewer-CLIs already use. Output then lands in `.scratch/bg-<ts>-implement-<batch_name>.log` and polling works the same way as `review-code-r<N>` polling.
- Reviewer-spawn flashes a brief terminal window on Windows even though CREATE_NO_WINDOW + DETACHED_PROCESS flags are set on millpy-bg's worker spawn. Source is the `cmd /c claude` chain in `_llm_claude._claude_argv_prefix` — claude.cmd shim or node.exe child can spawn its own console regardless of parent's flags. Investigate: try `pythonw.exe` for worker, or PowerShell `Start-Process -WindowStyle Hidden` instead of `cmd /c`, or locate `claude.exe` directly without the cmd-wrapper.
- **#231** `millpy-merge-in-subagent.py --mode verify-fix`: rapporterer `{"status":"stuck","stuck_type":"logic","reason":"no structured report"}` selv når verify-replay passerer og fix er committed. Final-message parser i verify-fix-modus mangler structured-JSON-sentinel — fiks parser eller prompt-template så success-contracten matcher `millpy-implement.py`.
- **#229** mill-go SKILL.md Entry-step 5 routes phases `implementing`/`reviewing`/`fixing` til "resume (see *Resume*)" — men ingen Resume-seksjon eksisterer. Legg til Resume-seksjonen med playbook per non-terminal batch-state (running/reviewing/fixing) inkludert `--resume` vs fresh implementer-policy.
- **#228** `_review_code.py` propagerer rate-limit-feil som `verdict: REQUEST_CHANGES` med null review-file — bryter implementer-dispatch. Propagér ERROR/BACKEND_FAILURE som distinkt top-level verdict så orchestrator retryer med backoff istedet.
- **#226** `python plugins/mill/unit_tests/run-all.py` på main: 3 review-flow-tests feiler med "Missing config at `<tempdir>/container/wiki/config.yaml`". Fixtures konstruerer `<tempdir>/container/`-tre men seeder ikke `wiki/config.yaml` — enten oppdater fixtures eller la `load_config` akseptere fravær. Blokker `mill-merge-in` verify-replay for hver merge inntil fikset.
- **#225** `_review_common.parse_blocking_count` regex-teller `^###\s+\[<severity>\]\s+`-headings og kan undercounte når LLM hopper over heading for første finding. Forslag: (a) stderr-warn ved divergens med verdict-prose ("Five blocking issues remain"), (b) strengere prompt-template, eller (c) verdict=ERROR når heading-count=0 men verdict-block eksisterer.
- **#235** `plugins/mill/templates/wiki-config.yaml` ute av synk med produksjon. Fjern `hardlinks:`-block (broken internal links, vi bruker `.wiki/Home.md` direkte), sync `junctions:` til `.wiki:` (kort path), fjern `Layer 02/03/04` subheading-relikvier i kommentarer. Sjekk at `_setup.create_hub_links` håndterer fravær gracefully via `cfg.get("hardlinks", {})`. Dokumenter template-mirror-rulen i CLAUDE.md eller mill-setup SKILL.md.

## 45 (A) — Machine-level config layer
[machine-level-config] [done]

Add a third deep-merge layer between wiki/config.yaml and `.millhouse/config.local.yaml` (per-worktree). The new layer at `~/.millhouse/config.yaml` is true per-machine config — write once on Gaming-PC vs NORCE-PC, and all current and future worktrees pick it up. Removes the friction of editing every worktree's local config when you want to switch reviewer modes (e.g. cluster-gemini on Gaming-PC, sonnet on NORCE-PC). Touches `_config.load_config` (one extra read + merge) and mill-setup (optional prompt to seed the file on first machine run). No migration — missing file = layer falls away, existing setups keep working.

## 46 (A) — Home.md state machine + split mill-merge teardown into mill-cleanup
[[home-md-states-teardown-split]](proposal-home-md-states-teardown-split.md)

Utvid Home.md state-maskinen fra `[active]/[done]` til `[active]/[ready-to-merge]/[pr-pending]/[done]/[abandoned]` slik at mill-go's premature `[done]`-flip elimineres. Samtidig flytt mill-merge sitt teardown-ansvar (steg 8–10: worktree, branch, portal, active-dir) over til mill-cleanup, som kjøres fra parent og kan trygt fjerne child-worktrees. mill-cleanup absorberer også PR-reap: poll `gh pr view` for `[pr-pending]` tasks og finalize teardown når PR er merged. Fjerner self-deleting-worktree-design-smellen og lar mill-go's self-report se kildefiler. Blokker task 40 (mill-finalize).

**Folded in:**
- **#233** mill-go auto-merge: orchestrator cwd locks the worktree mill-merge tries to remove — løses ved at teardown flyttes til mill-cleanup som kjøres fra parent.
- **#232** `_worktree.remove_safe`: Windows 'Invalid argument' error ikke klassifisert som locked — `WorktreeError` aborter merge istedenfor å rute til den dokumenterte "close CC session and re-run"-pathen. Mappe `Invalid argument` til `WorktreeLockedError` som del av teardown-move til mill-cleanup.
- **#230** `millpy-merge-in-subagent.py` halter på "task '<slug>' is not [active] in Home.md (phase='done')" — sub-agentens gate aksepterer kun `[active]` mens mill-go's premature `[done]`-flip slipper igjennom. Blir obsolet når state-maskinen flippes til `[ready-to-merge]` istedenfor `[done]`. Sub-agentens gate må også aksepter `[ready-to-merge]`.

## 47 (A) — mill-merge-in: allowlist for known-broken pre-existing test failures
[verify-skip-known-broken]

`mill-merge-in` step 4 (verify) replayer alle batch-verifies fra plan. Hvis main har pre-eksisterende ureleterte test-failures, halter hver aktive task sin merge på samme vegg selv om feilene ikke er regressions. Add config-key `verify.skip_known_broken: [<test-file>, ...]` som `mill-merge-in` konsulterer før verify-gate kalles. Allowlist sittes i `.millhouse/config.local.yaml` (per-machine opt-in), og hver bypass logges som `[verify] skipped <file> (allowlisted as known-broken)` slik at den er synlig i kjørelog. Sources: #227.

## 49 (A) — Defensive guards mot cwd-inni-wiki kjedereaksjoner
[[fix-wiki-cwd-cascade]](proposal-fix-wiki-cwd-cascade.md)

2026-05-11: LLM-tråd improviserte `cd .wiki && git pull --ff-only` istedenfor å bruke `_wiki.sync_pull(wiki_path)`. Det utløste en kjede der `git rev-parse` returnerte wiki-rot, `millpy-bg` skrev bg-log til `wiki/.scratch/`, `_sibling.resolve_path('wiki', wiki)` returnerte `wiki.wiki`, og bg-loggen ble pushet til wiki origin. Production-kode bryter ikke regelen — tråd-instruksjonene er ikke streng nok. Fix-scope (ingen `.gitignore`-plaster — symptomet skal forsvinne, ikke skjules): (a) one-time `git rm` av den allerede pushede log-filen, (b) `_paths.resolve_git_root` halter når cwd er inni wiki — load-bearing fix som gjør resten umulig, (c) `_sibling.resolve_path` defensiv check (belt-and-suspenders), (d) CLAUDE.md eksplisitt invariant, (e) LLM-tråd anti-pattern dokumentasjon med tabell `cd .wiki/` → `_wiki.sync_pull` / `git -C <wiki_path>` i CLAUDE.md + headers i hver wiki-touching SKILL.md, (f) regression-test som auditerer prod-kode for `cd .wiki` / `os.chdir`-into-wiki.

## 50 (A) — Bug-fix batch 5 (post-44 triage)
[[mill-misc-fixes-5]](proposal-mill-misc-fixes-5.md)

Bugs identifisert etter at 44 ble spawnet og scope-låst. Tre strands: **#237** mill-start/plan max_review_rounds leser stale `review.*`-skjema istedenfor `roles.*` (port-bug fra task 34); **#238** `_status.update_field` strict-key kollisjon med auto-mode `blocked_reason`-flow (template mangler key eller helper trenger `add_if_missing`-flag); **#239** mill-start SKILL.md doc-bug (sier reviews i `<worktree_root>/reviews/` men er `task/reviews/`). Pluss observasjon: 14 stale worktrees i wts/ etter mill-merge-failures — rydd via mill-cleanup, langsiktig dekket av 46.

## 31 (A) — Simple Gemini Flash reviewer
[gemini-reviewer]

Add `_llm_gemini.py` (mirrors `_llm_claude.py`) plus reviewer-registry entries for Gemini variants. No new reviewer-strategy module needed once task 34's `_reviewer_single.py` is in place. Goal: offload review work from Sonnet weekly quota.

---

### Layer B (parallel)

## 40 (B) — mill-finalize: lift PR decision out of mill-merge
[[mill-finalize]](proposal-mill-finalize.md)

`mill-merge` lover *merge* men oppretter også PR-er, halter på `pr-pending`, og bærer en re-entry-path. Innfør nytt skill `mill-finalize` som er orchestrator-callable end-of-task: avgjør PR-vs-direkte basert på config, dispatcher til `/git-pr` (i PR-modus, etter `mill-merge-in` + push) eller `/mill-merge` (direkte). `mill-merge` reduseres til mill-spesifikke sjekker + squash. mill-go's Handoff Step 5 bytter `/mill-merge` mot `/mill-finalize`. Venter på 46 (home-md-states-teardown-split — ansvarsfordelingen mellom mill-merge og mill-cleanup endres der). ⚠ **Inneholder en config-key-rename-strand (`git.require-pr-to-base` → `git.require_pr_to_base`) — bruk backwards-compat-rollout** (les begge stavemåter under transition). Se top-level wiki-rule.

---

### Layer C (parallel)

## 33 (C) — Working-dir rename + portals redesign + junction cleanup
[[mill-paths-cleanup]](proposal-mill-paths-cleanup.md)

Coupled cleanup spanning 8 strands: rename `task/` -> `_mill/`, repoint `portals/<slug>` directly at the worktree's working-dir (drop wiki/active mechanism), drop the `.others` legacy junction, add `.portals` junction, document the task-files contract, fix Unicode-in-output, set `CLAUDE_PLUGIN_ROOT` Windows env var. Venter på 40 (mill-merge edits landet). Hardlink-drop-strand er fjernet — handled av #235 i task 44 i stedet (raskere bane).

## 13 (C) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py` per task 34's cluster shape: N parallel single-reviewers share a cached-content upload, a handler aggregates their outputs into one verdict. Builds on 31's `_llm_gemini.py` so Gemini Flash can be a worker. Venter på 31.

---

### Layer D (isolated — run alone)

## 30 (D) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Major redesign of post-discussion pipeline: Thread A (Opus) handles user discussion, Thread B (Sonnet) is a pure orchestrator that spawns subagents and reads short JSON verdicts. Adds a Planner subagent and a blocked-flow with resumable restart. Run isolated on top of cleaned-up infrastructure (paths, registry, helpers from Layers A-C).

## 48 (D) — Autonomous claim-to-merge wrapper (mill-autorun)
[[mill-autorun]](proposal-mill-autorun.md)

Tynn operator-facing skill som lukker det siste manuelle gapet mellom Thread A (mill-start --auto, Opus) og Thread B (orchestrator, Sonnet) etter task 30. Operator kjører `/mill-autorun [--slug X]`, skillet spawner Thread A som skriver discussion.md og termineres, deretter spawner Thread B som driver hele plan/implement/review/merge/self-report-loopen autonomt. Return til operator når Home.md viser `[done]` (eller `[pr-pending]` / blocked). ~50 linjer Python + SKILL.md. Venter på task 30 — 30's Thread B må designes med programmatisk invokasjon i tankene (ingen interaktive prompts inne i autonomous-loopen, halt-paths må commit `blocked_reason` til status.md). Ikke en daemon (det er task 16 mill-autofix sitt scope) — one-shot pipeline.


