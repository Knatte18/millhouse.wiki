# Tasks

# Layer A

## **#057:** Wiki daemon error-log leak and stale plugin-cache config validation produce misleading noise [A]
[mill-background-noise-and-stale-config](proposal-mill-background-noise-and-stale-config.md)

The daemon's top-level empty-payload JSONDecodeError guard is fixed, but the same stderr line still leaks through the outer generic except-Exception handler at ERROR severity from several different call paths (review prepare, implement finalize, review-discussion prepare) -- reproduced live repeatedly. Separately, _config.resolve_plugin_template_path still reads the installed plugin cache with no dev-checkout override, so warn_unknown_keys false-positives on config keys that landed in the worktree's own template but not yet in the cached one.

## **#058:** mill-go CLI dispatch robustness, wiki-RPC stalls, and briefs_dir path-resolution gaps [A]
[mill-go-cli-dispatch-and-path-gaps](proposal-mill-go-cli-dispatch-and-path-gaps.md)

millpy-implement.py's default stage still falls through to subprocess/psmux dispatch with no dispatch==agent guard, hanging bare invocations to the Bash tool timeout. mill-go's Resume section for state=running resets to a fresh batch start with no partial-commit check. Every review CLI's prepare() round-trips through the wiki daemon's _dispatch() retry loop (4x30s + backoff, ~134s worst case) via find_active_slug/load_task_title, which is the real root cause behind several independently-diagnosed ~2min hang reports; the daemon's single-threaded accept loop also serializes concurrent callers, which one report misdiagnosed as a stale lock. resolve_hub_path's fallback still escapes to the main worktree instead of the local task worktree at 5 remaining briefs_dir call sites.

## **#059:** mill-plan review severity counting and validation schema gaps [A]
[mill-plan-review-validation-gaps](proposal-mill-plan-review-validation-gaps.md)

parse_blocking_count only recognizes BLOCKING/NIT -- MAJOR/MINOR and MEDIUM/HIGH severity labels are invisible to both counters, so mill-plan's step 4c auto-approves rounds containing real compile breaks as if cosmetic-only. Separately, _plan_validate._REQUIRED_CARD_FIELDS unconditionally requires Commit, with no `none` literal accepted the way Edits/Creates/Deletes/Moves already allow, so a verification-only card can't be expressed.

## **#060:** Skill doc/table accuracy gaps across mill-groom, mill-start/mill-plan, and implementer-brief [A]
[mill-skill-docs-and-tooling-accuracy](proposal-mill-skill-docs-and-tooling-accuracy.md)

mill-groom's Entry checks still verify the stale .millhouse/wiki/ junction path instead of .wiki. mill-start's Agent-mode dispatch section never names the --agent-output flag that millpy-review-discussion.py --stage finalize unconditionally requires. Neither implementer-brief.md nor python-build/SKILL.md mentions uvx for ephemeral lint invocations, risking an accidental uv add mutation. mill-start's step 4b appends phase discussion-fix-rN on a fix-round loop-break, but mill-plan's entry table has no row for it, leaving an interrupted task stuck with no recognized entry point.

## **#061:** Batch review/verify pipeline doesn't account for cross-batch state changes [A]
[mill-review-verify-pipeline-state-gaps](proposal-mill-review-verify-pipeline-state-gaps.md)

millpy-review-code.py's holistic prepare discards the sources half of compute_moves_union()'s return value instead of merging it into deletes_union as the helper's own docstring requires, so a Context ref pointing at a batch's pre-move path hard-fails resolve_ref_paths once a later batch has moved it away. _plan_dag.iter_batch_verifies() unconditionally walks every batch in topo order with no notion of a later batch reverting an earlier one's target, so millpy-fix.py's holistic finalize replays a now-deleted build target's verify command and fails. mill-merge-in's Step 4 calls that same iter_batch_verifies() with no phase/implementation gate, so invoking merge-in before any batch is implemented dispatches a vacuous verify-fix.

# Someday

