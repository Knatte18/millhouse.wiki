# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

### Layer A (parallel)

## 51 (A) — Config infra: env interpolation + reviewers.yaml inheritance
[[config-env-interpolation]](proposal-config-env-interpolation.md) · [[reviewer-config-inheritance]](proposal-reviewer-config-inheritance.md)

**Strand A — roles.yaml split + env interpolation:** Flytt `roles:` ut av `config.yaml` og inn i separat `wiki/roles.yaml` (delt) + `.millhouse/roles.local.yaml` (per-worktree, identisk format). `config.local.yaml` slankes til `hub_relative_path`, `wiki:`, `verify:`. Machine-overrides via env vars (`${VAR:-default}` i wiki/roles.yaml) — ingen `~/.millhouse/config.machine.yaml`. Eliminerer `_machine.py`, `config.machine.yaml`-malen.

**Strand B — reviewers.yaml inheritance:** Refactor `wiki/reviewers.yaml` so entries can declare `extends: <other-entry>` and inherit provider/model/effort/tooluse fields, overriding only what differs. Parser changes in `_reviewers.py` with cycle detection. Ship parser first, flip yaml in a second commit. Defer until variant count grows past ~10 entries.

## 53 (A) — Speed up PS1 wrappers by invoking venv Python directly
[[ps1-startup-speedup]](proposal-ps1-startup-speedup.md) [ready-to-merge]

Benchmark-first task: profile each layer (uv run, Python import, _probe_windows, per-worktree config reads) to find the actual bottleneck before touching anything. Root hypothesis: uv er rask (Rust), men løses én gang per PS1-kall — ikke én gang totalt. Kandidater: erstatt `uv run` med direkte venv Python-path i mill-setup's PS1-generering (mill-setup skriver stien én gang, alle etterfølgende kall bruker den uten uv-overhead); skip/lazy-load `_probe_windows()` PowerShell-spawn i millpy-vscode.py; hardcode `$latest` istedenfor cache-scan på hvert kall.

---

### Layer C (parallel)

## 33 (C) — Working-dir rename + portals redesign + junction cleanup
[[mill-paths-cleanup]](proposal-mill-paths-cleanup.md)

Coupled cleanup spanning 8 strands: rename `task/` -> `_mill/`, repoint `portals/<slug>` directly at the worktree's working-dir (drop wiki/active mechanism), drop the `.others` legacy junction, add `.portals` junction, document the task-files contract, fix Unicode-in-output, set `CLAUDE_PLUGIN_ROOT` Windows env var. Hardlink-drop-strand er fjernet — handled av #235 i task 44 i stedet (raskere bane).

**Folded in:**
- **#260** Drop `.active/` junction fra default wiki-config — dead weight etter task/-migrasjonen; `.active/` inneholder kun initial `task.md`-seed, ingenting annet leser den.
- **#259** mill-setup Phase 4/4.5b ignorerer `hub_relative_path` — `.wiki`-junction og gitignore-block plasseres ved git-toplevel istedenfor effective hub.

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

## Harden mill-cleanup against wiki deletion
[mill-cleanup-hardening]

mill-cleanup har tre safety-hull: (1) leser status.md som kilde for done-state istedenfor Home.md — faller med 'unreadable' når task/ er fjernet av cleanup-commit; (2) kaller _config.load_config for junctions_cfg og får {} tilbake, ingenting strippes; (3) 'git worktree remove' feiler stille etter cleanup-commit uten fallback til junction-safe sletting. Fiks alle tre: Home.md som autoritativ kilde, _wiki.read_junctions for junctions_cfg, og alltid strip-then-delete sekvens FØR enhver rekursiv sletting.
