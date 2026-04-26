# Batch: merge-abandon-inplace

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: merge-abandon-inplace
cards: 2
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [mill-claim-multiselect]
```

## Batch Scope

Adds in-place support to `mill-merge` and `mill-abandon`. After this batch, when a task was claimed via `mill-claim` (no separate worktree dir at `<container>/worktrees/<slug>/`), the merge / abandon flows skip `git worktree remove` and use `git branch -d` / `git branch -D` after squash-merging back to parent.

External interface: none — these are end-of-task orchestration scripts/skills; downstream batches do not consume them.

Batch-local decisions:

- `mill-merge` is implemented as a SKILL.md (no Python entrypoint today). The detection logic lives in instructions; the skill instructs the assistant to call a small Python helper `_inplace.is_inplace(active_data, git_root, cfg) -> bool` that does the override-aware worktree-dir check.
- `mill-abandon.py` IS a Python script — extend its main flow.
- Stale-worktree edge case: if `_active.read_all` says branch matches cwd AND `<container>/worktrees/<slug>/` ALSO exists (someone left a stale dir behind), prompt the user via numbered list: `1) Treat as in-place (skip worktree remove)  2) Treat as worktree (run git worktree remove)  3) Abort`. Default option 3.

## Cards

### Card 14: mill-merge in-place support

- **Reads:** `plugins/mill/skills/mill-merge/SKILL.md` (full), `plugins/mill/skills/mill-merge-in/SKILL.md` (sister skill — note any shared structure), `plugins/mill/scripts/_active.py`, `plugins/mill/scripts/_spawn_core.py` (Card 10's `detect_inplace`), `plugins/mill/scripts/_paths.py`, `plugins/mill/scripts/_subprocess_util.py`. Also: `plugins/mill/scripts/mill-spawn.py:224-236` for the worktrees-dir resolution logic (`_resolve_worktrees_dir`) — the in-place detector must mirror this.
- **Modifies:** `plugins/mill/skills/mill-merge/SKILL.md`.
- **Creates:** `plugins/mill/scripts/_inplace.py`, `plugins/mill/unit_tests/test-inplace.py`, `plugins/mill/unit_tests/test-mill-merge-inplace.py` (smoke for the helper).
- **Requirements:**
  1. New helper `plugins/mill/scripts/_inplace.py`:
     - `is_inplace(active_data: dict, git_root: Path, cfg: dict) -> bool` — reuses `_spawn_core.detect_inplace` IF the cfg has no override, otherwise resolves the worktrees-dir via the same path that `mill-spawn._resolve_worktrees_dir` uses. Returns True only when branch matches cwd AND no directory exists at `<resolved-worktrees-dir>/<slug>/`.
     - `prompt_stale_worktree(slug: str, worktree_path: Path) -> str` — numbered prompt returning `"inplace"`, `"worktree"`, or `"abort"`.
  2. Update `plugins/mill/skills/mill-merge/SKILL.md` (read its current shape first):
     - Add a new step early in the flow (after wiki sync, before worktree remove): "Resolve in-place mode" — instructs the assistant to load `_active.read_all(.millhouse)` and call `_inplace.is_inplace`. If True, set `mode = "inplace"`; if False, `mode = "worktree"`. If both branch matches AND worktree dir exists, call `_inplace.prompt_stale_worktree` and follow the user's choice.
     - In the merge step itself, if `mode == "inplace"`:
       - Skip `git worktree remove`.
       - From cwd: `git checkout <parent_branch>`; squash-merge `<task_branch>` into `<parent_branch>` per the existing skill's commit-message rules; `git branch -d <task_branch>`. (Force `-D` only if the user opted via an explicit subsequent prompt — leave that decision to the existing skill; this card only adds the in-place branch.)
       - After branch deletion: remove `.active` junction in `git_root / ".millhouse"` via `_junction.remove`.
       - Move `wiki/active/<slug>/` → `wiki/archive/<slug>/` per existing skill rules (unchanged).
     - Document the proposal-spawn-inplace.md cleanup: "If `wiki/proposal-spawn-inplace.md` exists, drop it as part of the squash-merge — it is superseded by the discussion that produced this task." (One-shot side effect specific to the mill-polish merge.)
  3. Tests in `test-inplace.py`:
     - `is_inplace` returns True when branch matches and worktrees-dir override absent and dir absent.
     - Returns False when branch differs.
     - Returns False when worktree dir exists (default location).
     - Returns False when worktree dir exists (overridden location). Pass a fake cfg with `spawn.worktrees_dir: <CONTAINER_PATH>/custom/`.
     - `prompt_stale_worktree` with mocked `input("1")` returns `"inplace"`.
  4. Smoke test `test-mill-merge-inplace.py`: imports `_inplace`, asserts public surface (functions exist with expected signatures). The actual merge SKILL.md flow is exercised manually, not in CI.
- **Commit:** `feat(mill-merge): in-place mode detection and merge path`

### Card 15: mill-abandon in-place support

- **Reads:** `plugins/mill/scripts/mill-abandon.py` (full), `plugins/mill/scripts/_inplace.py` (Card 14), `plugins/mill/scripts/_active.py`, `plugins/mill/scripts/_junction.py`, `plugins/mill/scripts/_subprocess_util.py`.
- **Modifies:** `plugins/mill/scripts/mill-abandon.py`, `plugins/mill/unit_tests/test-abandon.py`.
- **Creates:** none.
- **Requirements:**
  1. Read `mill-abandon.py`'s current main flow. Identify where the worktree removal happens.
  2. Before the worktree-remove step, add the in-place check: `inplace = _inplace.is_inplace(active_data, git_root, cfg)`.
  3. If `inplace`:
     - Skip `git worktree remove`.
     - `git -C <git_root> checkout <parent_branch>` (parent comes from `_active.read_all` or status.md — pick whichever the existing flow uses; document the choice).
     - `git -C <git_root> branch -D <task_branch>` (force, since abandoned work need not be merged).
     - Remove `.active` junction in `git_root / ".millhouse"`.
     - Remove `<wiki>/active/<slug>/` (existing flow already handles this; only the worktree side needs in-place branching).
     - Remove `<git_root>/.millhouse/active.slug.md` (canonical marker).
  4. If `not inplace`: existing flow unchanged.
  5. Stale-worktree-dir-with-matching-branch edge: same prompt as Card 14 via `_inplace.prompt_stale_worktree`. Honour the choice.
  6. Tests in `test-abandon.py`: extend with two new cases. Use the existing tempdir fixture pattern.
     - In-place abandon: branch matches cwd, no worktree dir → asserts no `git worktree remove` call (mock `_subprocess_util.run` and inspect args), `git branch -D` called, `.active` junction removed, `active.slug.md` deleted.
     - Stale-worktree-dir abandon: pre-create the worktree dir; mock `input` to return `1` (inplace); assert in-place flow taken.
- **Commit:** `feat(mill-abandon): in-place mode support`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-inplace.py`, `test-abandon.py`, `test-mill-merge-inplace.py`. The mill-merge SKILL.md change is exercised manually when the user runs `/mill-merge` at end of mill-polish.

Manual smoke at end of task: when this whole task finishes, the user runs `/mill-merge` from this hub. The skill detects in-place (`<container>/worktrees/mill-polish/` does not exist), squash-merges `small_enchancements` into `main`, deletes the branch, removes the `.active` junction, archives the wiki state, and drops `wiki/proposal-spawn-inplace.md`.
