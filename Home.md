# Tasks

# Layer A

## **#033:** mill-go/mill-merge-in orchestration robustness gaps, round 2 [A]
[mill-go-merge-in-orchestration-robustness-r2](proposal-mill-go-merge-in-orchestration-robustness-r2.md) [ready-to-merge]
Depends on: #035

Sequel to the already-done mill-go-base-orchestration-robustness-gaps: missing incomplete-recovery path for a crashed fixer, a topo_order() TypeError, an unusable TaskOutput dependency, a slow per-batch baseline pre-flight, a build-tag tier gap, a flaky tmux smoke test, conflict-resolution dropping parent-side additions, a self-resolve misclassification, a card-insertion collision, a go vet baseline gap, and two haiku-tier merge-conflict correctness bugs. Depends on mill-infra-reliability-misc-r2: its #1102 proposes dropping/redesigning the eager baseline pre-flight entirely, which would obsolete or reshape the baseline-pre-flight items here (#1089 slow rebuild, #1060 go-vet gap) -- decide #1102 first.

## **#037:** compute_baseline: use the task worktree's own pre-edit state, not a parent-branch checkout [A]
[baseline-uses-worktree-not-checkout](proposal-baseline-uses-worktree-not-checkout.md) [active]

compute_baseline (plugins/mill/scripts/_verify_baseline.py) materializes a transient worktree checked out at the parent branch's tip to learn a task's pre-implementation verify-gate state. The task worktree at its branch point already is that pre-implementation tree -- the checkout answers a question the working directory already answers. Consequences per GitHub issue #1130: _checkout_parent_branch resolves the parent's current tip via git rev-parse rather than git merge-base HEAD <parent>, so a sibling task merging into a shared parent mid-run attributes that drift to the running task; the checkout pays a full cold build on a compiled-language project (dependency-dir reuse only helps interpreted ecosystems); nothing persists across mill-go invocations, so the cost repeats every run; and there is dedicated cleanup/long-path-handling surface (millpy-cleanup.py, core.longpaths) that exists only to support the checkout. See the issue for the full writeup, prior art, and suggested fix (capture verify results in the task worktree itself before the first edit -- at spawn, or as mill-go's first action -- rather than a second checkout).

## **#038:** Deactivate codeguide integration in millhouse [A]
[deactivate-codeguide](proposal-deactivate-codeguide.md) [active]

Codeguide (source-doc generation/maintenance, invoked from git-commit's codeguide-sync step and several other mill skills) no longer earns its keep per the user's own benchmarking: Claude's live repo-grepping has gotten good enough that the static-doc benefit codeguide provided is gone, while every commit still pays the cost of resolving and checking whether codeguide is active. Deactivate it across millhouse -- grep the mill plugin for 'codeguide' (git-commit, mill-start, workflow, mill-merge-in, mill-go-base, mill-quick, git-clone, millhouse-issue, code-comments SKILL.md files; _sibling.py, _parent_branch.py; implementer-brief.md, fixer-batch-brief.md, fixer-holistic-brief.md; CLAUDE.md's container layout) and let mill-start's discussion settle, for each call site, whether to delete the call outright or leave a dead-but-harmless no-op, and whether the codeguide plugin/sibling-clone convention should be removed from CLAUDE.md's documented container layout entirely or just stop being invoked. Closes GitHub issue #1137 as moot -- that issue's err.txt artifact comes from codeguide's resolve_scope.py, which stops running once codeguide is deactivated.

## **#039:** Monitor tool: persistent:true still referenced in mill-go-base and mill-plan despite no such param [A]
[monitor-persistent-true-still-referenced](proposal-monitor-persistent-true-still-referenced.md) [active]

mill-go-base/SKILL.md's and mill-plan/SKILL.md's entry-gate-wait sections still instruct calling Monitor with persistent: true, which the real tool schema does not have -- the existing done task on this topic missed these two call sites. #1139 adds the concrete fix: pass timeout_ms: 1800000 (the max) and treat re-arming on each expiry as the normal path.

## **#040:** _plan_validate context-completeness: further false-positive/false-negative gaps, round 3 [A]
[plan-validate-context-completeness-round3-gaps](proposal-plan-validate-context-completeness-round3-gaps.md) [active]

Bare-symbol/BCL-type mass false positives, a card's own not-yet-existing constant misresolved, multi-literal-line exemption hides a real dependency, assignment-expression backticks invisible to the detector, bare file-path citation not checked. Three prior rounds against this same check are already done -- discussion should weigh a structural rework against another patch round.

