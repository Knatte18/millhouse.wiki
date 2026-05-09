# drop-active-marker

```yaml
slug: drop-active-marker
layer: B
depends_on: [35 (mill-path-resolution-audit)]
```

Drop `.millhouse/active.slug.md` as the authoritative "this is a mill-managed worktree" signal. Replace with: branch name + Home.md lookup. Removes a maintenance burden (the file we just hit when spawn failed before write_active_marker was called) without losing necessary functionality.

## Why drop

The marker's contents are mostly redundant:

| Field | Derivable from |
|---|---|
| `slug` | `git branch --show-current` (strip branch_prefix) |
| `branch` | same |
| `task_title` | Home.md lookup on slug |
| `spawned_at` | `git log` of initial commit |

The only non-derivable bit is the marker's **existence** — but branch-name-matches-Home.md-slug is a near-equivalent signal. Risk of false positive (manually-created branch happens to match a slug) is negligible — requires deliberate effort.

## Cascade

Replace marker reads in:

- `_inplace.is_inplace(...)` — current: checks active.slug.md exists. New: `git branch --show-current` matches a slug in Home.md.
- `_spawn_core.discover_active_worktrees(...)` — current: scans `wts/` for subdirs with active.slug.md. New: scans `wts/`, runs `git -C <dir> branch --show-current` per dir, looks up slug in Home.md.

Drop marker writes in:

- `mill-spawn` (`_spawn_core.write_active_marker`)
- `mill-claim` (same helper)

Drop marker reads/cleanup in:

- `mill-merge` teardown
- `mill-cleanup` orphan scan
- `mill-abandon` (#207-fix lands as part of task 35; this task removes the marker handling entirely)

Delete the helper itself: `_spawn_core.write_active_marker` and `_active.read_all` if no remaining call sites.

## Out of scope

- Adding a new sentinel file in place of the marker (not needed — branch+Home.md is sufficient).
- Renaming the marker (we're removing it).
