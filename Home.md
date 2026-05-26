# Tasks

# Layer D

## Autonomous orchestrator pipeline [#0, D]
[mill-orchestrator](proposal-mill-orchestrator.md)

Split the pipeline. Thread A (Opus) writes discussion.md and exits. Thread B (Sonnet) is a pure orchestrator: spawns subagents per phase, reads only JSON verdicts, never reads source files. Planning becomes a separate Opus subagent.

## Autonomous claim-to-merge wrapper (mill-autorun) [#1, D]
[mill-autorun](proposal-mill-autorun.md)

Operator-facing skill that wires Thread A (mill-start, Opus) to Thread B (orchestrator from #0). One-shot pipeline from claim to merge, ~50 lines of glue. Depends on #0.

# Layer Z

## Handler/cluster reviewer [#2, Z]
[cluster-reviewer](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py`: N parallel single-reviewers share a cached-content upload; a handler aggregates their outputs into one verdict. Builds on `_llm_gemini.py` so Flash can be a worker.

## Add Ollama as a local LLM provider for Mill implementation [#3, Z]
[implementer-ollama](proposal-implementer-ollama.md)

Add Ollama as a local LLM backend for the implementer. Generic `_llm_ollama.py` + per-machine `base_url` override so GPU-less workstations can point to a shared inference host.

## Route Gemini reviews through subscription quota, not API key [#4, Z]
[gemini-subscription-billing](proposal-gemini-subscription-billing.md)

Route Gemini reviews through the Google One Premium subscription (via Gemini CLI / OAuth) instead of pay-per-token API key — or document why it can't be done.

## Replace powershell subprocess with winreg in mill-setup [#5, Z]
[mill-setup-winreg]

Replace mill-setup's powershell.exe subprocess calls (Phase 4.7/4.8) with Python's stdlib `winreg`. Eliminates ~500 ms PS5 startup × 2 on every setup.
