# Tasks

# Layer A

## **#010:** CLAUDE_PLUGIN_ROOT environment variable not exported to Bash tool [A]
[claude-plugin-root-env-setup](proposal-claude-plugin-root-env-setup.md) [active]

CLAUDE_PLUGIN_ROOT is not exported into the Bash tool environment, breaking the prescribed cache-form script invocation pattern. This breaks every `millpy-*.py` invocation in any automation that relies on the env-var being present.

## **#011:** _plan_validate: context-completeness fires on forbidding/explanatory file mentions [A]
[plan-validate-context-completeness-gaps](proposal-plan-validate-context-completeness-gaps.md) [active]

_plan_validate context-completeness treats every backticked path in Requirements as a read dependency, including paths named only to forbid touching. The fix (add to Context) inverts the card intent.

## **#013:** mill-go-base SKILL.md: resume phase branch, entry routing, and undocumented flags [A]
[mill-go-base-skilldoc-and-logic-bugs-2](proposal-mill-go-base-skilldoc-and-logic-bugs-2.md) [ready-to-merge]

mill-go-base SKILL.md gaps: Resume step 1 missing implementation phase branch, entry phase-gate assumes plan exists when it may not, --prior-blocking flag documented but absent from CLI, per-batch cleanup resolves path incorrectly.

## **#014:** millpy-review-plan finalize: usage-error indistinguishability, flag issues, verdict rendering stale [A]
[review-pipeline-consistency-bugs](proposal-review-pipeline-consistency-bugs.md) [active]

Review finalize has multiple consistency bugs: --duration-s rejected (mill-plan passes it), missing --agent-output and usage errors emit verdict:ERROR indistinguishable from success, demoted findings leave Verdict section stale.

## **#015:** mill-merge/merge-in: squash non-ff rejection, stale-worktree logic, parent-branch detection, conflict resolution [A]
[mill-merge-and-merge-in-bugs](proposal-mill-merge-and-merge-in-bugs.md) [active]

mill-merge/merge-in has unresolved bugs: squash push rejected non-ff on non-linear parent merges, stale-worktree entry logic misleading, stacked tasks with unpushed parent branches undetected, conflict-resolution subagent self-contradicting.

# Layer B

## **#012:** mill-plan SKILL.md: entry, phase-gate, finalize, and re-entry path gaps [B]
[mill-plan-skilldoc-and-logic-bugs](proposal-mill-plan-skilldoc-and-logic-bugs.md)
Depends on: #011

mill-plan SKILL.md has multiple unresolved bugs across entry (hub_root binding), phase-gate wait, finalize flag handling, and re-entry paths (max-rounds, --revise/--recompute-baseline interaction).

## **#016:** mill-spawn, millpy-implement, _cleanliness, discussion-review: small bugs and inconsistencies [B]
[misc-small-bugs-spawn-implement-cleanliness](proposal-misc-small-bugs-spawn-implement-cleanliness.md)
Depends on: #014

Small single-item bugs across spawn (config.local.yaml bootstrap), implement (false-block on post-commit drift), cleanliness (silent marker drop), review slug detection, and fixture hints.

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

## **#005:** Surface reviewer time/tool-call cost + a review-summary command
[reviewer-cost-summary](proposal-reviewer-cost-summary.md) [done]

Reviewer rounds currently return a verdict/findings report with no visibility into cost: wall-clock time, tool-call count, model, or effort. Add that metadata to each round (either baked into the report or printed by the orchestrator right after the round finishes), and add a quick orchestrator command that prints a summary table across all of a task's reviews -- tool-calls, model, effort, time-spent, and top-level verdict per round -- so review cost/outcome is visible at a glance without opening every report.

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

## **#009:** mill-go-base: remove subprocess/psmux dispatch branches
[mill-go-base-agent-dispatch-only] [done]

mill-go-base is 1483 lines with extensive documentation and branching for both Agent dispatch (used by mill-go and mill-go2) and subprocess/psmux dispatch (dead code). Rip out the entire subprocess/psmux section: remove 'Subprocess/psmux poll-loop max-wait' (lines 395–432), delete all 'If dispatch == subprocess/psmux' branches from each dispatch point, and simplify Agent-mode intro. Goal: reduce from 1483 to ~500–600 lines, eliminate duplication, make Agent dispatch the sole code path.
