# Hub active-slug indicator file — background

## Why

Review scripts (`millpy-review-{discussion,plan,code}.py`) detect the active
task by reading the git branch name via `_marker.slug_from_branch`. This only
works when running from a task worktree on branch `hanf/<slug>`. From the hub
(main branch) you must pass `--slug` explicitly.

A hub-side indicator file lets scripts auto-detect the active slug without a
flag, and matches how mill-go invokes them without knowing its own branch.

## What needs to happen

1. **mill-claim / mill-spawn**: after worktree setup, write an empty file
   `_mill/<slug>.active` in the **hub** worktree (not the task worktree).
   `_mill/` is gitignored local state — no commit needed.

2. **`find_active_slug` in `_review_common.py`**: extend the fallback chain.
   After branch detection fails (or before it runs from hub), glob
   `_mill/*.active` in the project root. If exactly one match, extract slug
   from filename. If zero or multiple, fall through / error with a clear message.

3. **mill-cleanup / mill-merge**: delete `_mill/<slug>.active` from the hub
   as part of the cleanup commit or post-merge step. This is the critical
   invariant — stale indicator files cause wrong-slug reads.

## Design notes

- File is empty; the slug is in the filename. No parsing needed.
- `_mill/` already gitignored — no `.gitignore` changes.
- Multiple `.active` files would indicate a merge conflict / error state.
  The resolver should error loudly rather than guess.
- The `--slug` override added in 9958c13 remains as an escape hatch.

## Open questions

- Should mill-spawn write the file before or after the first `git push`?
  (Before is safer — if push fails the file is still there to clean up.)
- Does mill-cleanup need to handle the file being absent (graceful no-op)?
