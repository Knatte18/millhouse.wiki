# mill-merge / fixer teardown recovery

## Why

`/mill-merge` is the most fragile point in the pipeline: a single halt mid-teardown leaves the task in a state where the next `/mill-go` crashes (status.md gone), and the fixer subprocess has historically been able to corrupt the task branch's git config and history. The skill is currently not safely re-runnable.

## What needs to happen

### Archive tag conflict (#356)

`/mill-merge` Step 6 (archive tag) halts when `archive/<slug>` exists from a prior aborted attempt. Either delete-and-recreate (if tag points at same SHA), force-update (if SHA is on the merge ancestor chain), or move-aside with a numeric suffix.

### `git merge --continue` editor hang (#357)

`mill-merge-in` Step 3 says "run `git merge --continue`" after conflict resolution. On default git config this opens an editor and hangs forever. Pass `GIT_EDITOR=true` (or `-m` with a synthesised message) so the merge commit is created non-interactively.

### Phase-gate crash when status.md absent (#358)

`mill-go` entry phase gate reads `_mill/status.md`. If `mill-merge` halts mid-teardown the cleanup commit has already removed status.md; the next `mill-go` invocation crashes with `FileNotFoundError`. Phase gate should detect missing status.md and route to a `merge-incomplete` recovery branch.

### Fixer GIT_DIR pollution (#367)

During wiki-tinydb holistic fix round 1, the fixer session encountered a test fixture and `cd`'d into it; the fixture's `GIT_DIR` polluted the environment and the next ~34 commits were authored against the task branch via the wrong git dir. Isolate fixer subprocess git env (explicit `GIT_DIR` + `GIT_WORK_TREE`, `cwd` lock).

### Local git config pollution (#368)

`millpy-fix.py` CLI state commit was authored as `test@test.com` because the fixer ran `git config user.email test@test.com` in the worktree. Save + restore `user.name`/`user.email` around fixer invocation, or use `-c` flags for the state commit instead of relying on local config.

## Done when

All 5 issues closed; `/mill-merge` is idempotent (re-running a halted attempt completes cleanly); fixer cannot mutate task-branch git state.

## Sources

- #356, #357, #358, #367, #368
