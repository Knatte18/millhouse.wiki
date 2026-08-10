# Tasks

# Layer A

## **#000:** _plan_validate.py: path-reference heuristic false positives (round 3) + run() docstring drift [A]
[mill-plan-validate-heuristic-gaps-3](proposal-mill-plan-validate-heuristic-gaps-3.md)

Continuing the false-positive theme from mill-plan-validate-false-positives and -heuristic-gaps-2: context-completeness misreads prose citations (README/CLAUDE.md named as write targets, not read deps) with no exemption for that case; a Moves: source path referenced by a later card still has no exemption (run() computes moves_sources via compute_moves_union but never passes it into the check); the error message still says unqualified 'Moves:' even though the docstring/fix-table were already corrected to 'Moves:-source'; the _PROHIBITION_MARKERS exemption added since is narrow substring matching ('forbid', 'never touch', etc.) and still misses 'do not change X'/'must not modify X' phrasing; and run()'s module docstring is still out of sync with its real signature (missing max_cards_per_batch/max_batch_context_tokens/parent_branch).

## **#001:** _review_common/_review_plan: verdict/count consistency and path-suppression gaps [A]
[mill-review-backend-consistency-gaps](proposal-mill-review-backend-consistency-gaps.md)

Several independent consistency bugs in the review backend, confirmed still present against current source: resolve_ref_paths hard-fails on a legitimately-deleted Edits:-only path -- the soft_fail_gitignored mitigation exists but _review_plan.py never passes it (only _review_code.py does); finalize's envelope can report APPROVE while the persisted review file's own verdict field/## Verdict section still say REQUEST_CHANGES (finalize_scope rewrites demoted findings' headings/YAML but never the file's own top-level verdict -- confirmed as the same root cause reported twice, #799 and #797); the review loop has no min_rounds floor or demoted-not-converged predicate anywhere, so a single lucky demotion can end the loop; and _review_plan's mid-round-resume builds _disk_reviews but never merges it into the returned envelope's reviews[] (falls through, only used for a stderr count).

## **#002:** mill-merge-in --recompute-baseline crashes uncaught on absent status.md [A]
[mill-merge-in-recompute-baseline-crash](proposal-mill-merge-in-recompute-baseline-crash.md)

Narrowed scope of the original 3-part issue after verification: 2 of 3 crash sites are already fixed (mill-merge Entry Step 4 now checks status_path.exists() first; _plan_dag.iter_batch_verifies already returns [] gracefully when the plan directory is gone). Only mill-merge-in --recompute-baseline still crashes: _run_recompute_baseline() in millpy-merge-in-subagent.py calls _paths.require_status_path(project_root, cfg) with no surrounding try/except, and _paths.require_status_path raises TaskHubError when status.md is entirely absent -- this propagates uncaught instead of the documented fail-safe ({"status":"success","baseline":"error",...}, exit 0, no Rollback trigger). Reproduces on the standard closed-PR re-entry path (git.require_pr_to_base: true -> mill-finalize deletes _mill/ -> PR closed without merge -> /mill-merge re-invoked).
