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

- `mill-merge` is implemented as a SKILL.md (no Python entrypoint today). Detection logic lives in instructions; the skill instructs the assistant to call a Python helper `_inplace.is_inplace(active_data, git_root, cfg) -> bool` that does the override-aware worktree-dir check.
- `mill-abandon.py` IS a Python script — extend its main flow.
- `.active` junction is at the hub root (`git_root / ".active"`), NOT inside `.millhouse/`. Per `wiki/config.yaml`'s `junctions:` block.
- Stale-worktree edge case: if branch matches cwd AND `<container>/worktrees/<slug>/` exists, prompt user numbered: `1) Treat as in-place (skip worktree remove)  2) Treat as worktree (run git worktree remove)  3) Abort`. Default option 3.

## Cards

### Card 14: mill-merge in-place support

- **Reads:**
  - `plugins/mill/skills/mill-merge/SKILL.md`
  - `plugins/mill/skills/mill-merge-in/SKILL.md`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/scripts/mill-spawn.py`
- **Modifies:**
  - `plugins/mill/skills/mill-merge/SKILL.md`
- **Creates:**
  - `plugins/mill/scripts/_inplace.py`
  - `plugins/mill/unit_tests/test-inplace.py`
  - `plugins/mill/unit_tests/test-mill-merge-inplace.py`
- **Requirements:**
  1. New helper `_inplace.py`. Public surface: `is_inplace(active_data: dict, git_root: Path, cfg: dict) -> bool` — reuses `_spawn_core.detect_inplace` if cfg has no override, otherwise resolves the worktrees-dir via the same code path that `mill-spawn._resolve_worktrees_dir` uses. Returns True only when branch matches cwd AND no directory exists at `<resolved-worktrees-dir>/<slug>/`. `prompt_stale_worktree(slug: str, worktree_path: Path) -> str` — numbered prompt returning `"inplace"`, `"worktree"`, or `"abort"`.
  2. Update `mill-merge/SKILL.md`. Add a new step early in the flow (after wiki sync, before worktree remove): "Resolve in-place mode" — instructs the assistant to load `_active.read_all(.millhouse)` and call `_inplace.is_inplace`. If True, set `mode = "inplace"`; if False, `mode = "worktree"`. If branch matches AND worktree dir exists, call `_inplace.prompt_stale_worktree` and follow the user's choice. In the merge step itself, when `mode == "inplace"`: skip `git worktree remove`; from cwd `git checkout <parent_branch>`; squash-merge `<task_branch>` per existing skill's commit-message rules; `git branch -d <task_branch>`. After branch deletion: `_junction.remove(git_root / ".active")`. Move `wiki/active/<slug>/` → `wiki/archive/<slug>/` per existing skill rules. Document the proposal-spawn-inplace.md cleanup: "If `wiki/proposal-spawn-inplace.md` exists, drop it as part of the squash-merge — it is superseded by the discussion that produced this task." (One-shot side effect specific to the mill-polish merge.)
  3. Tests in `test-inplace.py`: `is_inplace` returns True when branch matches and worktrees-dir override absent and dir absent; False on branch mismatch; False when worktree dir exists (default location); False when worktree dir exists at overridden location. `prompt_stale_worktree` with mocked `input("1")` returns `"inplace"`.
  4. Smoke test `test-mill-merge-inplace.py`: imports `_inplace`, asserts public surface (functions exist with expected signatures). The actual merge SKILL.md flow is exercised manually.
- **Commit:** `feat(mill-merge): in-place mode detection and merge path`

### Card 15: mill-abandon in-place support

- **Reads:**
  - `plugins/mill/scripts/mill-abandon.py`
  - `plugins/mill/scripts/_inplace.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/scripts/_junction.py`
  - `plugins/mill/scripts/_subprocess_util.py`
- **Modifies:**
  - `plugins/mill/scripts/mill-abandon.py`
  - `plugins/mill/unit_tests/test-abandon.py`
- **Creates:** none
- **Requirements:**
  1. Read `mill-abandon.py`'s current main flow. Identify where the worktree removal happens.
  2. Before the worktree-remove step, add: `inplace = _inplace.is_inplace(active_data, git_root, cfg)`.
  3. If `inplace`: skip `git worktree remove`; `git -C <git_root> checkout <parent_branch>`; `git -C <git_root> branch -D <task_branch>`. Remove `.active` junction at `git_root / ".active"`. Remove `<wiki>/active/<slug>/` (existing flow). Remove `<git_root>/.millhouse/active.slug.md`.
  4. If `not inplace`: existing flow unchanged.
  5. Stale-worktree-dir-with-matching-branch edge: same prompt as Card 14 via `_inplace.prompt_stale_worktree`. Honour the choice.
  6. Tests in `test-abandon.py`: extend with two new cases. In-place abandon: branch matches cwd, no worktree dir → asserts no `git worktree remove` call (mock `_subprocess_util.run` and inspect args), `git branch -D` called, `.active` junction removed, `active.slug.md` deleted. Stale-worktree-dir abandon: pre-create the worktree dir; mock `input` to return `1` (inplace); assert in-place flow taken.
- **Commit:** `feat(mill-abandon): in-place mode support`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-inplace.py`, `test-abandon.py`, `test-mill-merge-inplace.py`. The mill-merge SKILL.md change is exercised manually when the user runs `/mill-merge` at end of mill-polish.

Manual smoke at end of task: when this whole task finishes, the user runs `/mill-merge` from this hub. The skill detects in-place (no worktrees dir for `mill-polish`), squash-merges `small_enchancements` into `main`, deletes the branch, removes the `.active` junction at hub root, archives the wiki state, and drops `wiki/proposal-spawn-inplace.md`.
