# Tasks

# Layer A

## **#080:** Blocking phase-wait gate for mill-plan/mill-go chaining [A]
[phase-wait-gate](proposal-phase-wait-gate.md) [active]

Starting mill-go in an empty thread while mill-plan still runs in another currently halts with a tell-the-operator-to-come-back message, and same for mill-plan vis-a-vis mill-start. Feature request: instead of halting, the entry-gate should invoke the harness's Monitor tool with a blocking shell until-loop that polls status.md's phase field on an interval (no per-check token spend) and resumes automatically once ready. Confirmed the exact readiness signals: mill-go should wait for phase: planned specifically (not approved: true alone, which is set earlier and independently during the Plan Review loop, before Handoff re-checks it and flips phase) -- mill-go's own entry-gate already checks both fields, so the waiter should mirror phase: planned. mill-plan should wait for phase: discussed, written by mill-start at Handoff.

# Done

## **#065:** Plan review verdict correctness: unverified platform claims and missing nit_count in subprocess dispatch
[mill-review-verdict-and-counting-gaps](proposal-mill-review-verdict-and-counting-gaps.md) [done]

Plan-review reviewers accept factual claims about Claude Code platform behavior at face value instead of cross-checking plugin.json/harness docs. Separately, _review_plan.py subprocess/psmux dispatch run() path never computes nit_count at its 5 call sites, always reporting 0 regardless of actual [NIT] findings.

## **#066:** Merge-in conflict handling: silent marker-verification gaps, mill-config.yaml chicken-and-egg crash, and undocumented dirty-worktree squash failure
[mill-merge-conflict-robustness-gaps](proposal-mill-merge-conflict-robustness-gaps.md) [done]

The conflict-resolution subagent success report is not verified against residual conflict markers. millpy-merge-in-subagent.py prepare stage crashes with a raw YAML ScannerError when the conflicted file is mill-config.yaml itself. mill-merge/SKILL.md Step 5 Direct-squash has no documented handling for a dirty parent worktree blocking git merge --squash.

## **#067:** Agent-dispatch boundary gaps: source-read guidance, fork directive-echo, and raw FileNotFoundError on missing agent-output
[mill-agent-dispatch-guidance-gaps](proposal-mill-agent-dispatch-guidance-gaps.md) [done]

mill-plan/mill-start give no guidance that source-code reads for plan/discussion accuracy must target the task worktree rather than CLAUDE_PLUGIN_ROOT cache, which can silently diverge in this self-hosted repo. A fork dispatched via Agent(subagent_type: fork) echoed prior conversation context instead of executing its assigned directive. millpy-fix.py --stage finalize crashes with a raw FileNotFoundError instead of a clean message when --agent-output file is missing.

## **#068:** mill-go verify/cleanup gates misclassify build-tag deletions and round-suffixed phases
[mill-go-verify-gate-misclassification](proposal-mill-go-verify-gate-misclassification.md) [done]

go-build-tag-retiering finalize gate false-positives when a whole directory containing a //go:build-tagged file is deleted, running a compile check against a path that no longer exists. Separately, millpy-cleanup's _LIVE_PHASES set doesn't recognize round-suffixed pipeline phases (discussion-fix-rN, plan-review-rN, plan-fix-rN), so live tasks are reported as unknown phase.

## **#069:** mill-vscode/mill-spawn leak CLAUDE_CODE_CHILD_SESSION into spawned VS Code windows
[mill-vscode-spawn-session-leak](proposal-mill-vscode-spawn-session-leak.md) [done]

millpy-vscode.py and millpy-spawn.py's vscode-open path launch 'code' as a subprocess without scrubbing CLAUDE_CODE_CHILD_SESSION/CLAUDE_CODE_SESSION_ID/CLAUDE_CODE_ENTRYPOINT from the child env, so any Claude session opened in the spawned window inherits the child-session marker, disabling transcript saving and forcing manual mode.

## **#070:** mill-plan/review validation false-positives, hard-fails, and truncated failure reasons
[mill-plan-review-validation-gaps](proposal-mill-plan-review-validation-gaps.md) [done]

