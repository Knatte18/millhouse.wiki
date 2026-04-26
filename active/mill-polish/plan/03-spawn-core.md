# Batch: spawn-core

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: spawn-core
cards: 2
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [helper-modules]
```

## Batch Scope

Extract reusable spawn-flow logic from `mill-spawn.py` into a new `_spawn_core.py` module so `mill-claim` (Batch 04) can share it without duplication. This batch keeps existing single-select behaviour: no multi-select branch yet (that lands in Batch 04). The refactor is mechanically equivalent — every existing test must continue to pass.

External interface for downstream batches:

- `_spawn_core.pick_task_single(tasks, slug=None) -> Task` — single-task picker with `--slug` short-circuit AND `[s]` fast-path AND numbered prompt. Multi-select extension lands in Batch 04.
- `_spawn_core.claim_in_wiki(wiki_path, slug) -> None` — wiki-locked Home.md mark + sidebar regen + commit+push.
- `_spawn_core.capture_parent_branch(git_root) -> str` — current HEAD branch via `git rev-parse --abbrev-ref HEAD`.
- `_spawn_core.write_active_marker(mill_dir, slug, title, branch, ts) -> None` — wraps `_active.write`.
- `_spawn_core.write_initial_status(wiki_path, slug, title, ts, parent_branch) -> Path` — renders + writes status.md, locks + commits, returns the abs path. (`mill-spawn` and `mill-claim` both call this.)
- `_spawn_core.recreate_active_junction(wiki_path, slug, mill_dir) -> None` — delete-then-create the `.active` junction at `mill_dir.parent / ".active"` pointing at `wiki/active/<slug>/`. Used by `mill-claim`; `mill-spawn` already creates this junction inside its own per-worktree junction loop and does NOT call this helper.

Batch-local decisions:

- `_spawn_core` does NOT touch the VS Code settings or the worktree-creation step. Those stay in `mill-spawn.py` because `mill-claim.py` skips both.
- The numbered-prompt UI (`_prompt_numbered` currently in `mill-spawn.py`) MOVES to `_spawn_core` so both spawn and claim share the same picker UX.
- The colour-palette logic (`pick_worktree_color`) stays in `mill-spawn.py` — it is worktree-specific.
- The new junction-helper edge case: `_junction.create` raises if the link path already exists. `recreate_active_junction` calls `_junction.remove` first (best-effort) then `_junction.create`. If `_junction.remove` does not exist on the public surface yet, the implementer adds it (one-liner that handles "not found" silently, then platform-removes the junction). Confirm presence by reading `plugins/mill/scripts/_junction.py` first; only add if absent.

## Cards

### Card 8: New `_spawn_core.py` with shared helpers

- **Reads:** `plugins/mill/scripts/mill-spawn.py` (full — the source of truth for the existing flow), `plugins/mill/scripts/_active.py`, `plugins/mill/scripts/_status.py`, `plugins/mill/scripts/_wiki.py`, `plugins/mill/scripts/_sidebar.py`, `plugins/mill/scripts/_tasks_md.py`, `plugins/mill/scripts/_junction.py`, `plugins/mill/scripts/_subprocess_util.py`, `plugins/mill/scripts/_paths.py`, `plugins/mill/unit_tests/test-active.py` and `test-status.py` (style reference for in-memory git fixtures).
- **Modifies:** `plugins/mill/scripts/_junction.py` (only if `remove` helper does not exist; add it).
- **Creates:** `plugins/mill/scripts/_spawn_core.py`, `plugins/mill/unit_tests/test-spawn-core.py`.
- **Requirements:**
  1. Create `_spawn_core.py` with the seven helpers listed in Batch Scope. Bodies extracted from `mill-spawn.py` verbatim where possible:
     - `pick_task_single(tasks, slug=None)` — fold the existing `mill-spawn.pick_task` (mode dispatch) and the `--slug` short-circuit into one function returning a `Task`. When `slug` is provided, validate it matches an unmarked or `[s]` task; raise `ValueError` otherwise. When `slug=None`, run the existing fast-path / numbered / empty logic. The numbered prompt uses `_prompt_numbered` (also moved here, see below).
     - `_prompt_numbered(candidates)` — moved verbatim from `mill-spawn.py`. Public-ish (used by `pick_task_single`); single underscore prefix kept.
     - `claim_in_wiki(wiki_path, slug)` — lock-acquire, read Home.md, `_tasks_md.claim`, write Home.md, regenerate sidebar, write_commit_push, lock-release. Mirrors `mill-spawn` lines 322-331.
     - `capture_parent_branch(git_root)` — `_subprocess_util.run(["git", "-C", str(git_root), "rev-parse", "--abbrev-ref", "HEAD"])`. Raise `RuntimeError` on non-zero exit (current behaviour: `SystemExit`; switch to `RuntimeError` for cleaner unit-test surface, then `mill-spawn.main` translates to `SystemExit`).
     - `write_active_marker(mill_dir, slug, title, branch, ts)` — thin wrapper around `_active.write`.
     - `write_initial_status(wiki_path, slug, title, ts, parent_branch) -> Path` — render via `_status.render_initial`, write the file, lock + write_commit_push. Return the absolute status path.
     - `recreate_active_junction(wiki_path, slug, mill_dir)` — compute target = `wiki_path / "active" / slug / ""`; link path = `mill_dir.parent / ".active"`; if link exists, `_junction.remove(link)`; then `_junction.create(target, link)`. Ensure the active-dir parent exists (`target.mkdir(parents=True, exist_ok=True)`).
  2. If `_junction.py` does not yet expose `remove`, add it:

     ```python
     def remove(link_path: Path) -> None:
         """Remove a junction. Idempotent: silent on missing path."""
         if not link_path.exists() and not link_path.is_symlink():
             return
         # Windows junction: rmdir; Unix symlink: unlink.
         try:
             link_path.rmdir()
         except OSError:
             link_path.unlink()
     ```

     Add a unit-test for it in `test-junction.py` (create test file if absent). On Windows the test creates a real junction in a tempdir + asserts `remove` clears it; on non-Windows fall back to symlink semantics. Use the same shape `_junction.create` already uses.
  3. Tests in `test-spawn-core.py`:
     - `pick_task_single` with `--slug` matching an unmarked task → returns it.
     - `pick_task_single` with `--slug` matching a `[done]` task → `ValueError`.
     - `pick_task_single` with `--slug` matching no task → `ValueError`.
     - `pick_task_single(slug=None)` with `[s]` task → fast-path returns it (monkeypatch `_prompt_numbered` to assert it is NOT called).
     - `pick_task_single(slug=None)` with no `[s]` and one unmarked → numbered prompt returns it (monkeypatch `_prompt_numbered` to return that task).
     - `pick_task_single(slug=None)` with empty backlog → returns sentinel (`None`) with a "empty" mode signal. Define the sentinel: `EMPTY = object()` module-level, OR raise a specific `BacklogEmpty` exception. Pick one; recommend `BacklogEmpty(Exception)` because callers want to print and exit 0.
     - `claim_in_wiki` against a tempdir wiki: pre-stage Home.md with `[mill-polish]`, run, assert Home.md now has `[mill-polish] [active]`, sidebar regenerated, commit landed (assert via `git -C <wiki> log -1 --format=%s`).
     - `capture_parent_branch` against a tempdir git repo on a branch → returns branch name.
     - `capture_parent_branch` on a non-repo path → `RuntimeError`.
     - `write_active_marker` writes the file at `mill_dir / "active.slug.md"` with expected fields.
     - `write_initial_status` writes status.md, returns its abs path, commit lands.
     - `recreate_active_junction` on a fresh wiki: creates the link. Run twice in a row → no error, link still resolves to the same target.
- **Commit:** `feat(spawn-core): extract shared spawn helpers into _spawn_core`

### Card 9: Refactor `mill-spawn.py` to delegate to `_spawn_core`

- **Reads:** `plugins/mill/scripts/mill-spawn.py`, `plugins/mill/scripts/_spawn_core.py` (just landed in Card 8), `plugins/mill/unit_tests/test-spawn-core.py` (Card 8) for shape. Note: implementer should run `Glob plugins/mill/integration_tests/test-spawn*.py` to check for an existing mill-spawn integration test before creating new ones.
- **Modifies:** `plugins/mill/scripts/mill-spawn.py`.
- **Creates:** `plugins/mill/unit_tests/test-mill-spawn.py` (new — top-level smoke for `main()` flow).
- **Requirements:**
  1. Replace the local `pick_task` + `_prompt_numbered` definitions with imports from `_spawn_core`. Drop the in-file definitions entirely.
  2. Replace the inline wiki-claim block (lines 322-331) with `_spawn_core.claim_in_wiki(wiki_path, slug)`.
  3. Replace the parent-branch capture (lines 336-343) with `parent_branch = _spawn_core.capture_parent_branch(git_root)`. Translate any `RuntimeError` raised back into `SystemExit` to keep main()'s error surface unchanged.
  4. Replace the `_active.write(...)` block (lines 391-397) with `_spawn_core.write_active_marker(...)`.
  5. Replace the `_status.render_initial`+ write+commit block (lines 401-418) with `_spawn_core.write_initial_status(...)`.
  6. The worktree-specific bits stay: `_worktree.create`, `_worktree.copy_millhouse`, the per-worktree junction loop, `pick_worktree_color`, `_vscode.write_settings`. None of these move.
  7. Confirm `main()` still produces the same final stdout (Worktree / Branch / Status lines). Run `python plugins/mill/scripts/mill-spawn.py --dry-run` against any picked task in `.scratch/test-spawn-<id>/` to verify the dry-run output is byte-equivalent.
  8. New unit test `test-mill-spawn.py`: smoke-imports the module to confirm the refactor did not break top-level imports; mocks `_spawn_core` functions to assert `main()` calls them in the right order with the right args. Use `unittest.mock.patch` per existing conventions.
- **Commit:** `refactor(mill-spawn): delegate shared logic to _spawn_core`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-spawn-core.py`, `test-mill-spawn.py`, and (if `_junction.remove` was added) `test-junction.py`. Existing tests must remain green; in particular `test-status.py`, `test-active.py`, `test-tasks-md.py`, `test-sidebar.py` (if present) cover indirectly-touched helpers.
