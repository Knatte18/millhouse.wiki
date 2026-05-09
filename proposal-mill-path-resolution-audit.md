# mill-path-resolution-audit

```yaml
slug: mill-path-resolution-audit
layer: B
issues_consolidated: [#205, #207]
recommendation: Option B (hub-aware path resolution + audit across all three modes)
```

External-user bug report below kicked off this task. Resolution design (chosen Option B, expanded to all three orthogonal modes) follows in the **Resolution: three-mode path centralization** section at the bottom.

## Original bug report (external user)

### Symptom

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

### Root cause hypothesis

Two possibilities, not yet pinned down:

1. `mill-claim` is intentionally hub-in-place (only updates branch + active.slug.md, never spawns a worktree), and the review scripts assume a worktree always exists. Path resolution in `_paths.resolve_active_worktree(container, slug)` is hardcoded to `<container>/<slug>/`, which doesn't account for "the hub itself is on the task branch" mode.
2. `mill-claim` is supposed to call into the same worktree-creation logic as `mill-spawn`, but that step was omitted or guarded by a condition that triggers in this environment (e.g. branch already exists, so the spawn-or-checkout-existing branch path was taken without creating the worktree).

Either way the user-visible effect is the same: review phases blow up because they assume worktree-on-disk and there isn't one.

### What needs to happen

#### Option A — Fix mill-claim to create the worktree

If the intent is that every active slug has its own sibling worktree, `mill-claim` should create the worktree for an unclaimed slug before checking out the branch. This is the more invasive fix but maintains the invariant that review/code-review/etc. scripts can rely on `<container>/<slug>/` existing.

#### Option B — Make path resolution hub-aware

If hub-in-place claim is supported by design, `_paths.resolve_active_worktree` should fall back to "hub is on this branch" detection: read `.millhouse/active.slug.md` from the hub, check `git branch --show-current` matches, and use the hub root as the active worktree path. Less invasive, but requires every script that resolves active worktree to handle this case consistently.

#### Option C — Hard error on mill-claim if worktree is missing

Cheapest: have `mill-claim` refuse to run if there is no `<container>/<slug>/` worktree, and tell the user to run `mill-spawn` first. Fixes the "silent partial success" problem at the cost of usability.

### Reproduction

1. Fresh clone of any mill-managed repo.
2. Add a task to wiki `Home.md` (e.g. via `mill-add some-slug`).
3. From the hub clone, run `mill-claim some-slug`.
4. Observe `git worktree list` — only the hub.
5. Run `/mill-start`. Discussion phase succeeds and commits `task/discussion.md` on the task branch in the hub.
6. Discussion Review phase fires `millpy-review-discussion.py`, which fails with `ActiveWorktreeNotFound`.

### Workaround

Manually run `mill-spawn <slug>` after `mill-claim`, then redo the work in the spawned worktree. Loses any in-progress hub edits unless they were committed first.

### Related

- `_paths.resolve_active_worktree` — raises `ActiveWorktreeNotFound`.
- `_review_common.resolve_path` — calls into the above.
- `<container>/<repo>/.scratch/bg-20260508-121834-review-discussion-r1.log` on the reproducing run — full stack trace.

---

## Resolution: three-mode path centralization

The original bug report identifies one mode (in-place hub) where path resolution breaks. Investigation during 2026-05-08 revealed mill actually supports three orthogonal modes that are scattered across hardcoded paths today:

| Mode | Worktree root | Hub dir |
|---|---|---|
| 1. Worktree (default) | `<container>/wts/<slug>/` | same |
| 1 + sub-dir hub | `<container>/wts/<slug>/` | `<wt>/<hub_relative_path>/` |
| 2. In-place | `<git_root>/` | same |
| 2 + sub-dir hub | `<git_root>/` | `<root>/<hub_relative_path>/` |

Hardcoded `container / "wts" / slug` only handles row 1. The other three break silently when triggered — that's what the external user hit.

### Two centralized helpers

```python
def resolve_active_worktree(container, slug, *, cfg) -> Path:
    """Top-level git checkout (for git-ops, branch ops)."""
    if _inplace.is_inplace(...): return git_root
    return container / "wts" / slug

def resolve_active_hub(container, slug, *, cfg) -> Path:
    """Where .millhouse/ lives (for reading task/_mill state)."""
    wt = resolve_active_worktree(container, slug, cfg=cfg)
    return resolve_hub_relative_path(wt, cfg.get("hub_relative_path", "."))
```

Callers that do git-ops use `resolve_active_worktree`. Callers that read state files use `resolve_active_hub`. No caller needs to know which mode it's in.

### Scope

- Implement both helpers in `_paths.py`. `resolve_active_worktree` already exists; refactor to use `_inplace.is_inplace`. `resolve_active_hub` is new.
- Audit every script for hardcoded `container / "wts" / slug` or `container / slug` and replace with helper calls. At minimum: all `millpy-review-*.py`, `millpy-implement*.py`, `millpy-merge*.py`, `millpy-cleanup.py`, `millpy-spawn.py`, `millpy-claim.py`. `_review_common.resolve_path` is one of the broken sites in the reported repro.
- Add unit tests covering all four scenarios per helper (mode 1, 1+sub-dir, 2, 2+sub-dir).
- Update CLAUDE.md path-invariants to mandate both helpers; ban hardcoded path constructions.
- Document the three modes explicitly in `mill-claim/SKILL.md` (currently confused with mill-spawn).

### Consolidated GitHub issues

- **#205** — `millpy-review-code.py` crashes on hub_relative_path setups (canonical reproduction of the underlying bug for mode 1+sub-dir-hub).
- **#207** — `millpy-abandon.py` hardcodes `wiki/active/<slug>/status.md`. After the audit lands, the helper resolves to `task/status.md` (or `_mill/status.md` post-task-33) on the active worktree across all three modes.
