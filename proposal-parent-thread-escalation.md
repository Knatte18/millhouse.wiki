Let a skill that runs a task ask its parent session for help when it is stuck or has a question, instead of always going to the user.

## Behaviour

- A skill that runs a task (`mill-start`, `mill-plan`, `mill-go`, `mill-quick`) reads `parent_thread` from `status.md` (added by `status-parent-fields`) and sends its question there with `SendMessage`.
- When `parent_thread` is not set (for example the orchestrator itself, or a worktree spawned without `--parent`), the skill asks the user directly, exactly as today.
- Only real blockers and genuine questions go to the parent, not routine choices, so the orchestrator context is not flooded.

## Open points to settle in discussion

- The child must wait for the reply (Monitor, or a message that wakes it). It is unverified whether a message wakes an idle parent session.
- Autonomous runs (`mill-go` with no human) need a timeout with a fallback to today's "stuck" halt, in line with "autonomous means no menu".
- What happens when `parent_thread` names a session that no longer exists (renamed or restarted): fall back to asking the user.
- Which existing stuck-escalation points in `mill-go-base`, `mill-plan` and `mill-start` are converted, and which stay user-only.

## Depends on

`status-parent-fields` (the field) and, through it, `session-name-short-prefix` (the names).
