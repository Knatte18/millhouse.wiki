# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

# Layer A (parallel)

## 33 (A) — Working-dir rename + portals redesign + junction cleanup
[[mill-paths-cleanup]](proposal-mill-paths-cleanup.md) [done]

Coupled cleanup spanning 8 strands: rename `task/` -> `_mill/`, repoint `portals/<slug>` directly at the worktree's working-dir (drop wiki/active mechanism), drop the `.others` legacy junction, add `.portals` junction, document the task-files contract, fix Unicode-in-output, set `CLAUDE_PLUGIN_ROOT` Windows env var. Hardlink-drop-strand er fjernet — handled av #235 i task 44 i stedet (raskere bane).

**Folded in:**
- **#260** Drop `.active/` junction fra default wiki-config — dead weight etter task/-migrasjonen; `.active/` inneholder kun initial `task.md`-seed, ingenting annet leser den.
- **#55-mill-cleanup-hardening** mill-cleanup safety-hull: les `Home.md` som autoritativ done-kilde (ikke `status.md`), bruk `_wiki.read_junctions` for `junctions_cfg` (ikke `_config.load_config`), og strip junctions FØR enhver rekursiv sletting.
- **#259** mill-setup Phase 4/4.5b ignorerer `hub_relative_path` — `.wiki`-junction og gitignore-block plasseres ved git-toplevel istedenfor effective hub.
- **#277** wiki/config.yaml `paths.*` references `_mill/` but worktrees still have `task/` — covered by 33's rename strand.
- **#275** Wiki directory wiped mid `mill-plan` round 2 — junction-rm cascade; covered by 33's strip-junctions-before-rmtree strand.
- **#272** mill-go implementer Bash wiped wiki between batches — same junction-rm root cause.

## 13 (A) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py` per task 34's cluster shape: N parallel single-reviewers share a cached-content upload, a handler aggregates their outputs into one verdict. Builds on 31's `_llm_gemini.py` so Gemini Flash can be a worker. Foldet inn: **#255** reviewers.yaml mangler default cluster-entry — Flash/Medium i single+bulk-modus rubber-stamper holistic review; add `g25flash_cluster` entry med 3 workers + sonnetmedium handler, og advar mot single+bulk Flash for holistic roles.

## (A) — Add /mill-fold skill with active-task guard
[mill-fold] [done]

Create a `/mill-fold <issue> <target-slug>` skill that folds a GitHub issue (or scope item) into an existing Home.md backlog task. Both `mill-fold` and `mill-ghissues-to-tasks` must hard-block when the target task is marked `[active]`, `[ready-to-merge]`, or `[pr-pending]` — the plan is locked from spawn, and scope additions invalidate it. The rule belongs in the skill body / CLAUDE.md, not in personal memory.

## (A) — Small infra fixes batch 7
[mill-misc-fixes-7] [done]

Three small unrelated infra bugs. #273 mill-go needs a wiki health-check at start of each batch (current cryptic "Missing config" error when wiki was wiped between batches). #274 `_setup.create_hub_links` calls `_junction.create` without idempotency check, breaking `/mill-setup` re-runs. #276 `_status.append_phase` leaves stale `blocked_reason:` YAML field after advancing past blocked phase. Sources: #273, #274, #276.

## (A) — Subprocess handling: timeout + JSON-exit + Windows detach
[subprocess-fixes] [active]

Three subprocess-handling bugs cluster together. #269 `_subprocess.run(..., timeout=1800)` not enforced on Windows (claude ran 1938s, no `TimeoutExpired`). #270 downstream: `millpy-implement.py` falls back to commit-SHA inference because no JSON line was emitted on timeout. #271 `millpy-bg.py --_worker` detached subprocess writes 0 bytes to log when launched from VS Code integrated terminal; sentinel-poll never fires. Fix timeout enforcement, make implementer success-detection robust to timeouts, and fix detached-stdio handling on Windows. Sources: #269, #270, #271.

## (A) — Central safe-rmtree helper + ban direct rmtree
[safe-rmtree] [active]

Tredje wiki-wipe via test/script `shutil.rmtree` som fulgte junctions inn i shared state (mill-misc-fixes-7 batch 1 verify, 2026-05-13). Lag dedikert `_safe_rmtree.py` som er eneste tillatte måten mill-kode sletter dirs som kan inneholde junctions. Modulen (1) rekursivt detekterer NTFS reparse-points uavhengig av `junctions_cfg`, (2) strip-er dem via `_junction` før sletting, (3) refuser med `SystemExit` hvis target matcher wiki/portals/hub-rot. `_junction.py` beholder sitt eksisterende scope (junction CRUD) — sletting av worktree-trær er separat ansvar. Erstatt eksisterende `shutil.rmtree`/`rmdir /s`-callsites i mill scripts og tests med kall til den nye helperen. Legg til `run-all.py`-gate som grep-er etter direkte bruk utenfor whitelistet helper.

## (A) — Add status_md to paths config + refactor 14 callsites
[status-md-in-paths-config] [ready-to-merge]

`wiki/config.yaml` mangler `paths.status_md` selv om `discussion_file`, `plan_dir`, `reviews_dir` står der. 14 scripts (`millpy-inspect`, `millpy-spawn`, `millpy-cleanup`, `_status.py`, m.fl.) bygger `status.md`-path lokalt — flere uten `[compat]`-fallback. millpy-inspect rapporterer "(no active tasks)" som direkte konsekvens. Fix: (1) legg til `status_md: _mill/status.md` i `paths:`-blokken (mirror til `templates/wiki-config.yaml`); (2) lag `_paths.status_path(worktree)` helper med compat-fallback til `task/status.md` mens migrasjonen pågår; (3) refaktorer alle 14 callsites til å bruke helperen.

