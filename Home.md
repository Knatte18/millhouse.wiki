# Tasks

# Layer A

## **#001:** Prefix session names with repo short name; add mh:orch session [A]
[session-name-short-prefix](proposal-session-name-short-prefix.md) [ready-to-merge]

Session names are machine-global, so worktree sessions <slug>:<phase> can collide across repos. Name them <short_name>:<slug>:<phase> (lower-cased at assembly, config short_name unchanged), add an orch session to the hub tasks (<short_name>:orch), and make sure every repo has an explicit repo.short_name.

# Layer B

## **#002:** status.md: rename parent to parent_branch, add parent_thread [B]
[status-parent-fields](proposal-status-parent-fields.md)
Depends on: #001

Rename status.md's parent (a branch name) to parent_branch, with a legacy fallback in the reader, and add parent_thread: the name of the spawning session, passed to millpy-spawn via --parent.

# Layer C

## **#003:** Ask the parent session when stuck (parent_thread) [C]
[parent-thread-escalation](proposal-parent-thread-escalation.md)
Depends on: #002

A task's skills send blockers and questions to the session named in status.md parent_thread via SendMessage, falling back to asking the user when it is unset; needs a wait mechanism and an autonomous-run timeout.

# Done

## **#000:** Remove batch review (plan-review.batch / code-review.batch)
[remove-batch-review](proposal-remove-batch-review.md) [done]

Per-batch plan and code review were disabled almost immediately because they were too expensive, and are never used. Remove them permanently from code, config, templates, skills and tests; the holistic reviews stay.