plan-batch.md's field-legend prose lives outside the template's strip-before-writing comment boundary and gets misparsed by _plan_validate.py's whole-file field-scanners as real Context/Edits/Creates entries, producing dozens of spurious errors. mill-plan/SKILL.md's non-existent-path fix-table row is ambiguous about whether a plan-declared Creates: target satisfies Context:/Edits: references elsewhere in the plan. _plan_validate has no Go-specific check that a batch's verify: command includes -tags integration when the batch edits a //go:build integration-tagged test file, so a batch's verify can silently skip compiling the very assertions it added. Separately, millpy-review-code.py's resolve_ref_paths hard-fails the entire holistic review with verdict: ERROR when a plan card's Context: reference points at a gitignored .scratch/ file that didn't survive a cross-machine transfer, even though the reference is purely informational. And _implementer_common.py's _run_verify_gate truncates a verify failure's reason to the last 2000 chars with no omitted-content marker, silently dropping an earlier, independent package failure from the stuck_type:verify envelope an operator relies on to make an escalation decision.

## **#071:** Cross-machine resume, wiki-daemon health-check, and hub-in-subdirectory config resolution gaps
[mill-cross-machine-resume-and-config-gaps](proposal-mill-cross-machine-resume-and-config-gaps.md) [done]

No mill skill or the wiki daemon's health_check fetches/fast-forwards the local wiki clone against origin before reading it, so a task pushed from another machine is silently invisible until a manual git fetch + merge. health_check() also only pings daemon reachability, not whether the wiki directory is even a valid git repo -- a session ran an entire mill-go pipeline against a wiki with no .git at all, with every commit+push silently swallowed to a log line, surfacing only at Handoff's set_phase call. mill-resume's Phase 1 only checks for .millhouse/.wiki at cwd and routes to mill-setup on any worktree that already exists off the canonical path with missing scaffolding, instead of running Phase 7/8's copy-and-junction (and a worktree move to the canonical path). Separately, millpy-implement.py, millpy-fix.py, millpy-abandon.py, and millpy-merge-in-subagent.py each call _review_common.load_config(git_root, mill_dir) with the outer git repo root instead of the already-resolved hub/project root, so repo-layer mill-config.yaml is silently missed whenever the hub lives in a subdirectory of the git repo.

## **#072:** Review dispatch: no per-round reviewer override, and reviewer_model echoes the dispatch flag instead of the model that ran
[mill-review-dispatch-attribution-gaps](proposal-mill-review-dispatch-attribution-gaps.md) [done]

