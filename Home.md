# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

### Layer A (parallel)

## 46 (A) — Home.md state machine + split mill-merge teardown into mill-cleanup
[[home-md-states-teardown-split]](proposal-home-md-states-teardown-split.md) [active]

Utvid Home.md state-maskinen fra `[active]/[done]` til `[active]/[ready-to-merge]/[pr-pending]/[done]/[abandoned]` slik at mill-go's premature `[done]`-flip elimineres. Samtidig flytt mill-merge sitt teardown-ansvar (steg 8–10: worktree, branch, portal, active-dir) over til mill-cleanup, som kjøres fra parent og kan trygt fjerne child-worktrees. mill-cleanup absorberer også PR-reap: poll `gh pr view` for `[pr-pending]` tasks og finalize teardown når PR er merged. Fjerner self-deleting-worktree-design-smellen og lar mill-go's self-report se kildefiler. Blokker task 40 (mill-finalize).

**Folded in:**
- **#233** mill-go auto-merge: orchestrator cwd locks the worktree mill-merge tries to remove — løses ved at teardown flyttes til mill-cleanup som kjøres fra parent.
- **#232** `_worktree.remove_safe`: Windows 'Invalid argument' error ikke klassifisert som locked — `WorktreeError` aborter merge istedenfor å rute til den dokumenterte "close CC session and re-run"-pathen. Mappe `Invalid argument` til `WorktreeLockedError` som del av teardown-move til mill-cleanup.
- **#230** `millpy-merge-in-subagent.py` halter på "task '<slug>' is not [active] in Home.md (phase='done')" — sub-agentens gate aksepterer kun `[active]` mens mill-go's premature `[done]`-flip slipper igjennom. Blir obsolet når state-maskinen flippes til `[ready-to-merge]` istedenfor `[done]`. Sub-agentens gate må også aksepter `[ready-to-merge]`.
- **#256/#253/#252/#250/#242** (5 duplikater) mill-go Handoff pre-flipper Home.md `[done]` før mill-merge kjører — mill-merge krever `[active]` via `_marker`. Rotfiksed av `[ready-to-merge]`-state.
- **#257** mill-merge teardown etterlater cwd broken når worktree er låst — git deregistrerer worktree men dir overlever, påfølgende steps feiler med "not a git repository".
- **#244** partial worktree delete på Windows: `git worktree remove --force` feiler med "Invalid argument", `_worktree.remove_safe` misklassifiserer som fatal `WorktreeError` istedenfor `WorktreeLockedError`.


## 50 (A) — Bug-fix batch 5 (post-44 triage)
[[mill-misc-fixes-5]](proposal-mill-misc-fixes-5.md) [active]

Bugs identifisert etter at 44 ble spawnet og scope-låst. **#237** mill-start/plan max_review_rounds leser stale `review.*`-skjema istedenfor `roles.*`; **#238** `_status.update_field` strict-key kollisjon med `blocked_reason`-flow; **#239** mill-start SKILL.md doc-bug (`<worktree_root>/reviews/` vs `task/reviews/`). Foldet inn: **#246** mill-start SKILL.md stale `review.discussion.*` config-referanser; **#247** mill-plan step 4a mangler NIT-fix substep (inconsistent med mill-start step 4b); **#248** `_status.append_phase` skriver unquoted timestamps, spawn skriver quoted; **#249** mill-plan handoff med `approved=false` og ingen plan-review kjørt; **#251** test-review-common.py UnicodeEncodeError på Windows fra `→` i PASS-print; **#254** mill-merge-in SKILL.md: `sync_pull` mangler `slug=` kwarg; **#243** mill-go implementer: lange sesjoner hopper over final JSON report.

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

Add `_reviewer_cluster.py` per task 34's cluster shape: N parallel single-reviewers share a cached-content upload, a handler aggregates their outputs into one verdict. Builds on 31's `_llm_gemini.py` so Gemini Flash can be a worker. Foldet inn: **#255** reviewers.yaml mangler default cluster-entry — Flash/Medium i single+bulk-modus rubber-stamper holistic review; add `g25flash_cluster` entry med 3 workers + sonnetmedium handler, og advar mot single+bulk Flash for holistic roles.

---

### Layer D (isolated — run alone)

## 30 (D) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Major redesign of post-discussion pipeline: Thread A (Opus) handles user discussion, Thread B (Sonnet) is a pure orchestrator that spawns subagents and reads short JSON verdicts. Adds a Planner subagent and a blocked-flow with resumable restart. Run isolated on top of cleaned-up infrastructure (paths, registry, helpers from Layers A-C).

## 48 (D) — Autonomous claim-to-merge wrapper (mill-autorun)
[[mill-autorun]](proposal-mill-autorun.md)

Tynn operator-facing skill som lukker det siste manuelle gapet mellom Thread A (mill-start --auto, Opus) og Thread B (orchestrator, Sonnet) etter task 30. Operator kjører `/mill-autorun [--slug X]`, skillet spawner Thread A som skriver discussion.md og termineres, deretter spawner Thread B som driver hele plan/implement/review/merge/self-report-loopen autonomt. Return til operator når Home.md viser `[done]` (eller `[pr-pending]` / blocked). ~50 linjer Python + SKILL.md. Venter på task 30 — 30's Thread B må designes med programmatisk invokasjon i tankene (ingen interaktive prompts inne i autonomous-loopen, halt-paths må commit `blocked_reason` til status.md). Ikke en daemon (det er task 16 mill-autofix sitt scope) — one-shot pipeline.



## Add extends: inheritance to reviewers.yaml
[[reviewer-config-inheritance]](proposal-reviewer-config-inheritance.md)

Refactor wiki/reviewers.yaml so entries can declare extends: <other-entry> and inherit provider/model/effort/tooluse fields, overriding only what differs. Today's 5 entries already duplicate near-identical config rows; adding sonnet/opus/gemini variants compounds the redundancy. Parser changes live in _reviewers.py with cycle detection. Ship parser first (reads flat + extends), flip wiki/reviewers.yaml in a second commit. Defer until variant count grows past the break-even point of ~10 entries.

## Env-variable interpolation in config YAML
[[config-env-interpolation]](proposal-config-env-interpolation.md)

Add dollar-brace env interpolation to config values loaded by _config.py, then remove the machine config layer entirely. Per-machine overrides become shell env vars set in .bashrc/.profile. Eliminates _machine.py, config.machine.yaml template, and test-machine.py. config.local.yaml shrinks to hub_relative_path, wiki:, and verify.skip_known_broken.

## Speed up PS1 wrappers by invoking venv Python directly
[ps1-startup-speedup]

All 11 .millhouse/*.ps1 wrappers call 'uv run --project $latest' which validates the venv and pyproject.toml on every invocation (~200-500ms overhead). Replace with direct venv Python: '$latest\.venv\Scripts\python.exe'. The venv is already correct after update-plugins.ps1 — no need to re-validate. mill-setup's PS1-generation step (Phase 4.7) needs updating to emit the new form. Secondary: _probe_windows() in millpy-vscode.py spawns a powershell process each run for VS Code window detection — consider caching or skipping.
