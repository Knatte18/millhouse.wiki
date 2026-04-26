# Batch: merge-abandon-inplace

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: merge-abandon-inplace
cards: 2
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [mill-claim-multiselect]
```

## Batch Scope

Adds in-place support to `mill-merge` and `mill-cleanup`. After this batch, when a task was claimed via `mill-claim` (no separate worktree dir at `<container>/worktrees/<slug>/`), the merge / cleanup flows skip `git worktree remove` and use `git branch -d` / `git branch -D` instead.

External interface: none — these are end-of-task orchestration scripts/skills; downstream batches do not consume them.

Batch-local decisions:

- `mill-merge` is implemented as a SKILL.md (no Python entrypoint today). Detection logic lives in instructions; the skill instructs the assistant to call a Python helper `_inplace.is_inplace(active_data, git_root, cfg) -> bool` that does the override-aware worktree-dir check.
- `mill-merge` Entry Step 1 currently halts when cwd matches the main worktree (the hub). For in-place tasks running from the hub, this guard fires before the new "Resolve in-place mode" step. Card 15 explicitly rewrites the guard so it skips the halt when an active slug is present and `is_inplace` returns True.
- `mill-cleanup.py` IS the Python script that actually removes worktrees and active dirs (NOT `mill-abandon.py` — that script only marks the task abandoned in status.md and pushes; cleanup is a separate sweep). Card 16 targets `mill-cleanup.py`. `mill-abandon.py` itself does not need changes — it works identically for in-place and worktree tasks because it only edits status.md.
- `.active` junction is at the hub root (`git_root / ".active"`), NOT inside `.millhouse/`. Per `wiki/config.yaml`'s `junctions:` block.
- Stale-worktree edge case: if branch matches cwd AND `<container>/worktrees/<slug>/` exists, prompt user numbered: `1) Treat as in-place (skip worktree remove)  2) Treat as worktree (run git worktree remove)  3) Abort`. Default option 3.

## Cards

### Card 15: mill-merge in-place support

- **Reads:**
  - `plugins/mill/skills/mill-merge/SKILL.md`
  - `plugins/mill/skills/mill-merge-in/SKILL.md`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/scripts/_junction.py`
  - `plugins/mill/scripts/mill-spawn.py`
