# Tasks

# Layer A

## **#018:** mill-go2: fork-based dispatch reliability, shared-skill preloading, and catalog accuracy [A]
[mill-go2-fork-dispatch-reliability](proposal-mill-go2-fork-dispatch-reliability.md) [ready-to-merge]
Depends on: #022

mill-go2's fork-based implementer/fixer dispatch has shown repeated reliability failures -- forks producing zero tool calls, echoing the orchestrator's own status line, and in one case refusing a warm-resume by misidentifying itself as the driver. Separately, the skill catalog description undersells the dispatch-overrides scope (implementer is forked too, not just fixer), and shared skills each fork loads independently should instead be preloaded once by the orchestrator before forking to save time.

## **#020:** mill-go-base/mill-merge: documented step behavior diverges from underlying script capability [A]
[mill-go-base-documented-behavior-gaps](proposal-mill-go-base-documented-behavior-gaps.md) [ready-to-merge]
Depends on: #025

Several SKILL.md-documented actions don't match what the underlying code actually supports, discovered live: _status.update_field raises ValueError instead of setting a fresh blocked_reason key as mill-go's own examples assume; millpy-review-code.py --stage finalize rejects the --duration-s flag that mill-go-base's agent-mode dispatch step documents passing; mill-go-base's Entry Step 1 MarkerError halt message doesn't distinguish a genuinely unspawned worktree from a detached-HEAD-with-valid-branch case; and mill-merge/mill-merge-in's newer parent-branch liveness checks have no preflight guard for a stale plugin cache, unlike the existing Step 5.5 precedent.

## **#023:** mill-go: baseline-stage timeout/cold-build cost and finalize dirty-tree false positive [A]
[mill-go-finalize-and-baseline-stage-bugs](proposal-mill-go-finalize-and-baseline-stage-bugs.md) [ready-to-merge]
Depends on: #022

--stage baseline per-batch substage can exceed its own documented 10-minute Bash timeout, partly because it pays a cold full build in its throwaway checkout instead of building once up front. Separately, mill-go's finalize-stage dirty-tree check produces a false-positive stuck_type:logic when a blocked batch is resumed at the same round number.

## **#026:** mill-plan SKILL.md: Phase Plan Review gate, convergence, and DAG-validation correctness bugs [A]
[mill-plan-review-round-and-gate-bugs](proposal-mill-plan-review-round-and-gate-bugs.md) [active]
Depends on: #025

A broad cluster of mill-plan correctness bugs around the review-round machinery: skip_checks not threaded from Phase Plan into Phase Plan Review; status.md Timeline omits plan-review-rN rows for APPROVE-with-NITs rounds; entry-gate wait halts permanently on a transient upstream blocked; _plan_dag.validate's signature is undocumented causing TypeErrors; agent-mode review dispatch has no recovery clause when a reviewer stops without writing its output file; _plan_validate misses a cross-batch Creates:-without-depends-on case and has no unbounded-verify guard for non-Python projects; convergence gate + blocking_classes ceiling can deadlock and burn every remaining round; a batch card requirement conflicts with the no-amend git-safety rule; no way to declare a Context: read of a gitignored runtime artefact; the "Done-gate reminder" guidance ignores pre-existing lint/test failures; and out-of-worktree-target has no sanctioned skip for authorized two-repo tasks.

## **#027:** mill-merge/merge-in: nested-layout config resolution, stale locks, and rollback-target bugs [A]
[mill-merge-nested-layout-and-lock-bugs](proposal-mill-merge-nested-layout-and-lock-bugs.md) [active]
Depends on: #025

mill-merge's pre-squash parent fast-forward guard doesn't actually prevent a non-fast-forward push rejection; a stale merge.lock can be left on the parent worktree after an apparently-successful merge; Step 5's non-branch-protection push-failure rollback resets the parent to an unrelated child-branch checkpoint SHA; _parent_branch.check_liveness reports a false "dead parent" for a local-only parent branch; and in nested-hub layouts, git-root .millhouse/config.local.yaml overrides are silently honored by some entry points and ignored by others, merge-in's verify-replay cwd=None default resolves to hub_root when it needs git_root, and codeguide/resolve.py returns found:false at git root, breaking merge-in step 5.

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

