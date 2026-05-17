# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

# Layer A (parallel)

## 57 (A) — Move config.yaml and agents.yaml from wiki to hub worktree
[[config-move-to-hub]](proposal-config-move-to-hub.md) [active]

Wiki should contain only task state (Home.md, proposal-*.md). config.yaml and agents.yaml move to a committed location in the hub worktree, so concurrent machines never conflict on config during task runs. Config changes become ordinary git commits on the main branch.

---

# Layer D (isolated — run alone)

## 58 (D) — Activate psmux-based claude subprocess routing
[[claude-psmux-activate]](proposal-claude-psmux-activate.md)

Den forrige tasken `claude-p-wrapper` bygde infrastrukturen (`_psmux.py`, `_psmux_capture.py`, `millpy-claude-sub.py`) men aktiverte den ikke. `_llm_claude.py` kaller fortsatt `cmd /c claude -p` direkte. Denne tasken legger til `llm.claude.via_psmux` config-toggle (default `false`), wire opp `_llm_claude._invoke()` til å rute via `millpy-claude-sub.py` når flagget er `true`, og avklarer `session_id`/`resume`-semantikk i psmux-stien. Per-maskin opt-in via `.millhouse/config.local.yaml` så maskiner uten psmux installert fortsatt fungerer.

## 51 (D) — Config infra: env interpolation + agents.yaml inheritance
[[config-env-interpolation]](proposal-config-env-interpolation.md) [ready-to-merge]

Forutsetter task 57 squash-merged. To uavhengige config-forbedringer bundlet i én proposal:

**Strand A — env interpolation:** `_config.py` får en `${VAR:-default}`-interpolasjonspass etter overlay-merge, så machine-overridable verdier i `mill-config.yaml` kan styres med env vars (`MILL_CODE_REVIEWER=g25flash_cluster` o.l.). Det opprinnelige forslaget om å splitte `roles:` ut i en egen `roles.yaml`-fil utgår — sparse `mill-config.yaml` + env-interp dekker use-casen uten en ny fil.

**Strand B — agents.yaml inheritance:** Refactor `mill-agents.yaml` (plugin-template) til å støtte `extends: <other-entry>` som arver `provider/model/effort/tooluse`-felt og overrider kun det som avviker. Parser-endringer i `_reviewers.py` med cycle detection. Ship parser først (håndterer både flat og extends-form), flip template i andre commit. Break-even passert (~14 entries i dag).

## 30 (D) — Autonomous orchestrator pipeline
[[mill-orchestrator]](proposal-mill-orchestrator.md)

Major redesign of post-discussion pipeline: Thread A (Opus) handles user discussion, Thread B (Sonnet) is a pure orchestrator that spawns subagents and reads short JSON verdicts. Adds a Planner subagent and a blocked-flow with resumable restart. Run isolated on top of cleaned-up infrastructure (paths, registry, helpers from Layers A-C).

## 48 (D) — Autonomous claim-to-merge wrapper (mill-autorun)
[[mill-autorun]](proposal-mill-autorun.md)

Tynn operator-facing skill som lukker det siste manuelle gapet mellom Thread A (mill-start --auto, Opus) og Thread B (orchestrator, Sonnet) etter task 30. Operator kjører `/mill-autorun [--slug X]`, skillet spawner Thread A som skriver discussion.md og termineres, deretter spawner Thread B som driver hele plan/implement/review/merge/self-report-loopen autonomt. Return til operator når Home.md viser `[done]` (eller `[pr-pending]` / blocked). ~50 linjer Python + SKILL.md. Venter på task 30 — 30's Thread B må designes med programmatisk invokasjon i tankene (ingen interaktive prompts inne i autonomous-loopen, halt-paths må commit `blocked_reason` til status.md). Ikke en daemon (det er task 16 mill-autofix sitt scope) — one-shot pipeline.

---

# Layer Z (laveste prioritet)

## 13 (Z) — Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py` per task 34's cluster shape: N parallel single-reviewers share a cached-content upload, a handler aggregates their outputs into one verdict. Builds on 31's `_llm_gemini.py` so Gemini Flash can be a worker. Foldet inn: **#255** reviewers.yaml mangler default cluster-entry — Flash/Medium i single+bulk-modus rubber-stamper holistic review; add `g25flash_cluster` entry med 3 workers + sonnetmedium handler, og advar mot single+bulk Flash for holistic roles.

## 54 (Z) — Add Ollama as a local LLM provider for Mill implementation
[[implementer-ollama]](proposal-implementer-ollama.md)

Mill plans are detailed enough for a smaller local model to follow step by step. This task adds Ollama as a second LLM backend: a generic _llm_ollama.py provider (model + base_url from config), an _implementer_ollama.py, and a startup utility to launch ollama serve and pre-load the model. The base_url defaults to localhost:11434 but is overridable per machine in config.local.yaml, so workstations without a GPU can point to the shared RTX-5090 inference host on the LAN.

## 53 (Z) — Route Gemini reviews through subscription quota, not API key
[[gemini-subscription-billing]](proposal-gemini-subscription-billing.md)

Mill's _llm_gemini.py bills per token via API key, but the operator has a Google One AI Premium subscription covering Gemini Advanced at flat rate. The official Gemini CLI authenticates via OAuth and draws from the subscription quota instead. This task investigates whether mill can route Gemini calls through the CLI or OAuth to avoid per-token cost -- or documents why it is not possible.
