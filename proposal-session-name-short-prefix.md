Session names are machine-global addresses: `ListAgents` shows sessions from every repo (a `lyx:orch` session appeared next to the millhouse ones), and `SendMessage` addresses by name.
Today a worktree's `.vscode/tasks.json` names sessions `<slug>:<phase>` (no repo part), while the hub's tasks use `<short_name>:<phase>` (e.g. `MH:start`).
Two repos with the same slug would collide, and the two styles are inconsistent.

## Scope

- Worktree session names become `<short_name>:<slug>:<phase>` (e.g. `mh:remove-batch-review:plan`).
  Hub session names stay `<short_name>:<phase>`.
- Session names are always lower-case: lower-case the short name (`.lower()`) at the one place the session name is assembled, and leave `repo.short_name` in config untouched (it stays e.g. `MH` for the VS Code window title).
  Slugs and phases are already lower-case.
  This also avoids depending on whether name lookup in `SendMessage`/`ListAgents` is case-sensitive, which is unverified.
- Add an `orch` session to the hub's session tasks so the orchestrator is named `<short_name>:orch` (e.g. `mh:orch`), alongside start/plan/go/quick.
- `resolve_short_name` (`_paths.py`) already falls back to the first two letters of the repo name upper-cased.
  Make sure every repo ends up with an explicit `repo.short_name`: have `mill-setup` seed/prompt for it and warn when only the derived fallback is in use, since the fallback can be wrong (`lyx` -> `LY`).
- The short name is already used for the VS Code window title, so it is an established per-repo identity.

## Where

- `plugins/mill/scripts/_vscode_tasks.py` (`build_command`, `render_tasks`, `write_tasks`): the `name` argument and the `<slug>:<phase>` wording in the docstrings; add the `orch` phase and its keybinding wiring if one is wanted.
- `plugins/mill/scripts/millpy-spawn.py`: pass `<short>:<slug>` (short via `resolve_short_name`) instead of the bare slug when writing the worktree's tasks.json.
- `plugins/mill/scripts/millpy-session-tasks.py`, `_vscode_keybindings.py`, `plugins/mill/templates/vscode-tasks.json`, `mill-setup/SKILL.md` Phase 7b.
- Tests: `test-vscode-tasks.py`, `test-millpy-session-tasks.py`, `test-millpy-spawn.py`, `test-vscode-keybindings.py`.

## Care points

- `_validate_name` forbids `"`, backslash, `$` and backtick; the composite name must still pass it.
- Existing worktrees keep their old tasks.json until `/mill-session-tasks` is re-run there.
- Not part of this task: the `parent-thread` field in `status.md` and the ask-your-parent escalation.
  That builds on these names and is tracked separately.
