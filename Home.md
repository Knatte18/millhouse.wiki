# Tasks

# Layer A

## **#065:** Plan review verdict correctness: unverified platform claims and missing nit_count in subprocess dispatch [A]
[mill-review-verdict-and-counting-gaps](proposal-mill-review-verdict-and-counting-gaps.md) [active]

Plan-review reviewers accept factual claims about Claude Code platform behavior at face value instead of cross-checking plugin.json/harness docs. Separately, _review_plan.py subprocess/psmux dispatch run() path never computes nit_count at its 5 call sites, always reporting 0 regardless of actual [NIT] findings.

## **#066:** Merge-in conflict handling: silent marker-verification gaps, mill-config.yaml chicken-and-egg crash, and undocumented dirty-worktree squash failure [A]
[mill-merge-conflict-robustness-gaps](proposal-mill-merge-conflict-robustness-gaps.md) [active]

The conflict-resolution subagent success report is not verified against residual conflict markers. millpy-merge-in-subagent.py prepare stage crashes with a raw YAML ScannerError when the conflicted file is mill-config.yaml itself. mill-merge/SKILL.md Step 5 Direct-squash has no documented handling for a dirty parent worktree blocking git merge --squash.

## **#068:** mill-go verify/cleanup gates misclassify build-tag deletions and round-suffixed phases [A]
[mill-go-verify-gate-misclassification](proposal-mill-go-verify-gate-misclassification.md) [ready-to-merge]

go-build-tag-retiering finalize gate false-positives when a whole directory containing a //go:build-tagged file is deleted, running a compile check against a path that no longer exists. Separately, millpy-cleanup's _LIVE_PHASES set doesn't recognize round-suffixed pipeline phases (discussion-fix-rN, plan-review-rN, plan-fix-rN), so live tasks are reported as unknown phase.

## **#069:** mill-vscode/mill-spawn leak CLAUDE_CODE_CHILD_SESSION into spawned VS Code windows [A]
[mill-vscode-spawn-session-leak](proposal-mill-vscode-spawn-session-leak.md) [active]

millpy-vscode.py and millpy-spawn.py's vscode-open path launch 'code' as a subprocess without scrubbing CLAUDE_CODE_CHILD_SESSION/CLAUDE_CODE_SESSION_ID/CLAUDE_CODE_ENTRYPOINT from the child env, so any Claude session opened in the spawned window inherits the child-session marker, disabling transcript saving and forcing manual mode.

# Done

## **#067:** Agent-dispatch boundary gaps: source-read guidance, fork directive-echo, and raw FileNotFoundError on missing agent-output
[mill-agent-dispatch-guidance-gaps](proposal-mill-agent-dispatch-guidance-gaps.md) [done]

mill-plan/mill-start give no guidance that source-code reads for plan/discussion accuracy must target the task worktree rather than CLAUDE_PLUGIN_ROOT cache, which can silently diverge in this self-hosted repo. A fork dispatched via Agent(subagent_type: fork) echoed prior conversation context instead of executing its assigned directive. millpy-fix.py --stage finalize crashes with a raw FileNotFoundError instead of a clean message when --agent-output file is missing.
