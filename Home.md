# Tasks

# Layer A

## **#016:** Audit mill-start/mill-plan/mill-go for turn reduction [A]
[turn-reduction-audit](proposal-turn-reduction-audit.md)

Mill orchestration is slow mainly from LLM round-trip latency, not script CPU time -- mill-merge alone runs 8-9 steps as separate turns, and the same shape repeats across mill-start, mill-plan, and mill-go-base. This is worse on a Win11 machine running the Cortex EDR, which scans per-process-spawn and per-file-import. A first-pass fork audit found several candidate step sequences (append_phase+git-commit pairs, entry path/config resolution, mill-go-base's Prepare section) that look mechanical enough to collapse into single script calls, plus some borderline cases entangled with operator-facing halts. This task's deliverable is a detailed audit document classifying every step in the three skills as collapsible, borderline, or genuine LLM work -- no implementation yet. Each accepted candidate becomes its own follow-up task.

## **#017:** Auto-approve on review-round cap [A]
[review-cap-auto-approve](proposal-review-cap-auto-approve.md)

When a review-round cap is exhausted without convergence, mill-go-base and mill-plan currently self-resolve-then-escalate or halt, requiring operator intervention. Add an opt-in config flag that instead applies every suggested change from the last review round, treats the round as approved unconditionally, and proceeds straight to handoff/finalize. Default behavior is unchanged when the flag is unset. Needs a plan-time decision on scope (mill-plan's Plan Review loop, mill-go-base's Code Review loop, or both) and should be sequenced against the separate pipeline.max_review_rounds config-read bug, since this flag depends on the round cap actually being read from config.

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
