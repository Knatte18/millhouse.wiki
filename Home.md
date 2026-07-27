# Tasks

# Layer A

## **#065:** Plan review verdict correctness: unverified platform claims and missing nit_count in subprocess dispatch [A]
[mill-review-verdict-and-counting-gaps](proposal-mill-review-verdict-and-counting-gaps.md)

Plan-review reviewers accept factual claims about Claude Code platform behavior at face value instead of cross-checking plugin.json/harness docs. Separately, _review_plan.py subprocess/psmux dispatch run() path never computes nit_count at its 5 call sites, always reporting 0 regardless of actual [NIT] findings.

## **#066:** Merge-in conflict handling: silent marker-verification gaps, mill-config.yaml chicken-and-egg crash, and undocumented dirty-worktree squash failure [A]
[mill-merge-conflict-robustness-gaps](proposal-mill-merge-conflict-robustness-gaps.md)

The conflict-resolution subagent success report is not verified against residual conflict markers. millpy-merge-in-subagent.py prepare stage crashes with a raw YAML ScannerError when the conflicted file is mill-config.yaml itself. mill-merge/SKILL.md Step 5 Direct-squash has no documented handling for a dirty parent worktree blocking git merge --squash.

## **#067:** Agent-dispatch boundary gaps: source-read guidance, fork directive-echo, and raw FileNotFoundError on missing agent-output [A]
[mill-agent-dispatch-guidance-gaps](proposal-mill-agent-dispatch-guidance-gaps.md)

mill-plan/mill-start give no guidance that source-code reads for plan/discussion accuracy must target the task worktree rather than CLAUDE_PLUGIN_ROOT cache, which can silently diverge in this self-hosted repo. A fork dispatched via Agent(subagent_type: fork) echoed prior conversation context instead of executing its assigned directive. millpy-fix.py --stage finalize crashes with a raw FileNotFoundError instead of a clean message when --agent-output file is missing.

# Done

## **#064:** mill-go CLI dispatch robustness, wiki-RPC stalls, and briefs_dir path-resolution gaps
[mill-go-dispatch-path-gaps](proposal-mill-go-dispatch-path-gaps.md) [done]
Depends on: #???: mill-background-noise-and-stale-config (missing), #???: mill-review-verify-pipeline-state-gaps (missing)

millpy-implement.py's default stage still falls through to subprocess/psmux dispatch with no dispatch==agent guard, hanging bare invocations to the Bash tool timeout. mill-go's Resume section for state=running resets to a fresh batch start with no partial-commit check. Every review CLI's prepare() round-trips through the wiki daemon's _dispatch() retry loop (4x30s + backoff, ~134s worst case) via find_active_slug/load_task_title, which is the real root cause behind several independently-diagnosed ~2min hang reports; the daemon's single-threaded accept loop also serializes concurrent callers, which one report misdiagnosed as a stale lock. resolve_hub_path's fallback still escapes to the main worktree instead of the local task worktree at 5 remaining briefs_dir call sites.
