# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

# Layer D (isolated — run alone)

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


## Replace powershell subprocess with winreg in mill-setup
[mill-setup-winreg]

mill-setup Phase 4.7 and 4.8 spawn powershell.exe to set User environment variables via [System.Environment]::SetEnvironmentVariable. PS5 startup costs ~500ms due to CLR bootstrap and Defender scanning. Replacing these two calls with Python winreg (stdlib, no extra dependency) eliminates the subprocess entirely -- near-zero overhead, identical result. Small targeted change; no logic to migrate.

## Adopt V3 wiki module in V2 scripts
[wiki-v3-adoption] [active]

Replace all V2 _wiki.py call sites (git -C, wiki_lock, ad-hoc sync_pull) with the new V3 wiki module API (wiki.read, wiki.write_commit_push, wiki.lock). Covers all millpy-*.py CLIs and _*.py helpers that currently call _wiki functions directly. The V3 module is now live in cache after the v3-wiki-module merge.

## Isolate verify PYTHONPATH so tests validate worktree code
[[wiki-v3-verify-isolation]](proposal-wiki-v3-verify-isolation.md) [done]

Verify commands run with PYTHONPATH inherited from the parent shell, which mill skills set to the plugin cache. The resulting test subprocess imports a mix of V2 cache and V3 worktree modules and fails in confusing ways unrelated to whatever verify is meant to check. Fix is one line in plan/template verify strings: prepend PYTHONPATH= (or switch to uv run --isolated) so tests test the worktree under change. Prerequisite for wiki-v3-batch3-finish; see _mill/handoff.md on the wiki-v3-adoption branch for diagnosis.

## Finish V3 wiki adoption — complete batch 3 port and test sweep
[[wiki-v3-batch3-finish]](proposal-wiki-v3-batch3-finish.md) [done]

Pick up from wiki-v3-adoption (branch hanf/wiki-v3-adoption, not main): finish shipping-code cards 25, 26 (partial in worktree), 28, 29; run the test sweep cards 36/37/38 across ~25 test files; and root-cause any V3-daemon-startup-timeout that survives the verify-isolation fix. Planner should produce smaller batches than wiki-v3-adoption did (see issue #371). Hard prerequisite: wiki-v3-verify-isolation must land first, otherwise tests fail for environmental reasons that mask real work. Full per-card status in _mill/handoff.md on the parent branch.

## Green the unit test suite on wiki-v3-adoption so it can merge to main
[wiki-v3-test-suite-green] [ready-to-merge]

Branch hanf/wiki-v3-adoption is otherwise complete but 11 of 77 unit tests fail. Three distinct root causes documented in [issue #377](https://github.com/Knatte18/millhouse/issues/377): (1) Windows daemon log file lock from RotatingFileHandler not closed in WikiServer.on_stop -- affects 8 test files; (2) test-bg-launcher fixture doesn't seed Home.md with the test branch's slug; (3) test-fold.py uses raw shutil.rmtree instead of _safe_rmtree. Fix all three so verify is fully green, then wiki-v3-adoption can merge to main. Hard prerequisite -- per project rule, no defective code lands on main.
