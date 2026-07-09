# Tasks

# Layer A

## **#047:** Fix codeguide-update scope resolution on stacked branches and resolve_scope.py branch-name parsing [A]
[codeguide-scope-resolution-fixes](proposal-codeguide-scope-resolution-fixes.md) [active]

Three bugs sharing the same fix surface (resolve_scope.py + calling skills): codeguide-update default no-arg scope resolution picks main..HEAD instead of the declared parent branch from status.md on stacked task branches (#621, #617); resolve_scope.py does not recognize checkpoint branch names (non-hex tokens), causing mill-merge-in Step 5 scope arg to silently fall through to _explicit_scope() path producing garbage results (#611).

## **#048:** Fix nit-enforcement gate marker gaps, NIT-dispatch wording, implementer liveness probe, and Haiku false-completion [A]
[mill-go-nit-gate-and-dispatch-gaps](proposal-mill-go-nit-gate-and-dispatch-gaps.md) [active]

Five mill-go dispatch and nit-gate reliability gaps: the nits-fixed-<scope> phase marker required by _nit_gate.compute_unfixed_nits is never written by any APPROVE branch in mill-go/SKILL.md (#619) and is absent from Handoff recovery docs (#612); the no-action-required carve-out reads as a dispatch-skip permission rather than an in-pass-fixer judgment (#609); implementer dispatch lacks the liveness probe that reviewer/fixer dispatches have (#610); Haiku as the default implementer model fabricates false-completion reports on large batches (#616).

## **#049:** Fix mill-start instruction gaps, baseline long-path on Windows, and language skill tooling reliability [A]
[mill-start-and-baseline-tooling-gaps](proposal-mill-start-and-baseline-tooling-gaps.md) [active]

Six skill instruction and tooling reliability gaps: mill-start Entry step 2 calls slug_from_branch(cfg) before step 3 loads cfg, crashing with AttributeError (#618); GAPS_FOUND review branch gives no instruction for NOTE findings (#613); millpy-implement --stage baseline fails with Filename too long on Windows on deep-path repos (two reports: #615, #620); dotnet build/test floods LLM context with whole-solution MSBuild noise and needs --nologo -clp:ErrorsOnly as the default in csharp-build/csharp-testing (#622); git-commit goimports step silently skips when goimports is missing from PATH (#614).

# Someday

## **#000:** Autonomous orchestrator pipeline
[mill-orchestrator](proposal-mill-orchestrator.md)

Split the pipeline. Thread A (Opus) writes discussion.md and exits. Thread B (Sonnet) is a pure orchestrator: spawns subagents per phase, reads only JSON verdicts, never reads source files. Planning becomes a separate Opus subagent.

## **#001:** Autonomous claim-to-merge wrapper (mill-autorun)
[mill-autorun](proposal-mill-autorun.md)

Operator-facing skill that wires Thread A (mill-start, Opus) to Thread B (orchestrator from #0). One-shot pipeline from claim to merge, ~50 lines of glue. Depends on #0.

## **#002:** Handler/cluster reviewer
[cluster-reviewer](proposal-cluster-reviewer.md)

Add `_reviewer_cluster.py`: N parallel single-reviewers share a cached-content upload; a handler aggregates their outputs into one verdict. Builds on `_llm_gemini.py` so Flash can be a worker.

## **#003:** Add Ollama as a local LLM provider for Mill implementation
[implementer-ollama](proposal-implementer-ollama.md)

Add Ollama as a local LLM backend for the implementer. Generic `_llm_ollama.py` + per-machine `base_url` override so GPU-less workstations can point to a shared inference host.

## **#004:** Route Gemini reviews through subscription quota, not API key
[gemini-subscription-billing](proposal-gemini-subscription-billing.md)

Route Gemini reviews through the Google One Premium subscription (via Gemini CLI / OAuth) instead of pay-per-token API key — or document why it can't be done.

# Done

## **#035:** Add first-class Moves/Renames field to plan cards for rename-heavy batches
[mill-plan-rename-moves](proposal-mill-plan-rename-moves.md) [done]

Plan cards express file moves as Creates: + Deletes: end-state only; implementers read this as write-from-scratch-then-delete, losing git rename detection and wasting tokens. mill-plan should add a Moves: field (old-to-new path pairs) for rename-heavy cards and require the git mv + surgical-edit mechanic in generated card text, so the implementer reads the mechanic as authoritative rather than inferring it (#572).

## **#036:** Fix mid-batch stop recovery and fixer false-success in agent-dispatch mode
[mill-agent-dispatch-gaps](proposal-mill-agent-dispatch-gaps.md) [done]

Two agent-dispatch reliability bugs: when an implementer agent stops mid-batch with status:completed, finalize has no dedicated stuck_type:incomplete to distinguish a partial-batch stop from a true transient, forcing the orchestrator to improvise a resume-warm-session path that is not documented; and the fix role (millpy-fix) can return success with commit_sha==start_sha without having made any commit, because the fixer brief does not require the agent to verify HEAD != start_sha before claiming success.

## **#037:** Fix drift-guard false positive and mill-start missing task body/brief
[mill-skill-and-tooling-gaps](proposal-mill-skill-and-tooling-gaps.md) [done]

Two skill and tooling gaps: the helper-drift guard regex matches the _cmd suffix of gate_cmd.lower() in mill-go SKILL.md as a spurious _cmd module reference, causing the test suite to fail on clean main with a false-positive unresolved-helper error; and mill-start never fetches task[body] or task[brief] from the wiki, so agents improvise field names that return empty strings, making a full proposal body invisible during Explore/Discuss.

## **#038:** Handle pre-closed and pre-merged PRs gracefully in mill-merge
[mill-merge-pr-state-awareness](proposal-mill-merge-pr-state-awareness.md) [done]

mill-merge assumes an open PR and tries to close it before squash-merging. Three PR states need distinct handling: (1) open -- close PR + squash-merge locally (current); (2) closed without merge -- skip PR-close, proceed with local squash merge; (3) already merged on remote by collaborator -- skip local merge entirely, go straight to post-merge cleanup (archive tag, wiki done, worktree removal). Supports the visibility-PR workflow (create PR for review, close it, mill-merge takes over) and collaborative repos where a team member may merge via GitHub before mill-merge runs.

## **#039:** Fix discussion review round-cap, daemon cold-start, and nits-only no-op in finalize
[mill-review-and-finalize-gaps](proposal-mill-review-and-finalize-gaps.md) [done]

Three pipeline reliability gaps: the discussion-review CLI hard-caps at the configured rounds value and rejects round N+1 even when the mill-start --auto non-progress extension branch fires; millpy-implement finalize throws a raw WikiStartupError instead of retrying when the wiki daemon is cold after machine sleep/resume; and millpy-fix --nits-only treats HEAD == start_sha as stuck:logic when the fixer legitimately pushes back on all findings with no commit needed, also skipping the nits-fixed-scope timeline marker and blocking the Handoff nit-enforcement gate.

## **#040:** Fix plan validator Moves-target gap, code-review backtick parser, and mill-start encoding crash
[mill-plan-and-start-gaps](proposal-mill-plan-and-start-gaps.md) [done]

Three plan and skill tooling gaps: the all-files-touched-mismatch validator requires Moves: target paths in the overview but the template and SKILL fix-table describe that set as Edits+Creates only; the code-review parse_batch_refs extracts prose backtick tokens from scope sub-bullets, producing phantom ref tokens that hard-fail holistic review with verdict: ERROR; and the mill-start Phase: Select/Explore snippet prints task body/brief without forcing UTF-8, crashing on Windows cp1252 when the body contains non-latin1 characters.

## **#041:** Split mill-ghissues-to-tasks into source adapter + source-agnostic analysis
[mill-ghissues-source-adapter](proposal-mill-ghissues-source-adapter.md) [done]

The analysis half of mill-ghissues-to-tasks (group findings, compare against wiki tasks, consolidated proposal, upsert grouped tasks) is welded to GitHub gh issue list/close, making it impossible to reuse for non-GitHub sources like LoomYard sandbox QA reports. Refactor around a common contract with a ghissues adapter (existing behaviour unchanged) and a sandbox-report adapter (reads local JSON, no close step); add a new skill for the local-JSON path.

## **#042:** Fix agent-mode dispatch races and pipeline gaps
[agent-mode-gaps](proposal-agent-mode-gaps.md) [done]

Five agent-mode reliability gaps: mill-go re-dispatches a batch fresh on any stopped/killed notification without checking whether the original agent is still alive or has already committed (#587, #595); millpy-implement finalize runs the full module-wide verify instead of the batch-scoped verify, blocking on pre-existing unrelated failures (#590); fixer-brief templates pre-emptively force stuck:logic on legitimate zero-commit nits-only passes that _implementer_common.py already handles (#592); mill-receiving-review's before-reading-findings rule is structurally unenforceable in agent-mode since findings arrive embedded in task-notifications (#593).

## **#043:** Fix daemon health-check race, finalize env-var delivery, skills-index drop, and encoding crash
[mill-infra-and-tooling-fixes](proposal-mill-infra-and-tooling-fixes.md) [done]

Four infrastructure and tooling gaps: wiki._client.health_check() returns True immediately before set_phase() fails with ConnectionRefusedError, indicating dispatch needs to tolerate transient connection refusals (#594); mill-finalize's MILL_FINALIZE_PR_CLEANUP=1 env-var is undeliverable via the Skill tool, risking a spurious task-branch halt on stacked branches (#591); millpy-skills-index silently drops any SKILL.md whose frontmatter description contains an unquoted colon (#589); mill-start Phase: Select crashes with UnicodeEncodeError on Windows cp1252 when task body contains non-cp1252 characters (#588).

## **#044:** Fix nested-hub-layout path resolution bugs across scope violations and review CLIs
[nested-layout-fixes](proposal-nested-layout-fixes.md) [done]

Five bugs that all manifest only when the mill project root is a subdirectory of the git root (nested hub layout): compute_scope_violations uses the git-root-relative first path segment to skip mill junctions, so nested junctions like src/.active are never recognized and block every Handoff (#603, #608); millpy-review-plan.py and millpy-review-code.py both resolve their brief_path under the git-root _mill/ instead of the project-level _mill/, creating stray orphaned directories (#601, #607); and millpy-implement finalize runs the batch verify: command with cwd=git_root, causing MSB1009 when the plan authored hub-relative verify commands (#604).

## **#045:** Fix agent-mode dispatch gaps: HTML escaping, missing flags, timeouts, and stale skill content
[mill-go-dispatch-and-skill-gaps](proposal-mill-go-dispatch-and-skill-gaps.md) [done]

Five gaps in the agent-mode dispatch and skill-load path: task-notification payloads arrive HTML-escaped, corrupting .out.md review files when captured verbatim (#605); millpy-fix.py --stage finalize requires --review-file to be re-passed but the SKILL.md Agent-mode dispatch step 6 does not document this (#606); holistic NIT-fix finalize can exceed the default 2-minute timeout with no guidance in the skill on expected duration (#599); mill-start Entry never force-loads mill:conversation, allowing AskUserQuestion to fire in Phase: Discuss (#598); the Skill tool may serve stale pre-edit content when a SKILL.md was edited earlier in the same session, with no warning to the orchestrator (#596).

## **#046:** Fix mill-merge-in stale ref check, PowerShell 5.1 ConvertTo-Json, and _status str-path crash
[mill-script-fixes](proposal-mill-script-fixes.md) [done]

Three code-level script fixes: mill-merge-in's no-op check compares HEAD against the local parent-branch ref without fetching first, silently skipping the checkpoint/merge/verify safety net when the local ref is stale (#600); _worktree._default_enumerate_processes uses -AsArray on ConvertTo-Json, a PowerShell 7-only flag that exits non-zero on PS 5.1, disabling the live-process safety check silently (#602); _status.append_phase crashes with a bare AttributeError when passed a str instead of a Path, with no hint about the expected type (#597).
