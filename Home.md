# Tasks

# Layer A

## **#005:** Surface reviewer time/tool-call cost + a review-summary command [A]
[reviewer-cost-summary](proposal-reviewer-cost-summary.md) [active]

Reviewer rounds currently return a verdict/findings report with no visibility into cost: wall-clock time, tool-call count, model, or effort. Add that metadata to each round (either baked into the report or printed by the orchestrator right after the round finishes), and add a quick orchestrator command that prints a summary table across all of a task's reviews -- tool-calls, model, effort, time-spent, and top-level verdict per round -- so review cost/outcome is visible at a glance without opening every report.

## **#009:** mill-go-base: remove dead subprocess/psmux dispatch branches
[mill-go-base-rip-subprocess-psmux](proposal-mill-go-base-rip-subprocess-psmux.md) [unclaimed]

mill-go-base is 1483 linjer og inneholder extensive documentasjon og branching logic for både Agent dispatch (brukt av mill-go og mill-go2) og subprocess/psmux dispatch (dødkode). Rip out hele subprocess/psmux-seksjonen fra mill-go-base SKILL.md: fjern "Subprocess/psmux poll-loop max-wait" (lines 395–432), sllett alle "If dispatch == subprocess/psmux: background via millpy-bg" branches fra hver dispatch-point, og forenkle Agent-mode-intro'en som nå ikke trenger "If the mode is not agent, skip..."-forklaringer. Mål: få filen ned fra 1483 til ~500–600 linjer, fjerne duplisering, og gjøre Agent dispatch som den eneste kodeveien.

# Done

## **#000:** _plan_validate.py: path-reference heuristic false positives (round 3) + run() docstring drift
[mill-plan-validate-heuristic-gaps-3](proposal-mill-plan-validate-heuristic-gaps-3.md) [done]

Continuing the false-positive theme from mill-plan-validate-false-positives and -heuristic-gaps-2: context-completeness misreads prose citations (README/CLAUDE.md named as write targets, not read deps) with no exemption for that case; a Moves: source path referenced by a later card still has no exemption (run() computes moves_sources via compute_moves_union but never passes it into the check); the error message still says unqualified 'Moves:' even though the docstring/fix-table were already corrected to 'Moves:-source'; the _PROHIBITION_MARKERS exemption added since is narrow substring matching ('forbid', 'never touch', etc.) and still misses 'do not change X'/'must not modify X' phrasing; and run()'s module docstring is still out of sync with its real signature (missing max_cards_per_batch/max_batch_context_tokens/parent_branch).

## **#001:** _review_common/_review_plan: verdict/count consistency and path-suppression gaps
[mill-review-backend-consistency-gaps](proposal-mill-review-backend-consistency-gaps.md) [done]

Several independent consistency bugs in the review backend, confirmed still present against current source: resolve_ref_paths hard-fails on a legitimately-deleted Edits:-only path -- the soft_fail_gitignored mitigation exists but _review_plan.py never passes it (only _review_code.py does); finalize's envelope can report APPROVE while the persisted review file's own verdict field/## Verdict section still say REQUEST_CHANGES (finalize_scope rewrites demoted findings' headings/YAML but never the file's own top-level verdict -- confirmed as the same root cause reported twice, #799 and #797); the review loop has no min_rounds floor or demoted-not-converged predicate anywhere, so a single lucky demotion can end the loop; and _review_plan's mid-round-resume builds _disk_reviews but never merges it into the returned envelope's reviews[] (falls through, only used for a stderr count).

## **#002:** mill-merge-in --recompute-baseline crashes uncaught on absent status.md
[mill-merge-in-recompute-baseline-crash](proposal-mill-merge-in-recompute-baseline-crash.md) [done]

Narrowed scope of the original 3-part issue after verification: 2 of 3 crash sites are already fixed (mill-merge Entry Step 4 now checks status_path.exists() first; _plan_dag.iter_batch_verifies already returns [] gracefully when the plan directory is gone). Only mill-merge-in --recompute-baseline still crashes: _run_recompute_baseline() in millpy-merge-in-subagent.py calls _paths.require_status_path(project_root, cfg) with no surrounding try/except, and _paths.require_status_path raises TaskHubError when status.md is entirely absent -- this propagates uncaught instead of the documented fail-safe ({"status":"success","baseline":"error",...}, exit 0, no Rollback trigger). Reproduces on the standard closed-PR re-entry path (git.require_pr_to_base: true -> mill-finalize deletes _mill/ -> PR closed without merge -> /mill-merge re-invoked).

