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
- `_spawn_core.write_initial_status(wiki_path, slug, title, ts, parent_branch) -> Path` — renders + writes status.md, locks + commits, returns the abs path.
- `_spawn_core.recreate_active_junction(wiki_path, slug, mill_dir) -> None` — delete-then-create the `.active` junction at `mill_dir.parent / ".active"` pointing at `wiki_path / "active" / slug / ""`. Used by `mill-claim`; `mill-spawn` already creates this junction inside its own per-worktree junction loop and does NOT call this helper.

Batch-local decisions:

- `_spawn_core` does NOT touch the VS Code settings or the worktree-creation step. Those stay in `mill-spawn.py` because `mill-claim.py` skips both.
- The numbered-prompt UI (`_prompt_numbered` currently in `mill-spawn.py`) MOVES to `_spawn_core` so both spawn and claim share the same picker UX.
- The colour-palette logic (`pick_worktree_color`) stays in `mill-spawn.py` — it is worktree-specific.
- Junction-helper edge case: `_junction.create` raises if the link path already exists. `recreate_active_junction` calls `_junction.remove` first then `_junction.create`. `_junction.remove` already exists in `_junction.py:134` — no addition needed.

## Cards

### Card 9: New `_spawn_core.py` with shared helpers

- **Reads:**
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/scripts/_wiki.py`
  - `plugins/mill/scripts/_sidebar.py`
  - `plugins/mill/scripts/_tasks_md.py`
  - `plugins/mill/scripts/_junction.py`
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/unit_tests/test-active.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
- **Requirements:**
  1. Create `_spawn_core.py` with the seven helpers listed in Batch Scope. Bodies extracted from `mill-spawn.py` verbatim where possible.
  2. `pick_task_single(tasks, slug=None)` folds the existing `mill-spawn.pick_task` (mode dispatch) and the `--slug` short-circuit into one function returning a `Task`. When `slug` is provided, validate it matches an unmarked or `[s]` task; raise `ValueError` otherwise. When `slug=None`, run the existing fast-path / numbered / empty logic. The numbered prompt uses `_prompt_numbered` (also moved here).
  3. `_prompt_numbered(candidates)` moved verbatim from `mill-spawn.py`. Public-ish (used by `pick_task_single`); single underscore prefix kept.
  4. `claim_in_wiki(wiki_path, slug)` does lock-acquire, read Home.md, `_tasks_md.claim`, write Home.md, regenerate sidebar, write_commit_push, lock-release. Mirrors `mill-spawn` lines 322-331.
  5. `capture_parent_branch(git_root)` calls `_subprocess_util.run(["git", "-C", str(git_root), "rev-parse", "--abbrev-ref", "HEAD"])`. Raise `RuntimeError` on non-zero exit; `mill-spawn.main` translates to `SystemExit`.
  6. `write_active_marker` wraps `_active.write`.
  7. `write_initial_status` renders via `_status.render_initial`, writes the file, locks + write_commit_push. Returns the absolute status path.
  8. `recreate_active_junction(wiki_path, slug, mill_dir)`: target = `wiki_path / "active" / slug`; link path = `mill_dir.parent / ".active"`; if link exists, `_junction.remove(link)`; then `_junction.create(target, link)`. Ensure target's parent exists (`target.mkdir(parents=True, exist_ok=True)`).
  9. `_junction.remove` already exists in `_junction.py` (line 134) — no need to add it. `recreate_active_junction` calls the existing helper directly. Skip any test additions for `_junction.remove` in this batch (existing function presumed working; covered indirectly by `recreate_active_junction` tests).
  10. Tests in `test-spawn-core.py`: `pick_task_single` with `--slug` matching unmarked task; with `--slug` matching `[done]` (raises); with `--slug` matching no task (raises); single-select fast-path on `[s]`; numbered-prompt path; empty-backlog raises `BacklogEmpty(Exception)`. `claim_in_wiki` against tempdir wiki: pre-stage Home.md, run, assert Home.md gains `[active]`, sidebar regenerated, commit landed. `capture_parent_branch` against tempdir git repo on a branch returns branch name; on non-repo path raises `RuntimeError`. `write_active_marker` writes the file. `write_initial_status` writes status.md, returns abs path, commit lands. `recreate_active_junction` creates the link; running twice keeps it valid.
- **Commit:** `feat(spawn-core): extract shared spawn helpers into _spawn_core`

### Card 10: Refactor `mill-spawn.py` to delegate to `_spawn_core`

- **Reads:**
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
- **Modifies:**
  - `plugins/mill/scripts/mill-spawn.py`
- **Creates:**
  - `plugins/mill/unit_tests/test-mill-spawn.py`
- **Requirements:**
  1. Replace the local `pick_task` + `_prompt_numbered` definitions with imports from `_spawn_core`. Drop the in-file definitions.
  1b. Replace the `--slug` short-circuit block AND the `mode, picked, candidates = pick_task(tasks)` call in `main()` with a single call: `picked = _spawn_core.pick_task_single(tasks, slug=args.slug)`. Wrap with two exception handlers: `except _spawn_core.BacklogEmpty: print("[spawn] No pickable tasks. Mark a task [s] or leave one unmarked (see /mill-add). Exiting.", file=sys.stderr); return 0` and `except ValueError as exc: print(f"[spawn] {exc}", file=sys.stderr); return 1`. The old tuple-unpacking + `_prompt_numbered` flow is gone; `_spawn_core.pick_task_single` handles fast-path / numbered prompt internally.
  2. Replace the inline wiki-claim block (lines 322-331) with `_spawn_core.claim_in_wiki(wiki_path, slug)`.
  3. Replace the parent-branch capture (lines 336-343) with `parent_branch = _spawn_core.capture_parent_branch(git_root)`. Translate `RuntimeError` raised back into `SystemExit` to keep main()'s error surface unchanged.
  4. Replace the `_active.write(...)` block (lines 391-397) with `_spawn_core.write_active_marker(...)`.
  5. Replace the `_status.render_initial`+ write+commit block (lines 401-418) with `_spawn_core.write_initial_status(...)`.
  6. The worktree-specific bits stay: `_worktree.create`, `_worktree.copy_millhouse`, the per-worktree junction loop, `pick_worktree_color`, `_vscode.write_settings`. None of these move.
  7. Confirm `main()` still produces the same final stdout (Worktree / Branch / Status lines). Run `python plugins/mill/scripts/mill-spawn.py --dry-run` against a picked task to verify the dry-run output is byte-equivalent.
  8. New unit test `test-mill-spawn.py`: smoke-imports the module to confirm the refactor did not break top-level imports; mocks `_spawn_core` functions to assert `main()` calls them in the right order with the right args.
- **Commit:** `refactor(mill-spawn): delegate shared logic to _spawn_core`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-spawn-core.py`, `test-mill-spawn.py`, and (if `_junction.remove` was added) `test-junction.py`. Existing tests must remain green; in particular `test-status.py`, `test-active.py`, `test-tasks-md.py` cover indirectly-touched helpers.
