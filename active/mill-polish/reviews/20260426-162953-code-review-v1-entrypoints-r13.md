# Review: mill v2 housekeeping: fix, cleanup, and convenience — v1-entrypoints

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: v1-entrypoints
date: 2026-04-26
```

## Findings

### [BLOCKING] `_cmd_create` always fails: `-b` on existing branch
**Location:** `plugins/mill/scripts/mill-worktree.py:_cmd_create` (~line 107, `_worktree.create` call)
**Issue:** `_cmd_create` pre-creates the branch with `git branch <name>` (when absent) and then immediately calls `_worktree.create(args.branch, worktree_path, cwd=git_root)`, which issues `git worktree add -b <branch> <target>`. The `-b` flag demands a non-existing branch name, so the call fails regardless of the code path: if the branch was absent, `_cmd_create` just created it; if it was already present, `-b` also fails. The plan explicitly requires `git worktree add <path> <branch>` (no `-b`) here. The test does not catch this because it mocks `_worktree.create` to a no-op.
**Fix:** In `_cmd_create`, replace the `_worktree.create(...)` call with a direct `_subprocess_util.run(["git", "-C", str(git_root), "worktree", "add", str(worktree_path), args.branch])` call (and handle non-zero return code analogously to the existing `WorktreeError` block).

## NITs

### [NIT] `_load_config`/`_deep_merge` duplicated across four new entrypoints
**Location:** `mill-color.py`, `mill-terminal.py`, `mill-vscode.py`, `mill-worktree.py` (each file, near top)
**Issue:** All four new files contain identical `_load_config` and `_deep_merge` implementations, consistent with `mill-spawn.py`'s pattern but still verbatim quadruplication within this batch.
**Fix:** Extract to a `_config.py` flat helper, or accept the duplication as intentional for the flat layout — record the gap in a follow-up task if accepted.

### [NIT] `import _subprocess_util` buried inside `_cmd_create`
**Location:** `plugins/mill/scripts/mill-worktree.py:_cmd_create` (first line of function body)
**Issue:** Every other helper used by `mill-worktree.py` is imported at module level; `_subprocess_util` is imported locally inside `_cmd_create`, breaking the visual contract established by the surrounding code.
**Fix:** Move `import _subprocess_util` to the module-level import block alongside the other helpers.

## Verdict

REQUEST_CHANGES
One blocking runtime bug: `_cmd_create` calls `git worktree add -b` on a branch that always already exists.