## (A) — Benchmark Gemini single-reviewers vs sonnetmax baseline
[bench-gemini-single-reviewers]

Empirisk test av 3 Flash Preview og 2.5 Pro som standalone single-reviewers — uten cluster-wrapper — målt mot sonnetmax som default-baseline. 2.5 Flash standalone er proven uforutsigbar; cluster fikser Flash-tier men er blokkert på NORCE-laptop (cache-servere mot brannmur). Trenger data på om 3 Flash Preview er mer stabil enn 2.5 Flash som single, og om 2.5 Pro er nær nok sonnetmax-kvalitet til å være NORCE-fallback. Tre måledimensjoner: (1) **verdien av funn** — antall reelle BLOCKING/NIT/GAP-issues fanget vs sonnetmax-baseline, hallusinasjonsrate, role-drift; (2) **timing** — wall-clock per review; (3) **kost** — $/run. Bruk #278's 169 KTok prompt + et utvalg kjente discussion/plan/code-prompts som golden-path. Avgrenset til Gemini single-reviewer — cluster og Claude er ute av scope.

---

# Layer B (depends on Layer A)

## (B) — Size-based reviewer switch (mechanism + configurable target)
[review-large-prompt-switch]

Estimate token count after bulk-prompt construction og override reviewer spec når threshold (default ~100 KTok) overskrides. Threshold + override-spec konfigurerbart i `wiki/config.yaml` under `roles.<role>.holistic.large_prompt`. Mekanismen er target-agnostisk — override-spec peker til hvilken som helst reviewer (Opus, Gemini cluster, Gemini single Pro, etc.). Konkret default-target velges etter bench-resultater. Logger notification når override trigger.

**Detection:** `len(prompt_text) // 4` for switch decision — char/4 is within ~10% of actual Claude token count for English + code, no dependencies, instant. Optionally call `anthropic.messages.count_tokens()` after the switch for exact logging.

**Depends on:** [bench-gemini-single-reviewers] — bench-resultatene avgjør om default-override peker til Opus (dyrt fallback), Gemini single Pro (1M context, billigere), eller Gemini cluster (kun ikke-NORCE-maskiner pga brannmur mot cache-servere).

Motivated by #278: 169 KTok bulk on mill-paths-cleanup caused Sonnet (both medium and max) to drift into implementer voice on holistic code-review. Sonnet defaults er kalibrert for normal-størrelse tasks (5–10 filer); store refactors (43 filer, 42 cards) sprenger den.

---

# Layer D (isolated — run alone)

## 51 (D) — Config infra: env interpolation + reviewers.yaml inheritance
[[config-env-interpolation]](proposal-config-env-interpolation.md) · [[reviewer-config-inheritance]](proposal-reviewer-config-inheritance.md)

**Strand A — roles.yaml split + env interpolation:** Flytt `roles:` ut av `config.yaml` og inn i separat `wiki/roles.yaml` (delt) + `.millhouse/roles.local.yaml` (per-worktree, identisk format). `config.local.yaml` slankes til `hub_relative_path`, `wiki:`, `verify:`. Machine-overrides via env vars (`${VAR:-default}` i wiki/roles.yaml) — ingen `~/.millhouse/config.machine.yaml`. Eliminerer `_machine.py`, `config.machine.yaml`-malen.

**Strand B — reviewers.yaml inheritance:** Refactor `wiki/reviewers.yaml` so entries can declare `extends: <other-entry>` and inherit provider/model/effort/tooluse fields, overriding only what differs. Parser changes in `_reviewers.py` with cycle detection. Ship parser first, flip yaml in a second commit. Defer until variant count grows past ~10 entries.

## 30 (D) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Major redesign of post-discussion pipeline: Thread A (Opus) handles user discussion, Thread B (Sonnet) is a pure orchestrator that spawns subagents and reads short JSON verdicts. Adds a Planner subagent and a blocked-flow with resumable restart. Run isolated on top of cleaned-up infrastructure (paths, registry, helpers from Layers A-C).

## 48 (D) — Autonomous claim-to-merge wrapper (mill-autorun)
[[mill-autorun]](proposal-mill-autorun.md)

Tynn operator-facing skill som lukker det siste manuelle gapet mellom Thread A (mill-start --auto, Opus) og Thread B (orchestrator, Sonnet) etter task 30. Operator kjører `/mill-autorun [--slug X]`, skillet spawner Thread A som skriver discussion.md og termineres, deretter spawner Thread B som driver hele plan/implement/review/merge/self-report-loopen autonomt. Return til operator når Home.md viser `[done]` (eller `[pr-pending]` / blocked). ~50 linjer Python + SKILL.md. Venter på task 30 — 30's Thread B må designes med programmatisk invokasjon i tankene (ingen interaktive prompts inne i autonomous-loopen, halt-paths må commit `blocked_reason` til status.md). Ikke en daemon (det er task 16 mill-autofix sitt scope) — one-shot pipeline.

---

# New tasks

Lagt til av `mill-add`. Kategoriser til A/B/C/D før `mill-spawn`.