- **Modifies:**
  - `plugins/mill/skills/mill-merge/SKILL.md`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/unit_tests/test-mill-spawn.py`
  - `plugins/mill/unit_tests/run-all.py`
- **Creates:**
  - `plugins/mill/scripts/_inplace.py`
  - `plugins/mill/unit_tests/test-inplace.py`
  - `plugins/mill/unit_tests/test-mill-merge-inplace.py`
- **Requirements:**
  1. New helper `_inplace.py`. Public surface: `is_inplace(active_data: dict, git_root: Path, cfg: dict) -> bool` — resolves the worktrees-dir via `_paths.resolve_worktrees_dir(cfg, git_root)` (NEW helper added in this card; see step 1b). Returns True only when branch matches cwd AND no directory exists at `<resolved-worktrees-dir>/<slug>/`. `prompt_stale_worktree(slug: str, worktree_path: Path) -> str` — numbered prompt returning `"inplace"`, `"worktree"`, or `"abort"`.
  1b. Move (or duplicate-then-replace) `_resolve_worktrees_dir` from `mill-spawn.py` (currently a private function at lines 224-236) into `_paths.py` as the public `resolve_worktrees_dir(cfg: dict, git_root: Path) -> Path`. Update `mill-spawn.py` to import from `_paths` and drop its local copy. Update `__all__` in `_paths.py` to export `resolve_worktrees_dir`. The function must be importable by both `mill-spawn.py`, `_inplace.py`, and `mill-cleanup.py`.
  2. Update `mill-merge/SKILL.md` Entry section. Rewrite Step 1 (the "Verify this is a worktree, not the main repo" guard) and merge it with the existing Step 4 (config load) so cfg is available before `is_inplace`. New combined Step 1 wording (literal):
     > **Step 1 — Resolve mode + load config.**
     > Resolve `git_root` via `_paths.resolve_git_root()` and `wiki_path` via `_paths.resolve_wiki_path(git_root)`. Load the deep-merged config: read `<wiki_path>/config.yaml` and overlay `<git_root>/.millhouse/config.local.yaml` if present (same deep-merge pattern used elsewhere). Try to call `active_data = _active.read_all(Path('.millhouse'))`. On `_active.ActiveError` (no marker / malformed), set `active_data = None` and `mode = 'worktree'` (legacy behaviour). On success: extract `slug = active_data['slug']` and call `mode_inplace = _inplace.is_inplace(active_data, git_root, cfg)`. Set `mode = 'inplace'` if `mode_inplace` else `mode = 'worktree'`. If `mode == 'worktree'` AND `git worktree list --porcelain` shows the cwd is the main worktree → halt with: 'mill-merge from the main worktree requires in-place mode (no separate worktree exists for the active slug). The active marker says <slug> is on branch <branch>; mill-merge cannot proceed.' If `mode == 'worktree'` AND `active_data is None` AND cwd is the main worktree → halt with: 'No active in-place task found and cwd is the main worktree; mill-merge must run from a task worktree.'.
     > Drop the existing Step 4 ("Load config") since cfg is now loaded as part of Step 1. Renumber the remaining steps if necessary, OR leave the explicit "config already loaded in Step 1" note where Step 4 was.
  2b. Add a paragraph IMMEDIATELY after the Entry Step 1 update describing in-place vs worktree-mode applicability of the existing Steps 1 (acquire merge lock on parent) and 2 (invoke `mill-merge-in`). Wording:
     > **In-place mode bypass:** when `mode == 'inplace'`, the existing Steps 1 (acquire merge lock on parent) and 2 (invoke `mill-merge-in`) are SKIPPED. There is no separate parent worktree to lock; the merge is purely local. Continue from Step 3 (capture child branch) onward, but treat "child" and "parent" as branches in the same working tree (cwd is the hub).
  2c. Add the new in-place merge body step (after the existing Step 4 / wherever the actual merge happens): when `mode == "inplace"`, skip `git worktree remove`; from cwd `git checkout <parent_branch>`; squash-merge `<task_branch>` per existing skill's commit-message rules; `git branch -d <task_branch>`. After branch deletion: `_junction.remove(git_root / ".active")`. Move `wiki/active/<slug>/` → `wiki/archive/<slug>/` per existing skill rules. Steps 5-8 of the existing skill (sidebar regen, status flip, etc.) run UNCHANGED for both modes.
  2d. Stale-worktree edge: if `_active.read_all` returns a slug AND the corresponding `<container>/worktrees/<slug>/` directory exists AND branch matches, call `_inplace.prompt_stale_worktree` and override `mode` based on the user's choice.
  2e. **Do NOT add a permanent rule about `wiki/proposal-spawn-inplace.md`** to the SKILL.md. That file is a one-shot artefact of THIS mill-polish task; future merges on unrelated tasks must not silently drop arbitrary wiki files. Apply the deletion manually in the mill-polish merge session (a `_wiki.write_commit_push(wiki, ['proposal-spawn-inplace.md'], 'chore: drop superseded proposal')` call invoked once by the operator). The SKILL.md change set excludes this one-shot.
  3. Tests in `test-inplace.py`: `is_inplace` returns True when branch matches and worktrees-dir override absent and dir absent; False on branch mismatch; False when worktree dir exists (default location); False when worktree dir exists at overridden location. `prompt_stale_worktree` with mocked `input("1")` returns `"inplace"`.
  4. Smoke test `test-mill-merge-inplace.py`: imports `_inplace`, asserts public surface (functions exist with expected signatures). The actual merge SKILL.md flow is exercised manually.
- **Commit:** `feat(mill-merge): in-place mode detection and merge path`

### Card 16: mill-cleanup in-place support

- **Reads:**
  - `plugins/mill/scripts/mill-cleanup.py`
  - `plugins/mill/scripts/_inplace.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/scripts/_junction.py`
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_status.py`
- **Modifies:**
  - `plugins/mill/scripts/mill-cleanup.py`
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/unit_tests/test-cleanup.py`
- **Creates:** none
- **Requirements:**
  1. Read `mill-cleanup.py` to identify where it sweeps abandoned/done tasks: typically iterates over `wiki/active/<slug>/` entries with `phase: abandoned` or `phase: done`, removes the corresponding worktree at `<container>/worktrees/<slug>/`, then removes the wiki active dir.
  2. For each sweep candidate, load `active_data` via `_active.read_all(<worktree-or-hub>/.millhouse)` and `cfg` via the same deep-merge pattern used elsewhere (`<wiki>/config.yaml` deep-merged with `<git_root>/.millhouse/config.local.yaml`).
  3. Before the worktree-remove step, branch on `_inplace.is_inplace(active_data, git_root, cfg)`.
  4. If `inplace == True`: read `parent_branch` from `status.md`'s top yaml block via a new helper `_read_parent_branch(status_path: Path) -> str | None` added to `mill-cleanup.py` (or to `_status.py` if generally useful — preferred). Halt with a clear error if `parent_branch` is missing or empty. Then: skip `git worktree remove`; from the hub `git -C <git_root> checkout <parent_branch>`; for branch deletion, use `-d` for `phase == "done"` and `-D` for `phase == "abandoned"`. The phase comes from the existing sweep's `_read_phase(active_dir / 'status.md')` call — NOT from `active_data` (which only stores `slug`/`task_title`/`branch`/`spawned_at`, no phase). Remove `.active` junction at `git_root / ".active"` via `_junction.remove`. Remove `<git_root>/.millhouse/active.slug.md` (the canonical marker). Remove `<wiki>/active/<slug>/` (existing flow continues for the wiki side).
  5. If `inplace == False`: existing flow unchanged.
  6. Stale-worktree-dir edge: same prompt as Card 15 via `_inplace.prompt_stale_worktree`. Honour the choice.
  7. Tests in `test-cleanup.py`: extend with two new cases. In-place cleanup: branch matches cwd, no worktree dir → asserts no `git worktree remove` call (mock `_subprocess_util.run` and inspect args), `git branch -D` (or `-d`) called, `.active` junction removed, `active.slug.md` deleted. Stale-worktree-dir cleanup: pre-create the worktree dir; mock `input` to return `1` (inplace); assert in-place flow taken.
- **Commit:** `feat(mill-cleanup): in-place mode support`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-inplace.py`, `test-cleanup.py`, `test-mill-merge-inplace.py`. The mill-merge SKILL.md change is exercised manually when the user runs `/mill-merge` at end of mill-polish.

Manual smoke at end of task: when this whole task finishes, the user runs `/mill-merge` from this hub. The skill detects in-place (no worktrees dir for `mill-polish`), squash-merges `small_enchancements` into `main`, deletes the branch, removes the `.active` junction at hub root, archives the wiki state, and drops `wiki/proposal-spawn-inplace.md`.
