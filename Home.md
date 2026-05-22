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


## Write active-slug indicator file in hub
[[hub-active-slug]](proposal-hub-active-slug.md) [done]

Review scripts detect the active task from the git branch name, which only works from a task worktree. Add an empty _mill/<slug>.active file written to the hub by mill-spawn/mill-claim and deleted by mill-cleanup. find_active_slug falls back to globbing _mill/*.active when branch detection fails, enabling hub-side review invocations without --slug.

## Replace psmux marker protocol with idle-prompt detection
[[psmux-idle-prompt-detection]](proposal-psmux-idle-prompt-detection.md) [done]

The MILL_BEGIN/MILL_END marker protocol injected into every prompt prevents manual interaction with psmux sessions and clutters Claude's context. The TUI idle prompt already signals response completion -- we can replace marker-based polling with idle-prompt detection (submit, wait for prompt to return, capture new content) and remove the footer injection entirely. Also needs unit test coverage for the bullet-prefix bug found during initial testing.

## Set MILL_PYTHON via mill-setup, use in all skill invocations
[mill-python-env-var] [done]

All SKILL.md files and CLAUDE.md reference the mill Python executable as "${CLAUDE_PLUGIN_ROOT}/.venv/Scripts/python.exe", which is verbose and fills Claude's context on multi-step tasks. mill-setup should write MILL_PYTHON (pointing to the cache venv Python) into .claude/settings.local.json -- CC's per-machine env config, gitignored, loaded automatically. CLAUDE.md's Script invocation section and all ~15-20 SKILL.md files are then updated to use "$MILL_PYTHON" in place of the full path. mill-setup refreshes the value on re-run after update-plugins.ps1.

## Fix unit test isolation leaks (git repo context and subprocess mocks)
[fix-test-isolation-leaks] [active]

Three unit tests fail consistently because of test isolation gaps. test-review-cli-error-envelope.py calls the discussion review CLI from bare temp directories that lack a git repo, so the CLI aborts on startup instead of exercising the intended error path. test-cleanup.py hits the same root cause. test-vscode-processes.py fails because the subprocess probe that reads live VS Code window titles is not patched, so the user's actual running VS Code windows bleed into assertions that expect controlled mock output. Fix: initialise a minimal git repo in the affected test fixtures, and patch the VS Code probe subprocess call in test-vscode-processes.py.

## Replace powershell subprocess with winreg in mill-setup
[mill-setup-winreg]

mill-setup Phase 4.7 and 4.8 spawn powershell.exe to set User environment variables via [System.Environment]::SetEnvironmentVariable. PS5 startup costs ~500ms due to CLR bootstrap and Defender scanning. Replacing these two calls with Python winreg (stdlib, no extra dependency) eliminates the subprocess entirely -- near-zero overhead, identical result. Small targeted change; no logic to migrate.
