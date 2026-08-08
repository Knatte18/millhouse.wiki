# Tasks

# Layer A

## **#094:** Classify review GAPs by kind (design/scope/decision/consistency); scope discussion review to what downstream stages cannot catch [A]
[review-gap-classification-by-kind](proposal-review-gap-classification-by-kind.md) [active]

[GAP] is currently flat -- every gap counts the same toward blocking_count, gates the round loop, and is surfaced to the operator as a numbered question, even though scope-type gaps (missed call sites) are cheaper and more reliably caught by go build/plan review/code review than by a discussion reviewer's own enumeration. Proposal: add a class dimension (design/scope/decision/consistency) so only design gates the loop and reaches the operator, with per-class counts in the envelope and explicit reviewer guidance on what not to look for -- generalizing to plan-review and code-review's shared envelope, not discussion-only.

## **#097:** Unit test suite: hangs, unmocked-path errors, and stuck/success envelope bug found in piecewise sweep [A]
[mill-unit-test-suite-breakage](proposal-mill-unit-test-suite-breakage.md) [ready-to-merge]

A piecewise run of plugins/mill/unit_tests/ (forced after the default parallel run silently stalled) surfaced three independent breakages, none caused by the triggering markdown-only task: test-claude-sub.py and test-millpy-claim.py hang indefinitely with zero output; 9 of 16 cases in test-millpy-spawn.py ERROR on an unmocked /fake/wiki/tasks.json path; and test-agent-mode-dispatch.py, test-bg-json-contract.py, and test-millpy-merge-in-subagent.py all fail because a shared envelope-classification path returns stuck instead of success. All three re-reproduced live before this proposal.

## **#098:** _verify_baseline.py transient worktrees can be orphaned when the task worktree is force-removed mid-computation [A]
[verify-baseline-nested-worktree-orphan-risk](proposal-verify-baseline-nested-worktree-orphan-risk.md)

_verify_baseline.py:106 creates a transient git worktree via `git worktree add` nested inside the task worktree itself (<task_worktree>/.scratch/verify-baseline-<uuid>), torn down only via its own finally block (line 217-224). If the process computing the baseline is killed before that finally runs -- e.g. the exact 600s stall-watchdog kill scenario in the sibling mill-pipeline-dispatch-entrygate-gaps task -- the nested worktree is left on disk. _worktree.remove_safe (called by mill-cleanup at millpy-cleanup.py:572) only strips known junctions (.wiki/.active/.portals) before calling `git worktree remove --force <path>` (_worktree.py:270-274); it has no awareness of nested git worktrees and never calls `git worktree prune` on that success path. The force-remove silently deletes the nested worktree's files but leaves the hub repo's .git/worktrees/verify-baseline-<uuid>/ administrative entry orphaned, which can cause confusing "already exists"/lock errors on later `git worktree add` calls until someone runs `git worktree prune` manually. Needs either: _worktree.remove_safe detecting and pruning nested worktrees before/after removing a task worktree, or _verify_baseline.py registering its transient worktree somewhere mill-cleanup can find and prune it even after an abnormal exit.

# Layer B

## **#095:** mill-go/mill-plan/mill-merge: dispatch-classification, watchdog, entry-gate, and implementer-compliance gaps (round 2) [B]
[mill-pipeline-dispatch-entrygate-gaps](proposal-mill-pipeline-dispatch-entrygate-gaps.md)
Depends on: #097

A second cluster of live-dry-run-discovered gaps across the Execute/dispatch/entry-gate surface (same shape as the already-done mill-pipeline-skill-doc-gaps task): stall/watchdog notifications don't fit mill-go step 4's classification branches, and the 600s stall watchdog doesn't tolerate long silent verify runs; step 4(c)'s TaskOutput liveness probe floods orchestrator context and should prefer a cheap file-existence check; tree-guard checkpoint snippets omit check_and_restore's return signature and the required if result["triggered"]: guard; mill-plan has no sanctioned re-entry path for revising an already-approved plan; mill-merge's Entry Step 4 parent-branch resolution runs before Step 5's phase gate and crashes on documented closed-PR re-entry; and mill-implementer intermittently omits its required trailing JSON status line despite completing all work cleanly.

# Done

## **#080:** Blocking phase-wait gate for mill-plan/mill-go chaining
[phase-wait-gate](proposal-phase-wait-gate.md) [done]

Starting mill-go in an empty thread while mill-plan still runs in another currently halts with a tell-the-operator-to-come-back message, and same for mill-plan vis-a-vis mill-start. Feature request: instead of halting, the entry-gate should invoke the harness's Monitor tool with a blocking shell until-loop that polls status.md's phase field on an interval (no per-check token spend) and resumes automatically once ready. Confirmed the exact readiness signals: mill-go should wait for phase: planned specifically (not approved: true alone, which is set earlier and independently during the Plan Review loop, before Handoff re-checks it and flips phase) -- mill-go's own entry-gate already checks both fields, so the waiter should mirror phase: planned. mill-plan should wait for phase: discussed, written by mill-start at Handoff.

## **#081:** Add mill-quick: skip-review pipeline for simple tasks
[mill-quick](proposal-mill-quick.md) [done]

