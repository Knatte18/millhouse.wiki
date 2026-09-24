Two changes to the fields that `millpy-spawn` seeds into every task's `_mill/status.md`.

## 1. Rename `parent` to `parent_branch`

Today `status.md` has `parent: main`, and that value is a branch name (`_spawn_core.capture_parent_branch`), read by `_status.read_parent_branch` so `mill-merge` knows where to merge back to.
Rename the key to `parent_branch:` (underscore, matching `task_description` and the existing `read_parent_branch`).
The reader must accept the legacy `parent:` key as a fallback so worktrees already in flight, and `mill-merge` on them, keep working.

## 2. New field `parent_thread`

`parent_thread:` is the name of the session that spawned the task (e.g. `mh:orch`).
`millpy-spawn` gets `--parent <name>` and writes it into the initial `status.md`; when omitted the field is not written.
Scripts cannot read their own session name, so the calling agent passes it in.
The parent is always the orchestrator for `start`, `plan` and `go`, not the previous phase's session.

## Where

`_status.py` (`render_initial`, `read_parent_branch`), `_spawn_core.py`, `_parent_branch.py`, `millpy-spawn.py`, the templates (`status-discussing.md`, `discussion.md`, `implementer-brief.md`), the skills that mention the field (`mill-merge`, `mill-merge-in`, `mill-finalize`, `mill-resume`, `mill-start`), and the tests that build or read `status.md` (`test-status.py`, `test-parent-branch.py`, `test-spawn-core.py`, `test-cleanup.py`, `test-abandon.py`, `test-millpy-implement.py` and others found by grep).

## Care points

- No behaviour change beyond the two fields: no skill asks its parent yet (see `parent-thread-escalation`).
- Decide whether the legacy `parent:` fallback is permanent or removed after a migration.
- `parent_thread` uses the session names from `session-name-short-prefix`, so it depends on that task.
