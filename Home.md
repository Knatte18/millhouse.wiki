# Tasks

# Done

## **#000:** _plan_validate.py: path-reference heuristic false positives (round 3) + run() docstring drift
[mill-plan-validate-heuristic-gaps-3](proposal-mill-plan-validate-heuristic-gaps-3.md) [done]

Continuing the false-positive theme from mill-plan-validate-false-positives and -heuristic-gaps-2: context-completeness misreads prose citations (README/CLAUDE.md named as write targets, not read deps) with no exemption for that case; a Moves: source path referenced by a later card still has no exemption (run() computes moves_sources via compute_moves_union but never passes it into the check); the error message still says unqualified 'Moves:' even though the docstring/fix-table were already corrected to 'Moves:-source'; the _PROHIBITION_MARKERS exemption added since is narrow substring matching ('forbid', 'never touch', etc.) and still misses 'do not change X'/'must not modify X' phrasing; and run()'s module docstring is still out of sync with its real signature (missing max_cards_per_batch/max_batch_context_tokens/parent_branch).

## **#020:** mill-go-base/mill-merge: documented step behavior diverges from underlying script capability
[mill-go-base-documented-behavior-gaps](proposal-mill-go-base-documented-behavior-gaps.md) [done]
Depends on: #???: mill-plan-entry-config-load-args-swapped (missing)

Several SKILL.md-documented actions don't match what the underlying code actually supports, discovered live: _status.update_field raises ValueError instead of setting a fresh blocked_reason key as mill-go's own examples assume; millpy-review-code.py --stage finalize rejects the --duration-s flag that mill-go-base's agent-mode dispatch step documents passing; mill-go-base's Entry Step 1 MarkerError halt message doesn't distinguish a genuinely unspawned worktree from a detached-HEAD-with-valid-branch case; and mill-merge/mill-merge-in's newer parent-branch liveness checks have no preflight guard for a stale plugin cache, unlike the existing Step 5.5 precedent.
