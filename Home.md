# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

# Layer A (parallel)

## 52 (A) — Fix unit_tests/run-all destroying wiki during batch verify
[run-all-wiki-wipe-fix] [done]

During mill-go batch verify, run-all.py wiped the entire wiki clone (config.yaml, Home.md, .git all gone) -- likely via a worktree-removal test's shutil.rmtree fallback following the .wiki junction. Add a safe-rmtree guard to run-all.py's test fixtures and ensure test teardown cannot reach outside the test directory. Sources: #286.

## 55 (A) — Fix hardcoded _mill/ paths and mill-setup junction/config bugs
[[mill-path-hardcodes]](proposal-mill-path-hardcodes.md) [done]

Mill skills and scripts hardcode _mill/ and task/ paths instead of using resolve_task_path, breaking backward compat with in-flight pre-rename worktrees. Covers SKILL.md drift in mill-go/finalize/merge/start/plan (#284, #288, #291, #280) plus two mill-setup bugs: junctions land in git-root instead of cwd in subdir-hub mode (#293), and Phase 3.1 skips config.yaml block validation causing downstream KeyError (#294).

## 56 (A) — Fix mill-go/start/plan/merge runtime behavioral bugs
[[mill-go-runtime-bugs]](proposal-mill-go-runtime-bugs.md) [done]

Cluster of behavioral bugs causing silent data loss, blocked automation, or incorrect halts: dirty-worktree detection gaps (#282), interrupted resume path (#290), status.md deleted before use in merge (#285), PLUGIN_ROOT resolving to main worktree (#283, #292), holistic reviewer parser failure (#278), round-cap blocking fix-loop (#279), validator false halt (#281), status.md silently deleted (#289), missing cd-to-parent ban in implementer-brief (#287).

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

## Make implementer model configurable via config.yaml
[implementer-model-config] [done]

The implementer is hardcoded to Sonnet in _implementer_sonnet.py — both the module name and the model string inside it. To support switching models (e.g. Haiku for cheaper runs), the module should be renamed to be model-agnostic, a roles.implementer.model key added to wiki/config.yaml and the template, and millpy-implement.py updated to read and pass through the value. The sonnethigh reviewer entry (already in reviewers.yaml) is a prerequisite and is done.

## Wrap claude -p via psmux to use subscription instead of API credits
[[claude-p-wrapper]](proposal-claude-p-wrapper.md) [ready-to-merge]

Mill uses claude -p to spawn reviewers and implementers from a Python orchestration layer. On a Max subscription, -p calls bill as API credits rather than subscription usage -- three parallel sessions drain $200/month in a day. This task builds a drop-in wrapper using psmux (Windows-native tmux) that runs claude interactively, routes calls through the subscription, and preserves the LLM-agnostic Python abstraction layer. psmux supports send-keys and capture-pane natively on Windows (no WSL). Key challenges: output capture and ANSI stripping, sentinel protocol for detecting completion, JSON output format handling, and unique session IDs for parallel calls.

## Move config.yaml and agents.yaml from wiki to hub worktree
[[config-move-to-hub]](proposal-config-move-to-hub.md)

Wiki should contain only task state (Home.md, proposal-*.md). config.yaml and agents.yaml move to a committed location in the hub worktree, so concurrent machines never conflict on config during task runs. Config changes become ordinary git commits on the main branch.
