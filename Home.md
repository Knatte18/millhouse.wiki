# Tasks

# Layer A

## **#016:** Audit mill-start/mill-plan/mill-go for turn reduction [A]
[turn-reduction-audit](proposal-turn-reduction-audit.md)

Mill orchestration is slow mainly from LLM round-trip latency, not script CPU time -- mill-merge alone runs 8-9 steps as separate turns, and the same shape repeats across mill-start, mill-plan, and mill-go-base. This is worse on a Win11 machine running the Cortex EDR, which scans per-process-spawn and per-file-import. A first-pass fork audit found several candidate step sequences (append_phase+git-commit pairs, entry path/config resolution, mill-go-base's Prepare section) that look mechanical enough to collapse into single script calls, plus some borderline cases entangled with operator-facing halts. This task's deliverable is a detailed audit document classifying every step in the three skills as collapsible, borderline, or genuine LLM work -- no implementation yet. Each accepted candidate becomes its own follow-up task.

## **#017:** Auto-approve on review-round cap [A]
[review-cap-auto-approve](proposal-review-cap-auto-approve.md) [ready-to-merge]

When a review-round cap is exhausted without convergence, mill-go-base and mill-plan currently self-resolve-then-escalate or halt, requiring operator intervention. Add an opt-in config flag that instead applies every suggested change from the last review round, treats the round as approved unconditionally, and proceeds straight to handoff/finalize. Default behavior is unchanged when the flag is unset. Needs a plan-time decision on scope (mill-plan's Plan Review loop, mill-go-base's Code Review loop, or both) and should be sequenced against the separate pipeline.max_review_rounds config-read bug, since this flag depends on the round cap actually being read from config.

## **#018:** mill-finalize/mill-merge-in citation-scan pathspec `:!_mill` fails on git 2.53+ [A]
[mill-finalize-citation-scan-pathspec-magic-bug](proposal-mill-finalize-citation-scan-pathspec-magic-bug.md)

The documented citation-scan snippet's short-form exclude pathspec `:!<task_dir>` fails with "Unimplemented pathspec magic '_'" on git 2.53+ when excluding the standard `_mill` task dir. Fix: switch to the long-form `:(exclude)_mill` in mill-finalize Step 3, the mirrored snippet in mill-merge-in, and mill-merge.

## **#019:** mill-plan: Phase Plan Review's 4b/4c/4d re-validate gate says "7 kwargs", drops done_gate [A]
[mill-plan-done-gate-kwargs-count-drift](proposal-mill-plan-done-gate-kwargs-count-drift.md)

Phase: Plan's self-validate call passes 8 keyword arguments to _plan_validate.run including done_gate, but steps 4b/4c/4d's re-validate prose says "identical 7 keyword arguments" and omits done_gate -- weakening every fix-pass re-validation gate whenever a hub's pipeline.done_gate is set. Fix: align 4b/4c/4d's enumeration with Phase: Plan's eight kwargs.

## **#020:** _plan_validate.py _resolve_symbol_files: naive whole-file text search, no declaration-form check [A]
[plan-validate-context-completeness-symbol-branch-bugs](proposal-plan-validate-context-completeness-symbol-branch-bugs.md) [ready-to-merge]

All 6 items trace to the same function's same underlying flaw -- word_re.search(content) over raw file text with no declaration-form check, plus a len(matches) != 1 ambiguity guard that discards package-qualified references instead of resolving them. Symptoms: package-qualified symbols ignored; backticked JSON keys and a hook-event-name string matched as symbol declarations inside unrelated files; a match inside a comment, not a declaration; common identifiers resolving into a deprecated/out-of-solution source tree. One fix (declaration-form parsing + qualified-name disambiguation + solution-scope filtering) addresses all 6. Spot-checked against commit ae07b506: that commit only touched the path-token branch below; this function is unchanged since before it.

## **#021:** _plan_validate.py context-completeness: path-token exemption list gaps [A]
[plan-validate-context-completeness-path-branch-gaps](proposal-plan-validate-context-completeness-path-branch-gaps.md)

Distinct from the symbol branch above -- this is the path-shaped-token exemption list, missing three specific phrasings: illustrative filenames in Requirements: prose, an inline literal-value enumeration outside a fence, and a same-line "batch N owns/fixes `path`" cross-batch ownership phrase. Fix: extend the exemption template set, mirroring the existing negation/citation templates ae07b506 already added to this branch.

## **#022:** mill-plan: entry-gate wait for upstream mill-start misses discussion-gap-fix-r{N} and races the pinning commit [A]
[mill-plan-entry-gate-wait-trigger-gaps](proposal-mill-plan-entry-gate-wait-trigger-gaps.md) [ready-to-merge]

Two duplicate reports that the wait's regex list omits discussion-gap-fix-r{N} -- the same one-phase-short gap issue #821 already fixed for discussion-fix-r{N}. A third, related report: a race where the wait polls status.md on disk for phase: discussed, but Phase: Plan pins discussion_sha from a committed blob, so READY can fire before mill-start's commit lands.

## **#023:** _plan_validate.py: subprocess trace noise, batch-oversized TDD cap, unrelated-test-file and fence-unaware parser bugs [A]
[plan-validate-misc-check-and-perf-bugs](proposal-plan-validate-misc-check-and-perf-bugs.md) [ready-to-merge]

Four unrelated _plan_validate.py bugs, small enough individually to group under one task: per-path git check-ignore subprocess tracing floods stdout; batch-oversized's whole-file-byte estimate makes TDD structurally impossible for a large source+test pair; verify-unrelated-test-file flags a batch's own subject-under-test's test file as unrelated when split across batches; the card/field parser isn't fence-aware, misreading a quoted markdown heading as a section break.

## **#025:** mill-go-base: orchestration robustness gaps [A]
[mill-go-base-orchestration-robustness-gaps](proposal-mill-go-base-orchestration-robustness-gaps.md) [active]

Seven mill-go-base robustness bugs: serialized entry-gate wait + baseline pre-flight with no data dependency forcing it; no documented resume procedure for an externally-fixed blocked batch; incomplete-recovery can cold-dispatch a duplicate implementer while the original is still alive; holistic crash-recovery's freshness check assumes one phase-occurrence per round; APPROVE branch's NIT-fix dispatch omits a capture+finalize reminder; TaskOutput liveness probe dumps the full subagent JSONL transcript; a concurrent mill-cleanup can delete the task worktree mid-Handoff.

## **#026:** millpy-implement.py / _done_gate.py: Windows baseline teardown, truncated failure reason, ignored --start-sha [A]
[millpy-implement-and-done-gate-cli-bugs](proposal-millpy-implement-and-done-gate-cli-bugs.md) [ready-to-merge]

Baseline-worktree teardown fails with a Windows file-lock error (WinError 32, leaves a stray .scratch dir -- echoes the already-done WinError-145 task but a different locked file); _done_gate.run_gate's captured reason is tail-truncated, usually dropping the actual go test failure under passing-package noise; millpy-implement --stage finalize silently ignores an orchestrator-supplied --start-sha correction.

## **#027:** Review output reliability: metadata misattribution and factual-accuracy failures [A]
[review-output-reliability-and-attribution-bugs](proposal-review-output-reliability-and-attribution-bugs.md) [ready-to-merge]

millpy-review-plan --stage finalize records reviewer_model from the configured alias, not the actually-dispatched agent-mode reviewer; reviewer_self_id gave five different (one wrong) answers across five rounds with one fixed reviewer; a holistic code reviewer miscounted a valid 40-char SHA as 39 characters; another reviewer raised a BLOCKING finding contradicting the golden file's actual bytes.

## **#028:** _config.py / _treeguard.py: silently-ignored config keys and unguarded str-vs-Path args [A]
[shared-helper-script-validation-gaps](proposal-shared-helper-script-validation-gaps.md)

_config.load_config silently ignores pipeline.max_review_rounds/max_discussion_review_rounds (stderr-only warning, wrong key named); _treeguard.check_and_restore has no argument-type guard, raising a raw AttributeError instead of a clear TypeError.

## **#029:** mill-merge / mill-merge-in: brief-staging path bug and easy-to-miss caching instruction [A]
[mill-merge-family-doc-gaps](proposal-mill-merge-family-doc-gaps.md)

mill-merge-in's Step 5.5 brief-staging used an absolute path, breaking its own regression-lock test; mill-merge's Entry Step 5 cached_task/cached_task_description caching instruction sits far from its point of use and was skipped in a live run, with no documented recovery path.

## **#030:** mill-start Explore: Agent(subagent_type: fork) dispatch fails to perform assigned investigation [A]
[mill-start-explore-fork-dispatch-failure](proposal-mill-start-explore-fork-dispatch-failure.md) [ready-to-merge]

Two consecutive fork dispatches for a well-specified Explore-phase task returned zero grounded findings -- more severe than the skill's existing "Fork echo caution" section anticipates.

# Layer B

## **#024:** mill-plan: planning-process documentation/procedure gaps [B]
[mill-plan-planning-process-documentation-gaps](proposal-mill-plan-planning-process-documentation-gaps.md)
Depends on: #019

Five distinct mill-plan process/documentation bugs: verify-shape templates state the PYTHONPATH= rule unconditionally, contradicting the skill's language-conditional carve-out; template paths are repo-relative instead of ${CLAUDE_PLUGIN_ROOT}-relative; blocked-resume --max-rounds threading is documented for one round only; fix-pass steps never re-run the full _plan_validate gate before committing (depends on mill-plan-done-gate-kwargs-count-drift landing first, since this fix would otherwise add a new call site using the same wrong 7-kwarg enumeration that task fixes); batch clean-tree gates don't account for the current batch's own untracked implementer brief.

# Done

## **#000:** _plan_validate.py context-completeness check: misses bare symbol/identifier references entirely, only matches path tokens
[plan-validate-context-completeness-missing-symbol-refs](proposal-plan-validate-context-completeness-missing-symbol-refs.md) [done]

The exact same gap reported four separate times: the check only fires on path-shaped tokens in a card's Requirements:, so a card naming a bare symbol/function/type (not a path) in a file absent from that card's Context:/Edits: passes the gate silently. One session alone hit this same class of finding in three separate review rounds before it was reported here.

## **#001:** _plan_validate.py context-completeness check: false positives across gitignored/quoted/negated/citation/cross-reference prose
[plan-validate-context-completeness-false-positive-exemptions](proposal-plan-validate-context-completeness-false-positive-exemptions.md) [done]
Depends on: #000

Eight reports of the check firing on Requirements: prose that names a path without actually depending on reading it: a gitignored scratch path that only exists locally, a path quoted as a string literal or grep exclusion, a path named only as a negation ("no X is involved") or a forward pointer to a later card's own Creates: target, and citation phrasing ("named X rather than Y") the existing exemption marker list doesn't cover. The eighth is the holistic reviewer's mirror-image bug: it BLOCKs on the exact same-line prohibition paths the validator itself already exempts. All eight point at the same fix locus -- the check's exemption logic.

## **#002:** _plan_validate.py verify: command validation: false positives, missing escape hatches, and a doc/enforcement mismatch
[plan-validate-verify-command-validation-bugs](proposal-plan-validate-verify-command-validation-bugs.md) [done]

verify-full-suite false-positives on legitimate compound/nested-module test commands (go vet ./..., go -C <dir> test ./..., a repo-wide go test ./... that matches the hub's own done_gate) and has no escape hatch for an overview-level (batch: null) finding or a non-Python remedy row for a dotnet finding. A reviewer can also request a fix that verify-full-suite itself then refuses, costing a review round. Related: CLAUDE.md documents the PYTHONPATH= prefix rule for the sibling verify-not-isolated check as if it applies to every project, but it's only enforced for Python projects.

## **#003:** _plan_validate.py: Batch Index/batch-file verify: drift, flattened-fence, and large-file-citation gaps
[plan-validate-batch-index-drift-and-misc-checks](proposal-plan-validate-batch-index-drift-and-misc-checks.md) [done]

Two reports of the same gap: the overview Batch Index's verify: can silently diverge from a batch file's own frontmatter verify: null, disabling verify replay with nothing catching it. Separately, the requirements-quote-indent-drift check misses under-indented (flattened) Requirements fences, and there's no way to cite a large file's exact signature without paying the full Context: cost.

## **#004:** mill-go: done-gate halt path and cleanliness-gate recovery are under-documented
[mill-go-done-gate-halt-and-cleanliness-recovery](proposal-mill-go-done-gate-halt-and-cleanliness-recovery.md) [done]

The pre-done-gate halt path omits the builder-lock release instruction, and two separate reports say it doesn't reference the already-existing mill-done-gate-fixer agent for the fixer-dispatch step; its Python subprocess snippet also gets blocked by the auto-mode classifier. Two more reports describe the same cleanliness-gate gap from different angles: no recovery path when a task's parent branch is squash-merged and deleted before the child is built. Rounding out the cluster: mill-pause has no guidance for an in-flight Agent dispatch (so the orchestrator wrongly stops it), step 5.5's warm-resume completed notification can be stale, and the ephemeral-scope-violations cleanliness allowlist has no __pycache__/.pyc entry for the one sanctioned Python exception dir.

## **#005:** mill-go: concurrency, silently-ignored fields, and bookkeeping bugs in execution/handoff
[mill-go-execution-and-bookkeeping-bugs](proposal-mill-go-execution-and-bookkeeping-bugs.md) [done]

A fork dispatched for a read-only file read executed live Handoff mutations concurrently; per-batch implement finalize's scope_violations field is silently ignored; there's no supported mechanism to descope approved-plan batches mid-execution; stuck_type:verify self-resolve card numbering can collide across batch files; finalize verify replay uses the orchestrator's PATH instead of the implementer's, causing spurious stuck_type:verify; and mill-go-base's Entry section references cfg/wiki_path before they're defined, with a companion doc bug where ${CLAUDE_PLUGIN_ROOT} is pre-resolved to a stale literal path.

## **#006:** mill-plan: review-round cap and skip-check threading bugs
[mill-plan-review-round-cap-and-skip-check-threading](proposal-mill-plan-review-round-cap-and-skip-check-threading.md) [done]

Plan-fix rounds only re-validate the DAG, not the full _plan_validate gate, letting non-DAG errors slip through to a pushed commit. There's no documented path for an operator-raised --max-rounds cap or for approving a plan after a max-rounds block. --skip-check exemptions aren't threaded across review rounds -- reported once in general and once for the specific verify-full-suite case -- so a justified exemption dead-ends at the two-pass cap either way.

## **#007:** mill-plan: entry-gate, timeline, and script-portability bugs
[mill-plan-entry-gate-and-misc-bugs](proposal-mill-plan-entry-gate-and-misc-bugs.md) [done]

Four unrelated mill-plan bugs from the same review area: step 4b/4c omit plan-review-r{N} timeline rows, under-recording review rounds; the entry gate accepts phase: discussed while mill-start is still writing discussion.md; Explore-phase fork dispatch lacks mill-plan's own scope guardrail; and the self-run _plan_validate snippet fails under plain python3 because pygit2 is missing.

## **#008:** millpy-review-plan: verdict/envelope disagreement and reviewer_model mis-recording
[review-plan-verdict-envelope-model-bugs](proposal-review-plan-verdict-envelope-model-bugs.md) [done]

Three reports of the same class of bug: a finalized review file's own written verdict (APPROVE/REQUEST_CHANGES) contradicts the blocking-count-derived JSON envelope verdict it emits. Two more reports of a second duplicate bug: reviewer_model records the configured model rather than the actually-dispatched one. The sixth is distinct: the review-plan brief doesn't require mechanism claims to be source-verified, letting a wrong one propagate for 3 rounds.

## **#009:** mill-merge-in/mill-finalize/codeguide-update: cleanup-ordering and path-resolution bugs
[mill-merge-finalize-codeguide-bugs](proposal-mill-merge-finalize-codeguide-bugs.md) [done]

mill-merge-in crashes on closed-PR re-entry once mill-finalize's cleanup commit has already removed _mill/status.md, instead of receiving the already-resolved parent branch explicitly. Separately, codeguide-update's inline-mode docs are staged but never committed, its --recompute-baseline step lacks the extended-timeout/background-dispatch guidance other verify-replay calls get, mill-finalize's pre-merge _mill/ cleanup silently kills roadmap citations of _mill/discussion.md, and resolve_scope.py mis-resolves paths in a nested-hub-root layout.

## **#010:** mill-implementer: commit_sha transcription/truncation and final-status-line reliability
[implementer-commit-sha-and-status-line-reliability](proposal-implementer-commit-sha-and-status-line-reliability.md) [done]

The implementer brief asks agents to restate commit_sha in prose as well as in the final JSON line, giving two independent chances to transcribe it wrong (prose has been the error site both times observed); self-reported commit_sha has also been seen truncated to 39 hex chars in the JSON report, and the implementer sometimes ends its turn on explanatory prose instead of the required final JSON status line. Related: mill-merge-in-subagent.py's --mode conflicts finalize returns a misleading commit_sha, and git-commit has a staging race that lands moved-file commits with stale pre-edit content.

## **#011:** millpy-implement/bg: Windows baseline-worktree teardown (WinError 145) and stale liveness reporting
[mill-go-windows-baseline-teardown-and-bg-liveness](proposal-mill-go-windows-baseline-teardown-and-bg-liveness.md) [done]

The exact same Windows teardown failure reported four times: the disposable verify-baseline worktree fails to tear down (WinError 145, locked obj/ dir), leaving orphaned .scratch directories behind. A fifth, related report says the per-batch temp-checkout baseline undercounts vs. a live worktree. The remaining two reports are also a duplicate pair: _bg.check_bg_status reports a live millpy-bg worker as dead (worker PID reported dead while its subprocess.run child is still running on Windows).

## **#012:** millpy-implement/fix.py: stuck-type false positives and session-hygiene gaps
[millpy-implement-fix-stuck-type-false-positives](proposal-millpy-implement-fix-stuck-type-false-positives.md) [done]
Depends on: #005, #011

millpy-implement finalize's dirt-check flags its own just-written .out.md as stuck_type:logic; millpy-fix.py's holistic-scope finalize never forwards verify baselines, causing false-positive verify/logic stuck; millpy-implement prepare re-fired without --resume reuses a stale session_id/start_sha; and millpy-bg's baseline pre-flight dies silently with no diagnostic in the log. Sequenced after the two clusters that touch the same finalize verify-replay/baseline-dispatch code paths (the PATH bug in mill-go-execution-and-bookkeeping-bugs and the Windows teardown/liveness fixes), so this pass lands on top of both instead of racing them.

## **#013:** mill-start: discussion-review timeline gaps and stray orch-review.md scratch file
[mill-start-discussion-review-timeline-and-orch-review-hygiene](proposal-mill-start-discussion-review-timeline-and-orch-review-hygiene.md) [done]

A discussion-gap-fix round appends no timeline row, leaving a phase gap in status.md. Separately, two reports of the same bug: discussion-review writes a stray _mill/orch-review.md outside the .scratch/ convention -- left untracked and persisting across task branches, invisible to every cleanup gate.

## **#014:** code-comments skill: prohibit enumerating current consumers/writers of a shared resource
[code-comments-skill-consumer-enumeration-rule](proposal-code-comments-skill-consumer-enumeration-rule.md) [done]

A genuine standalone item -- nothing else in this batch touches the code-comments skill. Add a rule against comments that enumerate a shared resource's current callers/consumers by name -- that list rots as the codebase evolves, same rationale already applied to comments referencing "the current task/fix/callers."

## **#015:** Review prompt/output file listings resolve plan-relative paths to absolute before display, instead of keeping them relative
[review-manifest-listings-full-path-clutter](proposal-review-manifest-listings-full-path-clutter.md) [done]

Plan cards already declare `Context:`/`Edits:`/`Creates:` as relative paths (`plan-batch.md`'s own template: `path/a`, `path/b`) -- there is no plan-format change needed here. The leak is entirely in the review backend: `_review_common.py`'s `resolve_ref_paths()` joins each relative token onto `project_root`/`git_root` to actually read the file, and that resolved absolute `Path` is what then flows straight into `build_manifest_section()` (`## Files included (N=...)`), the `--- FILE: {p} ---` bulk-dump delimiters, and the `## Intentionally deleted` section -- nobody re-relativizes it before display. The same pattern repeats in `_review_plan.py`'s tool-use `read_list`/`batch_list` (4 call sites), `_review_code.py`'s equivalent lists, and `millpy-merge-in-subagent.py`'s `conflicting_files` list (which already threads `PROJECT_ROOT` as a separate template field, but still repeats the full path per file). Across a 24-file manifest this is pure repeated-prefix clutter in both the LLM prompt and the persisted review artefact. Expected: state the root once, then list every file relative to it -- reusing the exact relative form the plan card already wrote.
