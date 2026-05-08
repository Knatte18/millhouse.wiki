# mill-claim creates no worktree, breaks review path resolution — background

## Symptom

After `/mill-claim <slug>` on a hub clone with no pre-existing sibling worktree for the slug, the hub itself is checked out to the task branch and `.millhouse/active.slug.md` is written. However, no worktree directory at `<container>/<slug>/` is created. Subsequent `/mill-start` invocation runs through Phase: Color → Select → Active → Explore → Discuss → Discussion File without complaint (those phases work in the hub fine), then fails on Phase: Discussion Review when it tries to background `millpy-review-discussion.py`:

```
_paths.ActiveWorktreeNotFound: No worktree directory at
<container>/<slug> for slug '<slug>'
```

Reproduced on `mill@2.0.0` plugin cache, NORCE-DrillingAndWells repo, slug `backward-temp-energy-conservation`. `git worktree list` after mill-claim shows only the hub:

```
C:/Code/NORCE-DrillingAndWells/Models/wts/Models <sha> [backward-temp-energy-conservation]
```

No `wts/<slug>/` sibling created.

## Root cause hypothesis

Two possibilities, not yet pinned down:

1. `mill-claim` is intentionally hub-in-place (only updates branch + active.slug.md, never spawns a worktree), and the review scripts assume a worktree always exists. Path resolution in `_paths.resolve_active_worktree(container, slug)` is hardcoded to `<container>/<slug>/`, which doesn't account for "the hub itself is on the task branch" mode.
2. `mill-claim` is supposed to call into the same worktree-creation logic as `mill-spawn`, but that step was omitted or guarded by a condition that triggers in this environment (e.g. branch already exists, so the spawn-or-checkout-existing branch path was taken without creating the worktree).

Either way the user-visible effect is the same: review phases blow up because they assume worktree-on-disk and there isn't one.

## What needs to happen

### Option A — Fix mill-claim to create the worktree

If the intent is that every active slug has its own sibling worktree, `mill-claim` should create the worktree for an unclaimed slug before checking out the branch. This is the more invasive fix but maintains the invariant that review/code-review/etc. scripts can rely on `<container>/<slug>/` existing.

### Option B — Make path resolution hub-aware

If hub-in-place claim is supported by design, `_paths.resolve_active_worktree` should fall back to "hub is on this branch" detection: read `.millhouse/active.slug.md` from the hub, check `git branch --show-current` matches, and use the hub root as the active worktree path. Less invasive, but requires every script that resolves active worktree to handle this case consistently.

### Option C — Hard error on mill-claim if worktree is missing

Cheapest: have `mill-claim` refuse to run if there is no `<container>/<slug>/` worktree, and tell the user to run `mill-spawn` first. Fixes the "silent partial success" problem at the cost of usability.

## Reproduction

1. Fresh clone of any mill-managed repo.
2. Add a task to wiki `Home.md` (e.g. via `mill-add some-slug`).
3. From the hub clone, run `mill-claim some-slug`.
4. Observe `git worktree list` — only the hub.
5. Run `/mill-start`. Discussion phase succeeds and commits `task/discussion.md` on the task branch in the hub.
6. Discussion Review phase fires `millpy-review-discussion.py`, which fails with `ActiveWorktreeNotFound`.

## Workaround

Manually run `mill-spawn <slug>` after `mill-claim`, then redo the work in the spawned worktree. Loses any in-progress hub edits unless they were committed first.

## Related

- `c:\Users\hanf\.claude\plugins\cache\millhouse\mill\2.0.0\scripts\_paths.py:283` — `resolve_active_worktree`, raises `ActiveWorktreeNotFound`.
- `c:\Users\hanf\.claude\plugins\cache\millhouse\mill\2.0.0\scripts\_review_common.py:182` — `resolve_path`, calls into the above.
- `c:\Code\NORCE-DrillingAndWells\Models\wts\Models\.scratch\bg-20260508-121834-review-discussion-r1.log` — full stack trace of the failure on the reproducing run.
