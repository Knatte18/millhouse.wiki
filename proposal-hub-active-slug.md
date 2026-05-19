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

2. **`find_active_slug` in `_review_common.py`**: change detection order.
   **Primary**: glob `_mill/*.active` in the project root. If exactly one
   match, extract slug from filename and return it. If multiple, error loudly.
   **Fallback** (file absent): existing branch-name detection via
   `_marker.slug_from_branch` — unchanged, used when running from a task
   worktree or before mill-spawn has created the indicator.

3. **mill-cleanup / mill-merge**: delete `_mill/<slug>.active` from the hub
   as part of the cleanup commit or post-merge step. This is the critical
   invariant — stale indicator files cause wrong-slug reads.

## Design notes

- File is empty; the slug is in the filename. No parsing needed.
- `_mill/` already gitignored — no `.gitignore` changes.
- `.active` file is the primary source — always written by mill-spawn/mill-claim,
  so in normal operation it is always present.
- Multiple `.active` files = error state (two tasks claimed at once). Error loudly.
- File absent = fall back to branch detection (task worktree, or pre-spawn state).
- The `--slug` override added in 9958c13 remains as an explicit escape hatch.

## Open questions

- Should mill-spawn write the file before or after the first `git push`?
  (Before is safer — if push fails the file is still there to clean up.)
- Does mill-cleanup need to handle the file being absent (graceful no-op)?
