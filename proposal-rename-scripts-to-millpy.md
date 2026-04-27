# Rename mill-* scripts to millpy-* — background

## Why

Both Python scripts and skills share the `mill-*` prefix. Examples of the confusion:

- User says "kall mill-merge" → CC reflexively looks for `mill-merge.py` (does not exist — it is a skill)
- User says "kall mill-add" → CC could mean either the SKILL or the SCRIPT (both exist with same name)
- New contributors cannot tell at a glance which mill commands are CLI scripts vs orchestration skills

This is a recurring issue — see `feedback_skill_first_not_script.md` in the user's memory store. The user flagged it multiple times in the 2026-04-27 session alone, leading to the saved feedback memory.

## Proposal

Rename every executable Python script in `plugins/mill/scripts/` from `mill-X.py` to `millpy-X.py`. Helper modules (`_*.py`) keep their underscore-prefix convention. Skills keep `mill-X` (since they are user-facing, not file-suffixed).

After rename:

- `python .millhouse/millpy-vscode.py` — clearly a script
- `/mill-merge` — clearly a skill
- No ambiguity in conversation

## Scope

### Files to rename in `plugins/mill/scripts/`

17 scripts as of 2026-04-27:

- `mill-abandon.py`, `mill-add.py`, `mill-claim.py`, `mill-cleanup.py`, `mill-color.py`, `mill-fetch-issues.py`, `mill-inspect.py`, `mill-list.py`, `mill-review-code.py`, `mill-review-discussion.py`, `mill-review-plan.py`, `mill-skills-index.py`, `mill-spawn.py`, `mill-status.py`, `mill-terminal.py`, `mill-vscode.py`, `mill-worktree.py`

### Files to update

- All SKILL.md files that reference `plugins/mill/scripts/mill-X.py` — search-and-replace to `millpy-X.py`
- `_shortcuts.py` — update `SHORTCUT_SCRIPTS` constant (currently lists "mill-X" → should become "millpy-X")
- `_shortcuts.py` template-path resolution if it derives from script name
- `templates/shortcut-wrapper.py` — adjust for new naming
- `mill-add` SKILL.md examples (uses `python plugins/mill/scripts/mill-add.py`)
- `mill-setup` SKILL.md (any direct script invocations)
- `update-plugins.ps1` — likely no change (operates on plugin directories, not script names)
- README, CLAUDE.md, and any docs that reference scripts by name

### Files to regenerate after rename

- `.millhouse/*.py` shortcut wrappers — Phase 4.7 of `mill-setup` will re-create them with new names. Re-run `/mill-setup` post-merge in every clone.

### Existing tasks affected

None — all 14 backlog tasks reference behavior, not specific script names. But the implementer should grep proposal files for `mill-vscode.py`, `mill-X.py`, etc. that would become stale references.

## Open questions

1. Is `millpy-` the right prefix? Alternatives worth considering during implementation: `mill-cli-`, `m-`, `mill_` (underscore). `millpy-` was the user's suggestion and reads clearly.
2. Do we also rename existing helpers (`_active.py` etc.)? **No** — those are clearly module-prefixed already and not user-callable.
3. Backwards-compat: keep symlinks from `mill-X.py` → `millpy-X.py` for one release? Or hard rename? **Hard rename** is cleaner; mill-v2 is pre-1.0, no external consumers.

## Related

- Memory: `feedback_skill_first_not_script.md` (recurring CC mistake)
- Reported during this session 2026-04-27 after user repeated the correction