millpy-review-discussion.py/millpy-review-plan.py expose no --reviewer flag, so switching reviewers for a single round (e.g. to break a stalled review loop) requires manually dispatching the Agent with a subagent_type/model that contradicts the prepare envelope, then passing --actual-model to repair the resulting attribution. Separately, the reviewer_model: field written to review files is populated from --actual-model (the orchestrator's own intent) rather than any self-report from the model that actually ran, making cross-model reviewer comparison unfalsifiable.

## **#073:** mill-start: tracked _mill/ files disappear from the working tree mid-review-loop; existing safeguard covers only status.md
[mill-start-tracked-files-vanish-mid-review](proposal-mill-start-tracked-files-vanish-mid-review.md) [done]

During a discussion-review round, every tracked file under _mill/ (discussion.md, status.md, briefs/, reviews/) was deleted from the working tree by something outside the orchestrator's own edits -- recoverable via git checkout HEAD -- _mill/ since everything was committed, but silent until an unrelated Edit happened to fail. mill-start/SKILL.md's existing Status safeguard only checks and restores _mill/status.md before each phase append; it needs widening to the whole _mill/ tree, and the actual deleter is still unidentified.

## **#074:** mill-merge misjudges worktree topology and mishandles Step 5 squash-restore checkout
[mill-merge-topology-and-squash-restore-gaps](proposal-mill-merge-topology-and-squash-restore-gaps.md) [done]

_inplace.is_inplace decides in-place mode purely from whether <wts>/<slug>/ exists on disk -- a real, separate task worktree parked at any non-canonical path is misdetected as in-place, which would route mill-merge down the in-place bypass against a genuinely separate worktree: a branch-checkout conflict at best, a wrong-worktree squash/push straight to main at worst. Separately, mill-merge/SKILL.md's Step 5 (Direct squash) restore sequence's 'git checkout -- ' is documented as a clean no-op when the parent tracks nothing at task_dir, but in the common worktree-mode case it actually exits 1 with a pathspec error -- not a no-op, and unguarded in the documented script block.

## **#075:** millpy-implement.py --stage baseline: WinError 3 snapshotting a transient/generated file on Windows
[mill-baseline-snapshot-windows-path-gap](proposal-mill-baseline-snapshot-windows-path-gap.md) [done]

The module-wide verify-baseline pre-flight's snapshot-copy step hard-fails with WinError 3 (path not found) when a file present at directory-listing time is gone by the time it's opened/ copied -- observed on a JsonCodeGen-generated file with a hash-like suffix. Non-fatal today (mill-go logs and continues to batch 1 per SKILL.md), but it silently disables the module-wide verify gate for that task. Needs the snapshot-copy step to skip-and-log a file that disappears mid-copy instead of hard-failing, and/or investigation into whether this generated-file naming pattern is a recurring Windows path issue.

## **#076:** Self-discovered mill pipeline bugs: silent archive-tag push failure, ignored --max-rounds override, dead test-registry helper, truncated commit_sha in implementer reports
[mill-pipeline-silent-failure-and-report-bugs](proposal-mill-pipeline-silent-failure-and-report-bugs.md) [done]

Four distinct, file-and-line-level bugs in mill's own dispatch/report/tag machinery, all self-discovered while running mill-go/mill-merge against this repo this session. _archive_tag.create_or_resolve's push calls use check=False and discard the result, so a rejected --force-with-lease push leaves the remote archive tag silently stale with no push_failed signal anywhere. _review_plan.py::run()'s holistic-rounds disablement gate reads the raw config rounds value instead of the already-computed holistic_max_rounds override variable, so --max-rounds N can't force a holistic round when rounds: 0 is configured. _test_registry.write_to only writes to wiki_root/agents.yaml, which _reviewers.load() only reads via its legacy-wiki-fallback path -- dead whenever the plugin template is non-empty (always, in this repo). And 2 of 5 batch implementer agents in one run reported an 8-char abbreviated commit_sha instead of the full 40-char SHA in their final JSON report.

## **#077:** mill-plan autonomy guidance and validation gaps: fork scope violations, missing anti-pause guidance, no mechanical Context/Edits completeness check
[mill-plan-autonomy-and-validation-gaps](proposal-mill-plan-autonomy-and-validation-gaps.md) [done]

Three gaps surfaced from real external usage of mill-plan/mill-go against another repo (loomyard). A scoped Agent(subagent_type: fork) research-only directive was ignored twice in one session -- forks wrote competing plan files, their own task lists, and an out-of-scope config edit instead of just reporting back. mill-plan's autonomous Phase: Plan Review has no explicit rule against AskUserQuestion during a background-reviewer wait, leading to a spurious operator prompt. And _plan_validate.py still has no mechanical check that a card's Requirements prose references are backed by its own Context:/Edits: list -- 5 of 6 holistic review rounds in one planning session re-surfaced the same mechanically-detectable defect class.

## **#078:** mill-plan/SKILL.md doc gaps: missing mill:conversation load, Phase: Plan commit step omits push
[mill-plan-skill-doc-gaps](proposal-mill-plan-skill-doc-gaps.md) [done]

Two small, mechanical SKILL.md gaps in mill-plan's own documentation, both self-discovered during an autonomous mill-plan run this session. Neither mill-plan/SKILL.md nor mill-go/SKILL.md loads the mill:conversation skill (unlike mill-start/SKILL.md, which loads it unconditionally at Step 0 because its operator-facing prompts depend on the skill's numbered-options/no-AskUserQuestion convention being active) -- mill-plan presents structurally identical prompts (e.g. Phase: Plan Review's max-rounds escape) without ever loading the skill that documents and enforces that convention. Separately, Phase: Plan's Commit on the task branch step text has no explicit Push. instruction, unlike every other commit-producing step in the same file (4a/4b/4c/4d, Handoff) -- an executor following the literal step text could leave the initial plan commit unpushed, a window where local and remote silently diverge.

## **#079:** mill-plan: Requirements find/replace fences lose byte-exactness under list-nested indentation
[mill-plan-requirements-byte-exactness-gap](proposal-mill-plan-requirements-byte-exactness-gap.md) [done]

Self-discovered during a mill-plan run: when a docs-editing card's Requirements quotes exact source text in a fenced code block nested under a - **Requirements:** list item, natural Markdown list-continuation indentation gets baked into the fence's literal byte content, so the Find: text no longer byte-matches the source file and silently breaks any literal old_string Edit-tool match an implementer would use. _plan_validate.run's self-run gate has no check that catches this -- it was caught only by an independent holistic plan reviewer diffing quoted text against actual source. Two possible fixes: (a) mill-plan/SKILL.md's Phase: Plan guidance explicitly warns that source-verbatim fences in Requirements must be dedented to column 0 regardless of surrounding list nesting, or (b) _plan_validate gains a check flagging a card's quoted Find:-style fence as suspicious when it isn't a literal substring of the file(s) named in that card's Edits:.