## **#010:** CLAUDE_PLUGIN_ROOT environment variable not exported to Bash tool
[claude-plugin-root-env-setup](proposal-claude-plugin-root-env-setup.md) [done]

CLAUDE_PLUGIN_ROOT is not exported into the Bash tool environment, breaking the prescribed cache-form script invocation pattern. This breaks every `millpy-*.py` invocation in any automation that relies on the env-var being present.

## **#011:** _plan_validate: context-completeness fires on forbidding/explanatory file mentions
[plan-validate-context-completeness-gaps](proposal-plan-validate-context-completeness-gaps.md) [done]

_plan_validate context-completeness treats every backticked path in Requirements as a read dependency, including paths named only to forbid touching. The fix (add to Context) inverts the card intent.

## **#012:** mill-plan SKILL.md: entry, phase-gate, finalize, and re-entry path gaps
[mill-plan-skilldoc-and-logic-bugs](proposal-mill-plan-skilldoc-and-logic-bugs.md) [done]
Depends on: #011

mill-plan SKILL.md has multiple unresolved bugs across entry (hub_root binding), phase-gate wait, finalize flag handling, and re-entry paths (max-rounds, --revise/--recompute-baseline interaction).

## **#013:** mill-go-base SKILL.md: resume phase branch, entry routing, and undocumented flags
[mill-go-base-skilldoc-and-logic-bugs-2](proposal-mill-go-base-skilldoc-and-logic-bugs-2.md) [done]

mill-go-base SKILL.md gaps: Resume step 1 missing implementation phase branch, entry phase-gate assumes plan exists when it may not, --prior-blocking flag documented but absent from CLI, per-batch cleanup resolves path incorrectly.

## **#014:** millpy-review-plan finalize: usage-error indistinguishability, flag issues, verdict rendering stale
[review-pipeline-consistency-bugs](proposal-review-pipeline-consistency-bugs.md) [done]

Review finalize has multiple consistency bugs: --duration-s rejected (mill-plan passes it), missing --agent-output and usage errors emit verdict:ERROR indistinguishable from success, demoted findings leave Verdict section stale.

## **#015:** mill-merge/merge-in: squash non-ff rejection, stale-worktree logic, parent-branch detection, conflict resolution
[mill-merge-and-merge-in-bugs](proposal-mill-merge-and-merge-in-bugs.md) [done]

mill-merge/merge-in has unresolved bugs: squash push rejected non-ff on non-linear parent merges, stale-worktree entry logic misleading, stacked tasks with unpushed parent branches undetected, conflict-resolution subagent self-contradicting.

## **#016:** mill-spawn, millpy-implement, _cleanliness, discussion-review: small bugs and inconsistencies
[misc-small-bugs-spawn-implement-cleanliness](proposal-misc-small-bugs-spawn-implement-cleanliness.md) [done]
Depends on: #014

Small single-item bugs across spawn (config.local.yaml bootstrap), implement (false-block on post-commit drift), cleanliness (silent marker drop), review slug detection, and fixture hints.

## **#017:** mill-go/millpy-implement: Windows dotnet build-server file-lock races in verify/baseline stages
[mill-go-windows-buildserver-lock-hygiene](proposal-mill-go-windows-buildserver-lock-hygiene.md) [done]

On Windows, mill-go's finalize-stage verify replay and baseline-stage disposable-worktree cleanup both race lingering dotnet/MSBuild file locks (testhost.exe, obj/ trees), causing spurious stuck_type:verify halts and orphaned .scratch/verify-baseline-* directories. Needs dotnet build-server shutdown hygiene and/or retry logic mirroring the existing Handoff done-gate pattern.

## **#019:** mill-plan SKILL.md: step 6 max-rounds escape bugs, self-run validator citation errors, and Step 1.5 fix-table wrong remedies
[mill-plan-step6-and-fixtable-bugs](proposal-mill-plan-step6-and-fixtable-bugs.md) [done]

Multiple mill-plan/SKILL.md correctness bugs: Phase Plan Review step 6's autonomous-mode branch is missing an 'Otherwise' so it both halts and prompts the operator; step 6's shallow-round CLI invocation bypasses agent-mode dispatch; step 6's blocked state has no supported resume path in Entry or --revise; the self-run validator-gate call cites an unbound wiki_root and an undefined helper; and two Step 1.5 fix-table remedies are wrong for their target case (context-completeness directory tokens have no legal Context: fix; the Go -tags remedy comma-joins tags into an AND instead of adding a separate invocation).

