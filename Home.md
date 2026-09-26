# Tasks

# Layer A

## **#004:** Skill: ask another thread for help (default parent_thread) [A]
[ask-thread-skill](proposal-ask-thread-skill.md)
Depends on: #003

An on-demand skill, /ask-thread [thread-name], that makes the session send its questions (any question, free-text) to another named session (default: status.md parent_thread) in batches with recommendations, and follow the free-text answers; reuses the ask-parent machinery in an open mode; falls back to asking the user.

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