Full mill pipeline pays discuss+plan+implement review costs even for trivial mechanical tasks. Proposed: a new skill invoked in an already-spawned worktree that reads the task like mill-start does, skips all review rounds, fixes directly itself, runs the task's verify: command, and on success sets status.md phase: done directly -- reusing mill-go's existing done-gate concept so a failing verify never gets marked done.

## **#082:** Non-interactive pipeline: only mill-start's interview may prompt the operator
[pipeline-walkaway-mode](proposal-pipeline-walkaway-mode.md) [done]

Only mill-start's initial interview should require the operator's presence. Today every named escape hatch across mill-plan/mill-go/mill-merge (and mill-start's own post-interview discussion-review round) still stops and waits for a text reply even though mill:conversation already bans the AskUserQuestion tool -- it just changed the prompt's shape, not whether it blocks. Proposed: classify every such prompt as auto-continue (pick the numbered Recommended option, log the decision) or still-halts (genuine blocking failures: BLOCKED verdict, failed done-gate, exhausted stuck-escalation retries), so the operator can start the pipeline and walk away. Builds on but is narrower in scope than the existing _autonomous.py flag, which today only covers stuck-handling escalation, not ordinary decision prompts.

## **#083:** _plan_validate false positives block plan authoring
[mill-plan-validate-false-positives](proposal-mill-plan-validate-false-positives.md) [done]

Several _plan_validate.py checks (context-completeness, requirements-quote-indent-drift) fire false positives during mill-plan authoring: bare directory/package tokens in Requirements prose misread as missing Context entries, verdicts drifting based on incidental on-disk state (e.g. a .scratch/ dir created by a parallel run), and quote-indent-drift misfiring on mid-line quotes and on unrelated trailing whitespace from the closing fence. Needs a pass over both checks' heuristics.

## **#084:** pipeline.autonomous_mode warns as unknown config key on every mill invocation
[mill-config-autonomous-mode-unknown-key](proposal-mill-config-autonomous-mode-unknown-key.md) [done]

mill-config.yaml's template documents pipeline.autonomous_mode as read by mill-go/mill-plan for autonomous stuck-handling, but _config.py's known-keys validator doesn't recognize it (warns on essentially every millpy-*.py invocation) and grepping the scripts turns up zero readers. Either wire up the described feature and allowlist the key, or remove the stale template key/comment.

## **#085:** mill-merge-in SKILL.md: _plan_dag helper calls missing signature lines
[mill-merge-in-plan-dag-signature-docs](proposal-mill-merge-in-plan-dag-signature-docs.md) [done]

mill-merge-in/SKILL.md step 4 (Verify) calls _plan_dag._read_batch_frontmatter() and _plan_dag.parse_verify_field() without the inline signature: line used everywhere else in mill-go/mill-merge-in/mill-finalize, so following the prose literally raises AttributeError/TypeError against the real signatures. Add the missing signature: annotations at both call sites.

## **#086:** Self-discovered mill-go/mill-plan skill-doc and behavior gaps
[mill-pipeline-skill-doc-gaps](proposal-mill-pipeline-skill-doc-gaps.md) [done]

A cluster of gaps found via live dry-runs: mill-go's stuck_type:verify 'retry fresh' recovery path doesn't propagate the stuck JSON's failure reason into the re-dispatched implementer's brief, so a retry can silently no-op without ever seeing the real failure; the Entry phase gate doesn't recognize batch-scoped phase values (approved-*, reviewing-*, fixing-*, holistic-reviewing) as resumable and can wrongly halt instead of routing to Resume; mill-plan/SKILL.md's Step 1.5 self-validate call omits the import for _load_root_from_overview; the same Phase: Plan self-validate step has no documented wiki-config-mutation skip-check override (unlike the CLI-driven gate); and harness tool contracts (Monitor's task-id/notification shape vs Agent's) are undocumented in-repo, forcing empirical re-discovery each time.

## **#087:** Verify/build gates leak shell state and ignore nested Go modules
[mill-verify-gate-scoping-bugs](proposal-mill-verify-gate-scoping-bugs.md) [done]

_resolve_holistic_verify (millpy-fix.py) joins every contributing batch's verify: command with plain &&, so an unscoped cd in one batch's command leaks into every subsequent batch's command in the same joined shell invocation. Separately, the go-build-tag-retiering gate (_implementer_common.py) always runs its compile check from project_root, with no awareness of nested Go modules (their own go.mod), producing false 'stuck' verdicts when a legitimately separate nested module gains a build-tagged file.

## **#088:** Improve diagnosability of plan-validate errors and finalize verify-replay failures
[mill-validate-verify-diagnostics-gaps](proposal-mill-validate-verify-diagnostics-gaps.md) [done]

Two related diagnosability gaps in mill's validation/verify error reporting. _check_context_completeness's error dicts ({check, batch, card, path, message}) omit the source line, making malformed/split-backtick false positives (e.g. a bare / token produced by a backtick-wrapped phrase split across two lines) untraceable from the validator's own JSON output alone -- add a line number or the offending raw line text. Separately, millpy-implement.py --stage finalize's verify-replay has no way to distinguish a batch's own regressions from pre-existing, unrelated failures in the same verify: command -- it unconditionally classifies any failure as stuck_type: verify/logic, false-blocking correctly-implemented batches; extend the existing module_verify_baseline mechanism to also snapshot each batch's verify-command failure set before batch 1 starts, and diff finalize's verify-replay failures against that baseline.

## **#089:** markdown skill: use semantic line breaks instead of one unbroken line per paragraph
[markdown-semantic-line-breaks](proposal-markdown-semantic-line-breaks.md) [done]

The markdown skill's "No fixed-column hard-wrapping" rule correctly bans fixed-column wrapping but lands on "single unbroken line each" per paragraph, which has two costs in LLM-driven runs: line numbers become useless as addresses (a reviewer citing file.md:47 points at a 300-word paragraph instead of a sentence), and git diff shows the whole paragraph as removed+re-added for a single-word edit, wasting tokens every time an orchestrator verifies an agent's work. Proposed: adopt semantic line breaks (one line break per sentence) instead -- gives precise addressing and localized diffs, still soft-wraps correctly in a viewer, and never breaks mid-phrase since each line is a whole sentence. Update plugins/mill/skills/markdown/SKILL.md's "No fixed-column hard-wrapping" section (lines 24-26).

## **#090:** mill-go's one-shot pre-batch-1 baseline can't cover a task's own later per-batch-baseline capability
[mill-go-per-batch-baseline-preflight-gap](proposal-mill-go-per-batch-baseline-preflight-gap.md) [done]

mill-go's "0.5. Baseline pre-flight" step (plugins/mill/skills/mill-go/SKILL.md) runs exactly once, before batch 1, against whatever baseline-computation code exists in the worktree at that moment. When a task's own plan introduces new baseline/waiver machinery in an early-to-middle batch (observed live on mill-validate-verify-diagnostics-gaps batch 6), no baseline is ever captured for that batch's own verify command, so genuinely pre-existing failures unrelated to the batch's cards can't be waived and instead force a full self-resolve/retry/block cycle. Needs some way to opportunistically (re)capture a per-batch baseline for a batch whose own commits change the baseline-computation code itself, rather than relying solely on the single pre-batch-1 snapshot.

## **#091:** Script a semantic-line-break reflow for repo markdown (revised mill:markdown skill)
[markdown-semantic-linebreaks](proposal-markdown-semantic-linebreaks.md) [done]

Pure mechanical sweep: write and run a script that reflows repo markdown prose/list items to semantic line breaks (one sentence per line + clause-boundary breaks) per the revised mill:markdown skill, replacing the old one-line-per-paragraph rule. Line breaks only, never reword -- verified by whitespace-collapsed diff equality. Scripted, LLM-orchestrated, not mill-go/mill-quick. Script is kept in-repo as reference for future skill-revision sweeps. Isolated; may run parallel to python-comments-linebreak-sweep specifically (disjoint file types).

## **#092:** Script a semantic-line-break reflow for Python docstrings/comments (revised python-comments skill)
[python-comments-linebreak-sweep](proposal-python-comments-linebreak-sweep.md) [done]

Pure mechanical sweep: write and run a script that reflows Python docstrings/comments to semantic line breaks per the revised python-comments skill's Line-wrap style section. Leaves single-line docstrings/comments, section-divider docstrings, and embedded code/doctest examples untouched. Verified by py_compile/ast-parse success + whitespace-collapsed diff equality. Scripted, LLM-orchestrated, not mill-go/mill-quick. Script kept in-repo as reference. Isolated; may run parallel to markdown-semantic-linebreaks specifically (disjoint file types).

## **#093:** pydocreflow: last-resort width fallback for clause-boundary-free long lines
[pydocreflow-longline-fallback-wrap](proposal-pydocreflow-longline-fallback-wrap.md) [done]

Add a rare last-resort fallback to pydocreflow.py: after semantic + clause splitting, a resulting line that still exceeds a configurable --max-width (default 100) with no clause boundary left to break on gets word-boundary-wrapped as a targeted exception, not a return to fixed-column wrapping. Logs how often it triggers. Threshold is a CLI flag, not a hardcoded constant. Scripted, LLM-orchestrated, not mill-go/mill-quick (mill-quick is structurally blocked here anyway -- pipeline.done_gate is null). Verified via verify.py + ruff. Isolated.

## **#096:** _plan_validate.py: hardcoded tag-name check and fenced-code-block-unaware card parsing
[mill-plan-validate-heuristic-gaps-2](proposal-mill-plan-validate-heuristic-gaps-2.md) [done]

Two more _plan_validate.py heuristic bugs found live (continuing the theme of the already-done mill-plan-validate-false-positives task): verify-excludes-edited-tagged-test hardcodes the Go build-tag name "integration" and misses other tags like scout/smoke used in the same repo's own CONSTRAINTS.md; and _parse_cards treats any "### " line as a card boundary with no fenced-code-block-depth tracking, producing spurious card-missing-field errors when Requirements text quotes a heading inside a fenced block.
