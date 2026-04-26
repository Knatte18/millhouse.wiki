# Review: mill v2 housekeeping: fix, cleanup, and convenience — 08-v1-entrypoints

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 08-v1-entrypoints
date: 2026-04-26
```

## Findings

### [BLOCKING] Overview dependency graph omits repo-shortname-vscode-title
**Step:** Batch header / `00-overview.md` batch index
**Issue:** `00-overview.md` declares `v1-entrypoints` as `depends-on: [helper-modules]`; the batch file's own header correctly says `depends-on: [helper-modules, repo-shortname-vscode-title]`. The overview drives `mill-go` execution order; the omission allows Batch 08 to be scheduled before Batch 06 is complete, causing `_paths.resolve_short_name` (used in Cards 21 and 24) to be missing at runtime.
**Fix:** Add `repo-shortname-vscode-title` to the `v1-entrypoints` entry in `00-overview.md`'s batch index.

### [NIT] `pick_worktree_color` ownership left ambiguous for Card 24
**Step:** Card 24 Requirements §2
**Issue:** "auto-rotation via `mill-spawn.pick_worktree_color` / equivalent" leaves the implementer free to import from an entrypoint file; the palette constant is being moved to `_spawn_core.py` in Card 21 but the rotation function is not explicitly moved.
**Fix:** State explicitly that `pick_worktree_color` must also move to `_spawn_core.py` in Card 21 so Card 24 can import it from there without any cross-entrypoint dependency.

### [NIT] List vs. dict palette shapes unreconciled
**Step:** Card 21 Requirements §1–2
**Issue:** `mill-spawn.py` uses `_WORKTREE_COLOR_PALETTE` (a `list`) for rotation; Card 21 adds `WORKTREE_COLOR_NAME_TO_HEX` (a `dict`) in `_spawn_core.py` without specifying how the list-based `pick_worktree_color` logic derives or coexists with the dict.
**Fix:** Clarify in Req §1 whether `_WORKTREE_COLOR_PALETTE` is derived from the dict (e.g. `list(WORKTREE_COLOR_NAME_TO_HEX.values())`), or kept as a separate constant, so the implementer doesn't produce two independent sources of truth.

## Verdict

REQUEST_CHANGES
One BLOCKING dependency-graph omission in the overview that would break `mill-go` scheduling.