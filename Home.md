# Tasks

# Done

## **#002:** status.md: rename parent to parent_branch, add parent_thread
[status-parent-fields](proposal-status-parent-fields.md) [done]
Depends on: #???: session-name-short-prefix (missing)

Rename status.md's parent (a branch name) to parent_branch, with a legacy fallback in the reader, and add parent_thread: the name of the spawning session, passed to millpy-spawn via --parent.

## **#003:** Ask the parent session when stuck (parent_thread)
[parent-thread-escalation](proposal-parent-thread-escalation.md) [done]
Depends on: #002

A task's skills send blockers and questions to the session named in status.md parent_thread via SendMessage, falling back to asking the user when it is unset; needs a wait mechanism and an autonomous-run timeout.

## **#007:** plan validator and wiki-guard hook false positives
[tooling-false-positives](proposal-tooling-false-positives.md) [done]

_plan_validate context-completeness resolves BCL types and qualified Type.Member symbols to wrong repo files (framework types must never resolve to repo files, Type.Member resolves via Type, members the card's own Edits: file declares count as covered); the PreToolUse Bash hook that guards the wiki matches the .wiki substring anywhere in the command, including quoted text and heredocs, and should block only commands that actually read or write the wiki clone.
