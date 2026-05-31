# Tasks

# Layer A

## **#016:** mill-go / mill-merge / plan-validator follow-up bugs (round 2) [A]
[mill-orchestration-hardening-r2](proposal-mill-orchestration-hardening-r2.md) [ready-to-merge]

Six follow-up bugs across mill-go, mill-merge, and plan-validator that surfaced after #007 and #008. Builder cleanliness gate trips on its own commit_sha write; millpy-fix reports stuck-logic on commit-without-JSON; plan-validator allows run-all.py verify; load_config warns on in-use pipeline keys; mill-merge archive-tag crashes when cache lags; mill-merge-in keeps wrong side on modify/delete-as-replacement.

# Layer B

## **#013:** Replace manual layer letters with depends_on + isolated flags [B]
[task-deps-and-isolation](proposal-task-deps-and-isolation.md) [active]

Replace the operator-assigned layer letter with two explicit fields per task: depends_on (list of slugs) and isolated (bool). Render does topo-sort to derive A/B/C... and Z. Home.md displays deps by task number (#NNN) but storage uses slugs since numbers can be recycled when tasks are deleted and re-added.

# Layer D

## **#000:** Autonomous orchestrator pipeline [D]
[mill-orchestrator](proposal-mill-orchestrator.md)

Split the pipeline. Thread A (Opus) writes discussion.md and exits. Thread B (Sonnet) is a pure orchestrator: spawns subagents per phase, reads only JSON verdicts, never reads source files. Planning becomes a separate Opus subagent.

## **#001:** Autonomous claim-to-merge wrapper (mill-autorun) [D]
[mill-autorun](proposal-mill-autorun.md)

Operator-facing skill that wires Thread A (mill-start, Opus) to Thread B (orchestrator from #0). One-shot pipeline from claim to merge, ~50 lines of glue. Depends on #0.

# Layer Z

## **#002:** Handler/cluster reviewer [Z]
[cluster-reviewer](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py`: N parallel single-reviewers share a cached-content upload; a handler aggregates their outputs into one verdict. Builds on `_llm_gemini.py` so Flash can be a worker.

## **#003:** Add Ollama as a local LLM provider for Mill implementation [Z]
[implementer-ollama](proposal-implementer-ollama.md)

Add Ollama as a local LLM backend for the implementer. Generic `_llm_ollama.py` + per-machine `base_url` override so GPU-less workstations can point to a shared inference host.

## **#004:** Route Gemini reviews through subscription quota, not API key [Z]
[gemini-subscription-billing](proposal-gemini-subscription-billing.md)

Route Gemini reviews through the Google One Premium subscription (via Gemini CLI / OAuth) instead of pay-per-token API key — or document why it can't be done.

## **#018:** haiku-4-5 implementer reliability (hang + path mangle) [Z]
[haiku-implementer-reliability](proposal-haiku-implementer-reliability.md) [active]

Two model-specific implementer bugs only seen with haiku-4-5. Implementer CLI runs to 1800s timeout with no observable output (no JSON, file writes, or commits). On at least one run haiku materialised six files at worktree root with underscore-flattened names and modified files outside batch scope. Sonnet and Opus do not exhibit either; if haiku is to remain a supported implementer tier, the prompt / stream-json wiring needs investigation.

# Unspecified

## **#015:** Replace claude -p with psmux-routed LLM dispatch
[replace-claude-p-with-psmux](proposal-replace-claude-p-with-psmux.md)

Mill currently dispatches reviewers and implementers via 'claude -p', which bills against API credits. We need to route through interactive 'claude' inside a psmux session for subscription billing -- hard deadline 15. juni 2026. The 'llm.claude.psmux.via_psmux' flag and 'millpy-claude-sub.py' wrapper already exist but hang silently when enabled, so the flag is disabled. Preliminary diagnosis points at the wrapper's psmux session-spawn call using shell_argv=['pwsh', ...]: psmux PATH-resolves 'pwsh' to the 0-byte WindowsApps alias stub, no shell ever starts in the pane, and the wrapper hangs on its readiness marker. Primary fix is making the shell path configurable. Secondary suspects (Unicode idle-prompt detection, send-keys flags, fixed-sleep timing) listed in the proposal.

# Done

## **#005:** Replace powershell subprocess with winreg in mill-setup [Z]
[mill-setup-winreg] [done]

Replace mill-setup's powershell.exe subprocess calls (Phase 4.7/4.8) with Python's stdlib `winreg`. Eliminates ~500 ms PS5 startup × 2 on every setup.

## **#017:** Wiki-daemon + bg-worker + test-suite robustness on Windows [A]
[infra-robustness-windows](proposal-infra-robustness-windows.md) [done]

Four cross-cutting infrastructure follow-ups exposed by concurrent mill-go runs and Windows session edges. wiki _client.set_phase raises bare TimeoutError under concurrent load; test-fold flakes on daemon-startup race; _bg.is_bg_worker_alive crashes on chained SystemError; millpy-bg children killed by Windows logout and monitor cannot distinguish stuck from died. All fixes are on the client / harness / test-infra side of the daemon-or-worker boundary.