## **#021:** Extract a language-agnostic code-comments skill; add a general docstring-length ceiling, purpose-not-mechanism rule, mandatory file/module header, and prohibit measured-result/design-rationale narrative
[code-comments-skill-extraction](proposal-code-comments-skill-extraction.md) [done]

csharp-comments' current wording only implies a closed set of allowed XML-doc content, which has let doc comments balloon to 40-55+ lines of debugging/measurement trails. Broadened substantially per operator feedback during triage discussion, informed by a direct comparison of all three current per-language skills (golang-comments, csharp-comments, python-comments): (1) extract the shared, near-identical content already duplicated verbatim across all three (semantic line-wrap style, never comment out code, no edit-history comments) into a new language-agnostic code-comments skill, mirroring how code-quality already covers all languages -- each per-language skill is kept, not removed, but slimmed to only its genuinely language-specific syntax/conventions, and must open with an explicit 'Load the code-comments skill first' instruction (precedent: mill-plan/SKILL.md's 'Load the mill:conversation skill... unconditionally, immediately'); (2) add the purpose-not-mechanism principle -- a doc comment must convey what+why understandable from signature+doc alone and must never describe HOW it works internally, with the corollary that implementation needing many detailed comments to explain is a refactoring signal, not a comments need -- plus a general length ceiling and the existing measured-deltas/rejected-alternatives/incident-narrative prohibition, all language-wide; (3) add a mandatory file/module header requirement (what the file contains and why, so a reader can tell 'right file?' from the header alone) -- Go already has this, Python has it in form but its content must be corrected since it currently mandates step-by-step HOW narration in violation of (2), and C# currently has no file-level requirement at all and needs one added. The existing build/comments/testing three-way split per language is correct as-is and out of scope: each triggers at a genuinely different workflow moment.

## **#022:** millpy-implement --stage baseline: Windows verify-baseline worktree teardown fails (WinError 145 / long paths), leaves orphaned artifacts
[mill-go-windows-baseline-teardown-winerror145](proposal-mill-go-windows-baseline-teardown-winerror145.md) [done]

A recurring wave of near-duplicate reports: on Windows, the disposable verify-baseline worktree created for baseline-stage benchmarking fails to tear down cleanly (WinError 145 "directory not empty", long-path/vanished-junction issues), leaving orphaned .scratch/verify-baseline-* dirs and registered worktrees behind. Same failure family as the already-completed mill-go-windows-buildserver-lock-hygiene task -- this is a fresh wave of reports, so it needs its own task rather than a fold (that target is done).

## **#024:** millpy-review-plan: finalize envelope verdict silently diverges from the review file's own written verdict
[millpy-review-plan-verdict-envelope-bugs](proposal-millpy-review-plan-verdict-envelope-bugs.md) [done]
Depends on: #025

Multiple reports of the same class of bug: a reviewer's REQUEST_CHANGES verdict is silently rewritten to APPROVE in the emitted finalize envelope (or the reverse -- file says one thing, envelope says another). Also: a --stage finalize usage error emits a verdict:ERROR envelope that consumes a real review round, and reviewer_model records the config alias instead of the actually-dispatched tier.

## **#025:** mill-plan Entry step 2: _config.load_config called with hub_root/worktree_root swapped vs its own signature
[mill-plan-entry-config-load-args-swapped](proposal-mill-plan-entry-config-load-args-swapped.md) [done]

Three reports of the same underlying bug: mill-plan's Entry step 2 calls _config.load_config with arguments in the wrong order (hub_root/worktree_root swapped), disagreeing with the adjacent documented signature line, causing first-call TypeErrors.

## **#028:** git-pr: gh pr create fails on GraphQL 5xx with no REST fallback documented
[git-pr-graphql-5xx-fallback](proposal-git-pr-graphql-5xx-fallback.md) [done]

When GitHub's GraphQL API returns a 5xx, gh pr create fails outright inside /git-pr with no documented REST-API fallback path.