## **#003:** mill-go: quality-gate coverage gaps (NIT-fix regressions, missing lint gate)
[mill-go-quality-gate-gaps](proposal-mill-go-quality-gate-gaps.md) [done]
Depends on: #004, #001

Narrowed after verification -- 2 of the original 4 issues in this cluster are already fixed (zero-commit completeness false-positive and stray </content> leakage were both closed directly). Two gaps remain confirmed present: a NIT-only fix pass still has zero visibility into prior-round BLOCKING rationale and is never re-reviewed (mill-go/SKILL.md still says 'Do NOT re-review -- the NIT fix is trusted' at both the batch and holistic NIT-fix steps; the prior-notes digest added since only feeds prior-round NIT findings to the next reviewer, not BLOCKING context to the fixer), so it can still silently reintroduce a just-fixed BLOCKING defect; and batch verify: commands still don't run the project's lint tool by default, and code-review's blocking_classes/RECOGNIZED_CLASSES still has no lint/static-analysis class, so lint findings can still slip past every gate to PR-time.

## **#004:** mill-go/mill-plan SKILL.md: undocumented mutation sequences, precondition bugs, and non-portable cross-references
[mill-go-skilldoc-accuracy-gaps](proposal-mill-go-skilldoc-accuracy-gaps.md) [done]

A cluster of SKILL.md accuracy gaps, all confirmed still present: the holistic ERROR-only-aggregate halt (step 3.5) and its rate-limit-fallback sibling (3.6) still just say 'halt with BLOCKED: ...' with no mutation-sequence detail, unlike sibling escalation branches; holistic step 7 still calls _status.update_field(status_path, "blocked_reason", ...), which still raises ValueError on a task blocked for the first time (the upserting _status.set_blocked helper exists but step 7 was never switched to call it); '0.5. Baseline pre-flight' still has no extended 600000ms Bash-timeout note, unlike its sibling '0.55. Done-gate baseline pre-flight' immediately above it which carries the note verbatim; and mill-plan/SKILL.md still uses literal plugins/mill/skills/mill-go/SKILL.md / plugins/mill/docs/harness-tool-contracts.md cross-references that don't resolve in a consuming repo.

## **#006:** mill-go2: fork-based implementer dispatch
[mill-go2-fork-implementer](proposal-mill-go2-fork-implementer.md) [done]
Depends on: #007

Narrowed 2026-08-11 from the original combined implementer+fixer proposal (now split into mill-go2-scaffold, this task, and mill-go2-fork-fixer). Swaps mill-go2's implementer dispatch to Agent(fork) so each batch inherits the driver's already-loaded plan/codebase context, per Webster's (Loomyard) fork model. mill-go2's own driver model becomes the effective model for the forked implementer, so the driver must run on a solid model tier. Falls back to mill-go2's existing cold, non-forked implementer dispatch on a dead/stalled fork. Reviewer stays out of scope for forking, to preserve its read-only tool grant.

## **#007:** mill-go2: opt-in skill scaffold cloned from mill-go (no fork yet)
[mill-go2-scaffold](proposal-mill-go2-scaffold.md) [done]

First step of the mill-go2 experiment (see mill-go2-fork-implementer / mill-go2-fork-fixer): clone mill-go's entry/prepare/status.md/phase-gate/DAG-order/handoff machinery verbatim into a new, distinctly-named opt-in skill (/mill-go2), with dispatch behavior unchanged -- still cold, non-forked Agent() calls for every role. Functionally identical to mill-go under a new name; de-risks the reused scaffolding before either fork experiment lands on top of it. Not wired into mill-plan's default handoff.

## **#008:** mill-go2: fork-based fixer (NIT-fix) dispatch
[mill-go2-fork-fixer](proposal-mill-go2-fork-fixer.md) [done]
Depends on: #007

Second of two independent experiments layered on mill-go2-scaffold: swap mill-go2's fixer (NIT-fix) dispatch to Agent(fork), mirroring mill-go2-fork-implementer's pattern for the implementer role. Fixer's normal cheap haiku model tier is lost when forked -- it inherits mill-go2's own driver model instead, which the driver must therefore run on a solid tier. Falls back to mill-go2's existing cold, non-forked fixer dispatch on a dead/stalled fork. Reviewer stays out of scope for forking in both tasks, to preserve its read-only tool grant.
