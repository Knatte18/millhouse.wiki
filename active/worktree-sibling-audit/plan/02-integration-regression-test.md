# Batch: integration-regression-test

```yaml
task: 2 — par-A — Audit & extend worktree-context fix to all _sibling.resolve_path callers
batch: integration-regression-test
cards: 1
verify: python plugins/mill/integration_tests/test-worktree-sibling-resolution.py
depends-on: [walk-up-helpers]
```

## Batch Scope

Add the cross-resolver regression-guard test that proves the bug class is fixed against real `git`. The test creates a real `git init` + `git worktree add` fixture under `tempfile`, then asserts that `_paths.resolve_wiki_path`, `_paths.resolve_worktrees_dir`, and codeguide's `resolve._sibling_anchor_default` return identical paths whether called from the main worktree's cwd or from a child worktree's cwd. Run for both hub-form and prefix-form layouts. This is the durable regression guard for the entire fix — running this test against the unfixed code in Batch 01's predecessor state must fail (the worktree-form `resolve_*` calls return `<container>/worktrees/<slug>.<role>` instead of `<container>/<role>`).

This batch depends on Batch 01 (`walk-up-helpers`) — the helpers and wrapper changes must be in place for the assertions to pass.

Batch-local decisions (none additional beyond `## Shared Decisions` in 00-overview.md).

## Cards

### Card 5: Add `test-worktree-sibling-resolution.py` integration test

- **Reads:**
  - `plugins/mill/integration_tests/test-spawn.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/codeguide/scripts/resolve.py`
  - `plugins/mill/scripts/_subprocess_util.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/integration_tests/test-worktree-sibling-resolution.py`
- **Requirements:**
  - Mirror the structure of `plugins/mill/integration_tests/test-spawn.py`: top-level `main()` returning an exit code, `tempfile.TemporaryDirectory()` for fixture isolation, `_subprocess_util.run` (or stdlib `subprocess.run`) for `git` commands, plain `assert` + `print("PASS: ...")` lines, and a `try/except AssertionError` envelope.
  - Add `sys.path.insert(0, ...)` for both `plugins/mill/scripts/` and `plugins/codeguide/scripts/` so the test can import both `_paths` (mill) and `resolve` (codeguide). Use `Path(__file__).resolve()` to anchor those paths so the test runs from any cwd.
  - Define one fixture-builder helper `_make_fixture(tmp: Path, repo_dir_name: str) -> tuple[Path, Path]` returning `(hub_root, worktree_root)`. Steps inside the helper:
    1. `hub_root = tmp / repo_dir_name`; `hub_root.mkdir()`.
    2. `git init -b main` in `hub_root`. Configure `user.email`/`user.name` locally on the new repo (use `git -C <hub_root> config user.email "test@example.com"` and a matching `user.name`) so the initial commit doesn't depend on a global git identity.
    3. Create `<hub_root>/README.md` with one line, `git add` and `git commit -m "init"`.
    4. `git -C <hub_root> worktree add <tmp>/<repo_dir_name>.worktrees/feat -b feat-branch` for prefix-form, or `git -C <hub_root> worktree add <tmp>/worktrees/feat -b feat-branch` for hub-form. Pick the right path-shape based on `repo_dir_name == "hub"`.
    5. Return `(hub_root, worktree_root)`.
  - Define a second helper `_assert_resolvers_match(hub_root: Path, worktree_root: Path, expected_wiki: Path, expected_worktrees: Path, expected_codeguide: Path)` that imports `_paths` and `resolve` (codeguide) lazily (inside the helper, after `sys.path` is set) and runs six assertions:
    1. `_paths.resolve_wiki_path(hub_root) == expected_wiki`.
    2. `_paths.resolve_wiki_path(worktree_root) == expected_wiki` — regression guard.
    3. `_paths.resolve_worktrees_dir({}, hub_root) == expected_worktrees`.
    4. `_paths.resolve_worktrees_dir({}, worktree_root) == expected_worktrees` — regression guard.
    5. `resolve._sibling_anchor_default(hub_root) == expected_codeguide`.
    6. `resolve._sibling_anchor_default(worktree_root) == expected_codeguide` — codeguide regression guard.
  - In `main()`, run two scenarios:
    - **Scenario A (hub-form):** `_make_fixture(tmp, "hub")` → expected `<tmp>/wiki`, `<tmp>/worktrees`, `<tmp>/codeguide`.
    - **Scenario B (prefix-form):** `_make_fixture(tmp, "foo")` → expected `<tmp>/foo.wiki`, `<tmp>/foo.worktrees`, `<tmp>/foo.codeguide`.
    Each scenario uses its own `tempfile.TemporaryDirectory()` block.
  - Cleanup: before the `tempfile.TemporaryDirectory` context exits, run `git -C <hub_root> worktree remove --force <worktree_root>` to release Windows file locks; if that command fails, swallow the error and let `tempfile.cleanup` retry. Do NOT raise on cleanup failure — the test result is what matters.
  - Print headline `PASS: ...` lines for each of the six assertions per scenario, plus a final `All worktree-sibling-resolution integration tests passed.` line. Return 0 on success, 1 on `AssertionError`.
  - The script must be runnable directly as `python plugins/mill/integration_tests/test-worktree-sibling-resolution.py` from the worktree root and must NOT require any pre-existing git state, network access, or the `claude` CLI.
- **Commit:** `test(integration): cross-resolver worktree-context regression guard`

## Batch Tests

`verify: python plugins/mill/integration_tests/test-worktree-sibling-resolution.py` runs the new test directly. The test is self-validating: a regression in the walk-up logic (e.g. a future refactor that drops the `git rev-parse --git-common-dir` call) flips the four worktree-form assertions from PASS to FAIL.
