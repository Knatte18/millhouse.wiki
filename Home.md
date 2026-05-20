# Tasks

## ⚠ Wiki/config.yaml er delt resource

Wiki er et separat repo som oppdateres fortløpende — pushes til wiki er øyeblikkelig live på alle maskiner. Plugin-kode, derimot, deploys per-maskin via `update-plugins.ps1`. Tasks som endrer schemaen på `wiki/config.yaml` (rename keys, restrukturere blokker, fjerne keys andre kode leser) MÅ enten:

- **Kjøres alene (egen layer)** — ingen parallelle tasks som leser samme config
- **OG bruke backwards-compat-rollout:** Implementer kode som leser BÅDE gammel og ny schema (med ny som kanonisk hvis tilstede). Squash til main + deploy på alle maskiner FØRST. Først DA flip wiki til ny schema. Cleanup-commit som fjerner gammel-schema-fallback kommer senere.

Fanget etter at task 34 ble pushet til wiki uten matching main-deploy 2026-05-09 og blokkerte alle parallelle worktrees med `KeyError: 'review'`.

---

# Layer A (parallel)

## Dedicated fixer agent for post-holistic-review fix cycles
[[holistic-fix-agent]] [done]

After a holistic code review the current fix cycle tries to resume the original implementer session (--resume), but holistic review spans multiple batch implementers so there is no single session to resume. A dedicated fixer agent (Haiku) solves this cleanly: it receives the holistic review file, the relevant plan batches, and the affected files, and applies targeted fixes without needing the implementer conversation history. The plan is the source of design intent -- it was authored by Opus/Sonnet and multi-round reviewed -- so the fixer has sufficient context. If a review finding conflicts with the plan, the fixer escalates rather than blindly applying the change. This removes the need for psmux keepalive and session resume in the fix cycle, simplifies mill-go infrastructure, and is a prerequisite before tackling task 30 (autonomous orchestrator) whose fix flows must be well-defined.

## Accumulated bug fixes
[mill-bug-fixes] [done]

Seven bugs logged during recent mill-go/mill-plan/mill-start sessions. The CC planning this task must read all linked GitHub issues in full before writing the plan -- each issue contains reproduction steps, root-cause analysis, and fix hints that are not repeated here. Sources: #354 holistic APPROVE review file not committed; #353 millpy-bg EXIT marker missing on crash; #352 implementer exits 0 with dirty tree; #351 llm.claude unknown key spam; #350 _config.py stale docstring; #349 mill-start SKILL.md hardcoded venv paths; #346 mill-plan phase not set to planned after approve.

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
[[hub-active-slug]](proposal-hub-active-slug.md)

Review scripts detect the active task from the git branch name, which only works from a task worktree. Add an empty _mill/<slug>.active file written to the hub by mill-spawn/mill-claim and deleted by mill-cleanup. find_active_slug falls back to globbing _mill/*.active when branch detection fails, enabling hub-side review invocations without --slug.

## Replace psmux marker protocol with idle-prompt detection
[[psmux-idle-prompt-detection]](proposal-psmux-idle-prompt-detection.md)

The MILL_BEGIN/MILL_END marker protocol injected into every prompt prevents manual interaction with psmux sessions and clutters Claude's context. The TUI idle prompt already signals response completion -- we can replace marker-based polling with idle-prompt detection (submit, wait for prompt to return, capture new content) and remove the footer injection entirely. Also needs unit test coverage for the bullet-prefix bug found during initial testing.

## Fix mill-setup PS profile venv injection
[[mill-setup-profile-dedup]](proposal-mill-setup-profile-dedup.md)

mill-setup injects a venv activation block into the PowerShell profile at setup time. Two bugs: it does not check for an existing block before writing (causing duplicates on re-run), and it does not handle OneDrive-redirected Documents folders correctly (resolving the wrong profile path). Additionally, the injection may be unnecessary since all mill scripts use the explicit cache venv path directly.

## Replace git subprocess calls with pygit2
[pygit2-git-ops] [ready-to-merge]

Mill scripts spawn a new git process per operation, costing ~150ms on Windows per call (process startup plus potential Defender scanning). pygit2 is a Python binding to libgit2 (a C library) that runs git operations in-process with no subprocess overhead. It ships Windows wheels on PyPI, installs via uv add pygit2, and has a full worktree API (list_worktrees, lookup_worktree, add_worktree) covering exactly what mill needs. Replacing the subprocess git calls in the hot paths (_paths.py, millpy-status.py, and similar) would eliminate roughly 280ms of git overhead per script invocation without requiring a daemon or caching infrastructure.