## **#041:** mill-plan/verify/implement pipeline: misc small bugs, round 3 [A]
[mill-plan-verify-implement-misc-r3](proposal-mill-plan-verify-implement-misc-r3.md)

Small, mutually unrelated bugs that surface mid-run inside the plan/verify/implement pipeline: _plan_validate verify-full-suite C# misflag, self-run timeout guidance, check-ignore noise; mill-merge-in --recompute-baseline dict/str crash; mill-implementer tail-piped verify hang; _status.append_phase Path() coercion doc gap.

## **#042:** mill-setup/wiki/docs/build-env: misc small bugs, round 3 [A]
[mill-setup-wiki-doc-misc-r3](proposal-mill-setup-wiki-doc-misc-r3.md) [active]

Small, mutually unrelated bugs outside the live run path: wiki task title double-escaping, handoff draft-ordering, mill-setup permissions.deny gap, golang-build sandbox lint-install fallback, wiki-access guard hook false positive (location unconfirmed).

# Done

## **#016:** Audit mill-start/mill-plan/mill-go for turn reduction
[turn-reduction-audit](proposal-turn-reduction-audit.md) [done]

Mill orchestration is slow mainly from LLM round-trip latency, not script CPU time -- mill-merge alone runs 8-9 steps as separate turns, and the same shape repeats across mill-start, mill-plan, and mill-go-base. This is worse on a Win11 machine running the Cortex EDR, which scans per-process-spawn and per-file-import. A first-pass fork audit found several candidate step sequences (append_phase+git-commit pairs, entry path/config resolution, mill-go-base's Prepare section) that look mechanical enough to collapse into single script calls, plus some borderline cases entangled with operator-facing halts. This task's deliverable is a detailed audit document classifying every step in the three skills as collapsible, borderline, or genuine LLM work -- no implementation yet. Each accepted candidate becomes its own follow-up task.

## **#017:** Auto-approve on review-round cap
[review-cap-auto-approve](proposal-review-cap-auto-approve.md) [done]

When a review-round cap is exhausted without convergence, mill-go-base and mill-plan currently self-resolve-then-escalate or halt, requiring operator intervention. Add an opt-in config flag that instead applies every suggested change from the last review round, treats the round as approved unconditionally, and proceeds straight to handoff/finalize. Default behavior is unchanged when the flag is unset. Needs a plan-time decision on scope (mill-plan's Plan Review loop, mill-go-base's Code Review loop, or both) and should be sequenced against the separate pipeline.max_review_rounds config-read bug, since this flag depends on the round cap actually being read from config.

## **#018:** mill-finalize/mill-merge-in citation-scan pathspec `:!_mill` fails on git 2.53+
[mill-finalize-citation-scan-pathspec-magic-bug](proposal-mill-finalize-citation-scan-pathspec-magic-bug.md) [done]

The documented citation-scan snippet's short-form exclude pathspec `:!<task_dir>` fails with "Unimplemented pathspec magic '_'" on git 2.53+ when excluding the standard `_mill` task dir. Fix: switch to the long-form `:(exclude)_mill` in mill-finalize Step 3, the mirrored snippet in mill-merge-in, and mill-merge.

## **#019:** mill-plan: Phase Plan Review's 4b/4c/4d re-validate gate says "7 kwargs", drops done_gate
[mill-plan-done-gate-kwargs-count-drift](proposal-mill-plan-done-gate-kwargs-count-drift.md) [done]

Phase: Plan's self-validate call passes 8 keyword arguments to _plan_validate.run including done_gate, but steps 4b/4c/4d's re-validate prose says "identical 7 keyword arguments" and omits done_gate -- weakening every fix-pass re-validation gate whenever a hub's pipeline.done_gate is set. Fix: align 4b/4c/4d's enumeration with Phase: Plan's eight kwargs.

## **#020:** _plan_validate.py _resolve_symbol_files: naive whole-file text search, no declaration-form check
[plan-validate-context-completeness-symbol-branch-bugs](proposal-plan-validate-context-completeness-symbol-branch-bugs.md) [done]

All 6 items trace to the same function's same underlying flaw -- word_re.search(content) over raw file text with no declaration-form check, plus a len(matches) != 1 ambiguity guard that discards package-qualified references instead of resolving them. Symptoms: package-qualified symbols ignored; backticked JSON keys and a hook-event-name string matched as symbol declarations inside unrelated files; a match inside a comment, not a declaration; common identifiers resolving into a deprecated/out-of-solution source tree. One fix (declaration-form parsing + qualified-name disambiguation + solution-scope filtering) addresses all 6. Spot-checked against commit ae07b506: that commit only touched the path-token branch below; this function is unchanged since before it.

## **#021:** _plan_validate.py context-completeness: path-token exemption list gaps
[plan-validate-context-completeness-path-branch-gaps](proposal-plan-validate-context-completeness-path-branch-gaps.md) [done]

Distinct from the symbol branch above -- this is the path-shaped-token exemption list, missing three specific phrasings: illustrative filenames in Requirements: prose, an inline literal-value enumeration outside a fence, and a same-line "batch N owns/fixes `path`" cross-batch ownership phrase. Fix: extend the exemption template set, mirroring the existing negation/citation templates ae07b506 already added to this branch.

## **#022:** mill-plan: entry-gate wait for upstream mill-start misses discussion-gap-fix-r{N} and races the pinning commit
[mill-plan-entry-gate-wait-trigger-gaps](proposal-mill-plan-entry-gate-wait-trigger-gaps.md) [done]

Two duplicate reports that the wait's regex list omits discussion-gap-fix-r{N} -- the same one-phase-short gap issue #821 already fixed for discussion-fix-r{N}. A third, related report: a race where the wait polls status.md on disk for phase: discussed, but Phase: Plan pins discussion_sha from a committed blob, so READY can fire before mill-start's commit lands.

## **#023:** _plan_validate.py: subprocess trace noise, batch-oversized TDD cap, unrelated-test-file and fence-unaware parser bugs
[plan-validate-misc-check-and-perf-bugs](proposal-plan-validate-misc-check-and-perf-bugs.md) [done]

Four unrelated _plan_validate.py bugs, small enough individually to group under one task: per-path git check-ignore subprocess tracing floods stdout; batch-oversized's whole-file-byte estimate makes TDD structurally impossible for a large source+test pair; verify-unrelated-test-file flags a batch's own subject-under-test's test file as unrelated when split across batches; the card/field parser isn't fence-aware, misreading a quoted markdown heading as a section break.

## **#024:** mill-plan: planning-process documentation/procedure gaps
[mill-plan-planning-process-documentation-gaps](proposal-mill-plan-planning-process-documentation-gaps.md) [done]
Depends on: #019

Five distinct mill-plan process/documentation bugs: verify-shape templates state the PYTHONPATH= rule unconditionally, contradicting the skill's language-conditional carve-out; template paths are repo-relative instead of ${CLAUDE_PLUGIN_ROOT}-relative; blocked-resume --max-rounds threading is documented for one round only; fix-pass steps never re-run the full _plan_validate gate before committing (depends on mill-plan-done-gate-kwargs-count-drift landing first, since this fix would otherwise add a new call site using the same wrong 7-kwarg enumeration that task fixes); batch clean-tree gates don't account for the current batch's own untracked implementer brief.

## **#025:** mill-go-base: orchestration robustness gaps
[mill-go-base-orchestration-robustness-gaps](proposal-mill-go-base-orchestration-robustness-gaps.md) [done]

Seven mill-go-base robustness bugs: serialized entry-gate wait + baseline pre-flight with no data dependency forcing it; no documented resume procedure for an externally-fixed blocked batch; incomplete-recovery can cold-dispatch a duplicate implementer while the original is still alive; holistic crash-recovery's freshness check assumes one phase-occurrence per round; APPROVE branch's NIT-fix dispatch omits a capture+finalize reminder; TaskOutput liveness probe dumps the full subagent JSONL transcript; a concurrent mill-cleanup can delete the task worktree mid-Handoff.

## **#026:** millpy-implement.py / _done_gate.py: Windows baseline teardown, truncated failure reason, ignored --start-sha
[millpy-implement-and-done-gate-cli-bugs](proposal-millpy-implement-and-done-gate-cli-bugs.md) [done]

Baseline-worktree teardown fails with a Windows file-lock error (WinError 32, leaves a stray .scratch dir -- echoes the already-done WinError-145 task but a different locked file); _done_gate.run_gate's captured reason is tail-truncated, usually dropping the actual go test failure under passing-package noise; millpy-implement --stage finalize silently ignores an orchestrator-supplied --start-sha correction.

## **#027:** Review output reliability: metadata misattribution and factual-accuracy failures
[review-output-reliability-and-attribution-bugs](proposal-review-output-reliability-and-attribution-bugs.md) [done]

millpy-review-plan --stage finalize records reviewer_model from the configured alias, not the actually-dispatched agent-mode reviewer; reviewer_self_id gave five different (one wrong) answers across five rounds with one fixed reviewer; a holistic code reviewer miscounted a valid 40-char SHA as 39 characters; another reviewer raised a BLOCKING finding contradicting the golden file's actual bytes.

## **#028:** _config.py / _treeguard.py: silently-ignored config keys and unguarded str-vs-Path args
[shared-helper-script-validation-gaps](proposal-shared-helper-script-validation-gaps.md) [done]

_config.load_config silently ignores pipeline.max_review_rounds/max_discussion_review_rounds (stderr-only warning, wrong key named); _treeguard.check_and_restore has no argument-type guard, raising a raw AttributeError instead of a clear TypeError.

## **#029:** mill-merge / mill-merge-in: brief-staging path bug and easy-to-miss caching instruction
[mill-merge-family-doc-gaps](proposal-mill-merge-family-doc-gaps.md) [done]

mill-merge-in's Step 5.5 brief-staging used an absolute path, breaking its own regression-lock test; mill-merge's Entry Step 5 cached_task/cached_task_description caching instruction sits far from its point of use and was skipped in a live run, with no documented recovery path.

## **#030:** mill-start Explore: Agent(subagent_type: fork) dispatch fails to perform assigned investigation
[mill-start-explore-fork-dispatch-failure](proposal-mill-start-explore-fork-dispatch-failure.md) [done]

Two consecutive fork dispatches for a well-specified Explore-phase task returned zero grounded findings -- more severe than the skill's existing "Fork echo caution" section anticipates.

## **#031:** Monitor tool: persistent:true doesn''t exist, entry-gate waits break
[mill-monitor-persistent-true-unsupported](proposal-mill-monitor-persistent-true-unsupported.md) [done]

mill-plan and mill-go-base entry-gate wait sections instruct Monitor with persistent:true, which the tool schema does not support; ten independent reports hit this. Fix both SKILL.md files: drop persistent:true, document the re-arm loop against pipeline.entry_wait_timeout_minutes.

## **#032:** _plan_validate.py: further context-completeness, fence/indent-drift, and tag-exclusion gaps
[plan-validate-context-completeness-round2-gaps](proposal-plan-validate-context-completeness-round2-gaps.md) [done]

Second round of _plan_validate.py false-positive/negative reports, distinct from the already-done symbol-branch and path-branch tasks: stdlib/BCL/single-letter symbol collisions, own-new-parameter-name and Moves-target misresolution, intra-plan rename chains, missing _test.go forward-reference exemption, fence-detection disagreement with indent-drift, indent-drift missing new-code fences, and over-broad verify-excludes-edited-tagged-test tag widening.

## **#034:** mill-plan/mill-start planning-process gaps, round 2
[mill-plan-process-gaps-r2](proposal-mill-plan-process-gaps-r2.md) [done]

Sequel to the already-done mill-plan-planning-process-documentation-gaps: a missing Entry-table row, brief-bulking hard-fail, agent-mode dispatch ignoring the configured model, batch-sizing guidance gaps, a discussion_sha drift-guard path bug, plan-review missing cross-batch module-build breakage, a silently-repeatable review round, an easy-to-skip Timeline append, mill-start mutating discussion.md post-handoff, and a research-fork that echoes instructions instead of investigating.

## **#035:** Misc infra/wiki/PR/self-hosting reliability bugs
[mill-infra-reliability-misc-r2](proposal-mill-infra-reliability-misc-r2.md) [done]

Grab-bag of otherwise-unrelated reliability bugs: wiki client races/failures, PR-state resolution, review-duration recording, the handoff skill, dotnet build hygiene, an unsafe cross-reference pattern, the eager baseline pre-flight design question, and the self-hosting cache-freshness gap where a dispatched session''s frozen plugin cache misses a fix that just landed on main.

## **#036:** Fix prose skill: staleness rule and missing loads
[prose-skill-gaps](proposal-prose-skill-gaps.md) [done]

prose/SKILL.md has two gaps. First (closes GitHub issue #1123, broadened per follow-up discussion): it doesn't forbid prose that names an easily-outdated specific -- not just a countable tally (test counts, runtimes) but any detail a reader could instead derive, like a caller list or a function name cited descriptively; loomyard's prose skill (github.com/Knatte18/loomyard, plugins/scribe/skills/prose/SKILL.md) already has a 'Never pin a count' section to generalize from. Second: prose is not actually loaded where it needs to be -- mill:conversation's own SKILL.md says to load prose first, but every caller that tells an agent to load mill:conversation must say so explicitly too, and several don't (handoff/SKILL.md, the per-batch implementer/fixer dispatch, the reviewer prompt templates). The markdown skill is also superseded by prose but still referenced in mill-go2/SKILL.md and templates/review-output.schema.md. See the proposal for the full audit and the open question about excess filler persisting once loading is fixed.
