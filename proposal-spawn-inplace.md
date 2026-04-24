## Why

Most of the time Henrik works in the hub directly, one task at a time. A worktree is overhead: new VS Code window, new Claude session, neither needed. Henrik has been doing `git checkout -b <branch>` manually for the last few days; mill-spawn should support this flow too.

## Shape (rough)

- Either extend `mill-spawn` with a `--inplace` / `--no-worktree` flag, or add a sibling script (`mill-claim`?). Bikeshed later.
- Same picker logic as `mill-spawn`.
- Same wiki-side flow: wiki lock → Home.md marker → sidebar regen → commit+push.
- Branch creation: `git checkout -b <branch>` in the current folder. No `git worktree add`.
- `active.slug.md` lands in the current folder's `.millhouse/` (the hub's, in the typical case).
- Initial `wiki/active/<slug>/status.md` (phase=discussing) — same as mill-spawn.
- Skip the worktree-specific bits: no `.vscode/settings.json` colour bump, no new junction set.

## Open questions

- Flag vs new script? (`mill-spawn --inplace` is one entrypoint; `mill-claim` is clearer intent.)
- What if the current folder has uncommitted changes — refuse, stash, or proceed?
- Does mill-merge need a branch for in-place tasks (no worktree to remove, just delete branch after squash-merge)?
- Same for mill-abandon.
