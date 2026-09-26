# Tasks

# Layer A

## **#006:** millpy-implement finalize/resume fixes and the red integration suites [A]
[implement-recovery-and-integration-tests](proposal-implement-recovery-and-integration-tests.md) [ready-to-merge]
Depends on: #005

Finalize counts a Commit: none card as a missing commit and returns a false incomplete; --resume-incomplete prepare re-renders the tracked brief without committing it so finalize fails dirty; mill-go-base's blocked-batch resume procedure should say to use --resume-incomplete when preserve_start_sha=True. Also repair the five integration suites that fail on main (test-spawn, test-plan-assets, test-merge, test-go-assets, test-agent-mode-commit-target), two of which exercise millpy-implement, so the fixes can be verified by them.

## **#007:** plan validator and wiki-guard hook false positives [A]
[tooling-false-positives](proposal-tooling-false-positives.md) [active]

_plan_validate context-completeness resolves BCL types and qualified Type.Member symbols to wrong repo files (framework types must never resolve to repo files, Type.Member resolves via Type, members the card's own Edits: file declares count as covered); the PreToolUse Bash hook that guards the wiki matches the .wiki substring anywhere in the command, including quoted text and heredocs, and should block only commands that actually read or write the wiki clone.

## **#009:** mill-start --orch: notify the parent when discussion.md is ready [A]
[orch-wait-notify-parent](proposal-orch-wait-notify-parent.md) [ready-to-merge]

In mill-start --orch, orch-wait sends one SendMessage to parent_thread saying discussion.md is ready for review (run /orch-review <slug>) before it waits for orch-review.md, so the orchestrator no longer has to pre-arm orch-review; failures fall back to today's behaviour. Also record in harness-tool-contracts.md that messages reach idle listed peers.

# Done

## **#000:** Remove batch review (plan-review.batch / code-review.batch)
[remove-batch-review](proposal-remove-batch-review.md) [done]

Per-batch plan and code review were disabled almost immediately because they were too expensive, and are never used. Remove them permanently from code, config, templates, skills and tests; the holistic reviews stay.

## **#001:** Prefix session names with repo short name; add mh:orch session
[session-name-short-prefix](proposal-session-name-short-prefix.md) [done]

Session names are machine-global, so worktree sessions <slug>:<phase> can collide across repos. Name them <short_name>:<slug>:<phase> (lower-cased at assembly, config short_name unchanged), add an orch session to the hub tasks (<short_name>:orch), and make sure every repo has an explicit repo.short_name.

## **#002:** status.md: rename parent to parent_branch, add parent_thread
[status-parent-fields](proposal-status-parent-fields.md) [done]
Depends on: #001

Rename status.md's parent (a branch name) to parent_branch, with a legacy fallback in the reader, and add parent_thread: the name of the spawning session, passed to millpy-spawn via --parent.

## **#003:** Ask the parent session when stuck (parent_thread)
[parent-thread-escalation](proposal-parent-thread-escalation.md) [done]
Depends on: #002

A task's skills send blockers and questions to the session named in status.md parent_thread via SendMessage, falling back to asking the user when it is unset; needs a wait mechanism and an autonomous-run timeout.

## **#004:** Unify ask-parent into ask-thread: ask any named session, default parent
[ask-thread-skill](proposal-ask-thread-skill.md) [done]
Depends on: #003

Rename ask-parent to ask-thread and make it usable directly as /ask-thread [thread-name] (free-text questions in batches, default target status.md parent_thread); the reply is one message back with an optional file attachment (message carries the path), while the automatic pre-halt use keeps retry/approve/halt; one skill, one shared send/wait/timeout mechanism.

## **#005:** mill-go-base: take the subagent report from the SubagentHandback message
[subagent-handback-report](proposal-subagent-handback-report.md) [done]
Depends on: #004

Agent-mode dispatch reads the implementer/reviewer report from the task-notification payload, but the harness delivers it as a separate SubagentHandback message and the notification result is empty. Document the hand-back message as the report source, define the order of the two events, and stop waiting for a notification that adds nothing.

## **#008:** Post-merge teardown: keep PR notes, remove checkpoint branches
[merge-teardown-hygiene](proposal-merge-teardown-hygiene.md) [done]

mill-finalize's pre-merge cleanup deletes _mill/pr-notes.md before git-pr builds the PR body, and mill-checkpoint-<branch> branches created by mill-merge-in are never removed.
