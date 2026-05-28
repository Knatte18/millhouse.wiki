# Tasks

# Layer A

## **#006:** V3 wiki adoption follow-up bugs [A]
[wiki-v3-followups](proposal-wiki-v3-followups.md) [ready-to-merge]

Six edge-case bugs in the V3 wiki daemon + render pipeline: stale state-file after abrupt kill, no-op remove skipping rerender, orphan proposal-*.md not cleaned, junction-strip missing .active, shutil.rmtree leaving read-only git objects on Windows, millpy-fix mis-classifying daemon file locks as transient.

## **#007:** mill-go / mill-plan loop hardening [A]
[mill-orchestration-loop-hardening](proposal-mill-orchestration-loop-hardening.md) [active]

Harden the current orchestration loop while the #000 redesign is still distant. Covers holistic-review file-commit gaps, NITs ignored on APPROVE, crash-recovery stale review files, oversized mill-plan batches, review-worker exit-without-JSON, false-positive overstep detection, and implementer-stuck mis-classification on home-dir targets.

## **#011:** CodeGuide support for .ipynb [A]
[codeguide-jupyter-support] [ready-to-merge]

Extend CodeGuide to generate overviews for .ipynb files comparable to .py output, with logic to truncate or skip large embedded output cells.

# Layer B

## **#013:** Replace manual layer letters with depends_on + isolated flags [B]
[task-deps-and-isolation](proposal-task-deps-and-isolation.md)

Replace the operator-assigned layer letter with two explicit fields per task: depends_on (list of slugs) and isolated (bool). Render does topo-sort to derive A/B/C... and Z. Home.md displays deps by task number (#NNN) but storage uses slugs since numbers can be recycled when tasks are deleted and re-added.

# Layer C

## **#014:** Share extended-title + render-order helpers across list views [C]
[shared-task-display-helpers](proposal-shared-task-display-helpers.md)

Extract extended_title(task) and render_order(tasks) from wiki/_render.py as reusable helpers. Apply in millpy-spawn (and any other task-listing script) so the operator sees the same Home.md-style title + ordering everywhere. Depends on #012 because that task rewrites the bucket logic; extracting helpers should sit on top of the final shape.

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

## **#005:** Replace powershell subprocess with winreg in mill-setup [Z]
[mill-setup-winreg]

Replace mill-setup's powershell.exe subprocess calls (Phase 4.7/4.8) with Python's stdlib `winreg`. Eliminates ~500 ms PS5 startup × 2 on every setup.

# Unspecified

## **#015:** Replace claude -p with psmux-routed LLM dispatch
[replace-claude-p-with-psmux](proposal-replace-claude-p-with-psmux.md)

Mill currently dispatches reviewers and implementers via 'claude -p', which bills against API credits. We need to route through interactive 'claude' inside a psmux session for subscription billing -- hard deadline 15. juni 2026. The 'llm.claude.psmux.via_psmux' flag and 'millpy-claude-sub.py' wrapper already exist but hang silently when enabled, so the flag is disabled. Preliminary diagnosis points at the wrapper's psmux session-spawn call using shell_argv=['pwsh', ...]: psmux PATH-resolves 'pwsh' to the 0-byte WindowsApps alias stub, no shell ever starts in the pane, and the wrapper hangs on its readiness marker. Primary fix is making the shell path configurable. Secondary suspects (Unicode idle-prompt detection, send-keys flags, fixed-sleep timing) listed in the proposal.

# Done

## **#008:** mill-merge / fixer teardown recovery [A]
[mill-merge-teardown-recovery](proposal-mill-merge-teardown-recovery.md) [done]

Make /mill-merge safely re-runnable and isolate the fixer subprocess from git state. Archive-tag conflicts, git-merge-continue editor hang, downstream phase-gate crash on missing status.md, fixer GIT_DIR + git-config pollution.

## **#009:** Sub-project repo (hub_relative_path) support [A]
[hub-relative-path-support](proposal-hub-relative-path-support.md) [done]

Fix path assumptions that break mill in sub-project repo setups. Strict _config.load_config to fail loudly on swapped args, plus call-site fixes in mill-claim, mill-spawn, mill-go step 4.5, _wiki.health_check, and millpy-review-code.

## **#010:** Background worker + shell-metadata edge cases [A]
[bg-worker-and-shell-edge-cases](proposal-bg-worker-and-shell-edge-cases.md) [done]

Three environment edge cases: _bg.is_bg_worker_alive crashes with WinError 87 on stale PIDs, millpy-bg never writes its EXIT sentinel on early child crashes, and harness shell metadata claims PowerShell while the Bash tool is POSIX.

## **#012:** Audit and clean up stale V2 references [Z]
[stale-v2-references-audit](proposal-stale-v2-references-audit.md) [done]

Audit plugins/mill/ for leftover V2 references after the V3 wiki migration. Concrete instance: mill-setup's Home.md check still says "v2 shape detected" — it does the right thing (do not overwrite) for the wrong documented reason. Same kind of stale logic + doc rot likely lives in mill-claim, mill-spawn, mill-cleanup, mill-add, mill-fold, mill-groom.