## **#000:** Autonomous orchestrator pipeline
[mill-orchestrator](proposal-mill-orchestrator.md)

Split the pipeline. Thread A (Opus) writes discussion.md and exits. Thread B (Sonnet) is a pure orchestrator: spawns subagents per phase, reads only JSON verdicts, never reads source files. Planning becomes a separate Opus subagent.

## **#001:** Autonomous claim-to-merge wrapper (mill-autorun)
[mill-autorun](proposal-mill-autorun.md)

Operator-facing skill that wires Thread A (mill-start, Opus) to Thread B (orchestrator from #0). One-shot pipeline from claim to merge, ~50 lines of glue. Depends on #0.

## **#002:** Handler/cluster reviewer
[cluster-reviewer](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py`: N parallel single-reviewers share a cached-content upload; a handler aggregates their outputs into one verdict. Builds on `_llm_gemini.py` so Flash can be a worker.

## **#003:** Add Ollama as a local LLM provider for Mill implementation
[implementer-ollama](proposal-implementer-ollama.md)

Add Ollama as a local LLM backend for the implementer. Generic `_llm_ollama.py` + per-machine `base_url` override so GPU-less workstations can point to a shared inference host.

## **#004:** Route Gemini reviews through subscription quota, not API key
[gemini-subscription-billing](proposal-gemini-subscription-billing.md)

Route Gemini reviews through the Google One Premium subscription (via Gemini CLI / OAuth) instead of pay-per-token API key — or document why it can't be done.

# Done

## **#047:** Fix codeguide-update scope resolution on stacked branches and resolve_scope.py branch-name parsing
[codeguide-scope-resolution-fixes](proposal-codeguide-scope-resolution-fixes.md) [done]

Three bugs sharing the same fix surface (resolve_scope.py + calling skills): codeguide-update default no-arg scope resolution picks main..HEAD instead of the declared parent branch from status.md on stacked task branches (#621, #617); resolve_scope.py does not recognize checkpoint branch names (non-hex tokens), causing mill-merge-in Step 5 scope arg to silently fall through to _explicit_scope() path producing garbage results (#611).

## **#048:** Fix nit-enforcement gate marker gaps, NIT-dispatch wording, implementer liveness probe, and Haiku false-completion
[mill-go-nit-gate-and-dispatch-gaps](proposal-mill-go-nit-gate-and-dispatch-gaps.md) [done]

Five mill-go dispatch and nit-gate reliability gaps: the nits-fixed-<scope> phase marker required by _nit_gate.compute_unfixed_nits is never written by any APPROVE branch in mill-go/SKILL.md (#619) and is absent from Handoff recovery docs (#612); the no-action-required carve-out reads as a dispatch-skip permission rather than an in-pass-fixer judgment (#609); implementer dispatch lacks the liveness probe that reviewer/fixer dispatches have (#610); Haiku as the default implementer model fabricates false-completion reports on large batches (#616).

## **#049:** Fix mill-start instruction gaps, baseline long-path on Windows, and language skill tooling reliability
[mill-start-and-baseline-tooling-gaps](proposal-mill-start-and-baseline-tooling-gaps.md) [done]

Six skill instruction and tooling reliability gaps: mill-start Entry step 2 calls slug_from_branch(cfg) before step 3 loads cfg, crashing with AttributeError (#618); GAPS_FOUND review branch gives no instruction for NOTE findings (#613); millpy-implement --stage baseline fails with Filename too long on Windows on deep-path repos (two reports: #615, #620); dotnet build/test floods LLM context with whole-solution MSBuild noise and needs --nologo -clp:ErrorsOnly as the default in csharp-build/csharp-testing (#622); git-commit goimports step silently skips when goimports is missing from PATH (#614).

## **#050:** Explore and adopt Claude Code fork-agents in mill orchestration
[explore-fork-agent-opportunities](proposal-explore-fork-agent-opportunities.md) [done]

Investigate where Claude Code's native fork-agent capability (continues from the parent's own context instead of starting fresh) could replace or supplement mill's current fresh-context Agent dispatches, propose concrete adoption sites, discuss, then implement approved fixes.

## **#051:** Port mill to POSIX, not just Windows
[posix-cross-platform-port](proposal-posix-cross-platform-port.md) [done]

millhouse was built assuming Windows throughout: hardcoded .venv\Scripts\python.exe paths, winreg for env vars, USERPROFILE, and pwsh/.ps1 as the only shell target. Bootstrapping the repo from scratch on a fresh native Linux machine surfaced these one by one. mill-setup itself is now fully ported (dual support, same if os.name == "nt" pattern _junction.py already uses), along with update-plugins.sh (POSIX counterpart to update-plugins.ps1) and several real portability bugs in _gitignore.py, _winenv.py, vscode-tasks.json, and a handful of test fixtures. What remains: sweep the rest of plugins/mill/skills/*/SKILL.md and scripts/*.py for the same class of Windows-only assumptions -- most skill docs still show PowerShell-only invocation examples. See the proposal for the full list of what's done, what's left, and a few unrelated pre-existing bugs found along the way that are explicitly out of scope here.

## **#052:** Unhandled exceptions in mill-go orchestration components should degrade gracefully
[mill-orchestration-crash-hardening](proposal-mill-orchestration-crash-hardening.md) [done]

_llm_claude.cleanup_session still unconditionally shells out to psmux and neither it nor _subprocess_util.run catches FileNotFoundError when the binary is absent under agent-mode dispatch. The wiki daemon's _handle_connection still logs a raw JSONDecodeError on every empty/malformed probe instead of treating it as benign.

## **#053:** mill-finalize/mill-merge corrupt or mishandle _mill/status.md and task_dir on stacked branches
[mill-merge-stacked-branch-status-corruption](proposal-mill-merge-stacked-branch-status-corruption.md) [done]

When a task's parent branch is itself an active mill task, mill-finalize's PR-mode cleanup step blindly restores/checks-out from the parent, overwriting the child's own status.md and leaving orphaned files, and mill-merge's own Step 5 task_dir restore uses a child-anchored absolute path that fails outside the repository in worktree mode.

## **#054:** Batch verify/baseline/completeness gates produce false positives or time out
[mill-go-batch-verify-baseline-reliability](proposal-mill-go-batch-verify-baseline-reliability.md) [done]

The completeness recount is a bare commits-vs-cards count with no allowance for brief-sanctioned combined commits; verify commands can miss Tier-1 compile breaks or fold in unrelated pre-existing failures; done_gate has no pre-implementation baseline pre-flight for self-capturing snapshot suites; implementer finalize has no extended-timeout guidance for slow verify replays; and baseline computation has no Windows long-path handling.

## **#055:** Agent-mode dispatch: envelope fields and session/runtime state are unreliable
[mill-go-agent-dispatch-reliability-gaps](proposal-mill-go-agent-dispatch-reliability-gaps.md) [done]

Prepare-stage envelopes never emit start_sha and drop the effort tier for compound reviewer names like sonnethigh; the finalized reviewer_model doesn't reflect an actual agent-mode model override; resolve_dispatch_mode still defaults to subprocess against shipped agent configs; a trailing git-push failure in prepare aborts with no envelope despite already-committed state; a plain prepare re-run regenerates session_id even when reusing an existing brief; and there is no signal to distinguish a stalled permission prompt from a genuinely running agent.

## **#056:** Miscellaneous small tooling and doc/template accuracy gaps
[mill-misc-tooling-and-docs-gaps](proposal-mill-misc-tooling-and-docs-gaps.md) [done]

roles.fixer.model is a separate, easy-to-miss escalation key from reviewer/implementer; _cleanliness.revert_out_of_scope_drift double-prefixes paths in nested-hub layouts; golang-build's tool detection has no $GOPATH/bin fallback; the plan-overview template claims a mill-go consumer that doesn't exist; and mill-plan's Phase Plan Review has no guardrail against editing real source instead of plan files.
