# Batch: walk-up-helpers

```yaml
task: 2 — par-A — Audit & extend worktree-context fix to all _sibling.resolve_path callers
batch: walk-up-helpers
cards: 4
verify: python plugins/mill/unit_tests/run-all.py
depends-on: []
```

## Batch Scope

Land the production fix and its unit-test coverage. Add `_paths.resolve_main_worktree_root` (mill) and route `resolve_wiki_path` / `resolve_worktrees_dir` through it; add the codeguide twin helper and route `_sibling_anchor_default` through it. Patch the existing `test-paths.py` tests (which all use `tempfile`-only fixtures and would otherwise fail post-fix) and add new wrapper-composition tests. The codeguide change ships with no unit tests in this batch — its regression coverage comes from Batch 02's integration test.

External interface this batch produces:
- `_paths.resolve_main_worktree_root(git_root: Path) -> Path` (new public symbol; added to `__all__`).
- `resolve_wiki_path` and `resolve_worktrees_dir` semantics are unchanged from a caller's POV when called from the main worktree; from any child worktree, the result now matches the main-worktree call. No call-site edits needed.
- Codeguide `_sibling_anchor_default(toplevel)` semantics unchanged from main; corrected from any child worktree.

Batch-local decisions (none additional beyond `## Shared Decisions` in 00-overview.md).

## Cards

### Card 1: Add `_paths.resolve_main_worktree_root` helper (TDD)

- **Reads:**
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/unit_tests/test-paths.py`
- **Modifies:**
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/unit_tests/test-paths.py`
- **Creates:** none
- **Requirements:**
  - Write the unit tests first. Add a new section to `test-paths.py` covering `resolve_main_worktree_root` with `_subprocess_util.run` patched via `unittest.mock.patch`. Cover four cases: (a) hub-form (mocked stdout `".git\n"` → returns `git_root`), (b) worktree-form (mocked stdout `"C:/some/path/hub/.git\n"` → returns `Path("C:/some/path/hub")` regardless of the `git_root` argument), (c) error path (mocked `returncode=1` and a stderr message → `SystemExit` raised; the message contains the failing `git_root` and the captured stderr), (d) trailing whitespace/CRLF tolerance (`stdout=".git\r\n"` and `stdout="  .git  \n"` both succeed). Tests follow the existing `test-paths.py` style: `tempfile.TemporaryDirectory()` for `git_root` paths, plain `assert` + `print("PASS: ...")` lines, return non-zero on `AssertionError`.
  - Then add `resolve_main_worktree_root(git_root: Path) -> Path` to `_paths.py`. Implementation per the discussion's `walk-up-implementation` block: invoke `_subprocess_util.run(["git", "-C", str(git_root), "rev-parse", "--git-common-dir"])`; on non-zero `returncode`, `raise SystemExit(...)` with `git_root` and `result.stderr.strip()` in the message; otherwise `Path(result.stdout.strip())`, resolve relative paths against `git_root` via `(git_root / common_dir).resolve()`, and return `common_dir.parent`.
  - Add `resolve_main_worktree_root` to the module's `__all__` and add a docstring entry to the module-level public-API listing at the top of `_paths.py`.
  - All four new tests must pass when `python plugins/mill/unit_tests/test-paths.py` is run directly. Existing tests in the file remain unmodified by this card.
- **Commit:** `feat(_paths): add resolve_main_worktree_root walk-up helper`

### Card 2: Route `resolve_wiki_path` through the walk-up + patch existing tests

- **Reads:**
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/unit_tests/test-paths.py`
  - `plugins/mill/scripts/_sibling.py`
- **Modifies:**
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/unit_tests/test-paths.py`
- **Creates:** none
- **Requirements:**
  - In `_paths.resolve_wiki_path(git_toplevel)`, call `resolve_main_worktree_root(git_toplevel)` as the **first statement** of the function body (after the docstring). Bind the result to a local variable (e.g. `main_root`). Use `main_root` as the anchor for **both** code paths: the local `paths.wiki:` override resolution (relative override resolves against `main_root`, not `git_toplevel`) and the sibling-default fall-through (`resolve_path("wiki", main_root)`).
  - The local-config lookup itself (`<git_toplevel>/.millhouse/config.local.yaml`) reads from `git_toplevel` — that is correct as-is, since the config file lives in each worktree's own `.millhouse/`. Only path *resolution* uses `main_root`.
  - Patch every existing `resolve_wiki_path` test in `test-paths.py` (lines 30–96 prior to this batch) to wrap the call in `with patch("_paths.resolve_main_worktree_root", return_value=hub):` so the tempfile-only fixtures continue to pass without invoking real `git`. Imports of `unittest.mock.patch` may need adding at the top of the file. The `hub` variable inside each test is the synthesized git_root of the test fixture; pass that as the mocked return value so existing assertions about hub-form vs prefix-form still hold.
  - Add three new tests asserting walk-up composition: (a) hub-form — mock `resolve_main_worktree_root` returning `<tmp>/hub`, call `resolve_wiki_path(<tmp>/worktrees/feat)`, assert result equals `<tmp>/wiki`; (b) prefix-form — mock returns `<tmp>/foo`, call from `<tmp>/foo.worktrees/feat`, assert result equals `<tmp>/foo.wiki`; (c) override-still-wins-and-anchors-on-main — write `paths.wiki: ../custom-wiki` into the worktree's `.millhouse/config.local.yaml`, mock walk-up returns `<tmp>/hub`, call from `<tmp>/worktrees/feat`, assert result equals `(<tmp>/hub/../custom-wiki).resolve() == <tmp>/custom-wiki`.
  - All tests pass under `python plugins/mill/unit_tests/test-paths.py`.
- **Commit:** `fix(_paths): route resolve_wiki_path through walk-up; patch existing tests`

### Card 3: Route `resolve_worktrees_dir` through the walk-up + add composition tests

- **Reads:**
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_junction.py`
  - `plugins/mill/unit_tests/test-paths.py`
  - `plugins/mill/unit_tests/test-inplace.py`
- **Modifies:**
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/unit_tests/test-paths.py`
- **Creates:** none
- **Requirements:**
  - In `_paths.resolve_worktrees_dir(cfg, git_root)`, call `resolve_main_worktree_root(git_root)` as the **first statement** of the function body. Bind to `main_root`. Use `main_root` everywhere `git_root` was previously used inside this function: the `tokens` dict for template substitution (`HUB_PATH = str(main_root)`, `CONTAINER_PATH = str(main_root.parent)`, `REPO = main_root.name`; `CWD_PATH` continues to use the unchanged `Path.cwd()`) AND the sibling-default fall-through (`resolve_path("worktrees", main_root)`).
  - There are no existing `resolve_worktrees_dir` tests in `test-paths.py`, so no patching of existing tests is needed. Verify by searching the file for `resolve_worktrees_dir` and confirming the only added references are the new tests below. `test-inplace.py` already mocks `resolve_worktrees_dir` at the wrapper level (see [test-inplace.py:49](plugins/mill/unit_tests/test-inplace.py#L49)) and is unaffected — do not modify it.
  - Add three new `resolve_worktrees_dir` tests: (a) sibling-default with hub-form — mock walk-up returns `<tmp>/hub`, call `resolve_worktrees_dir({}, <tmp>/worktrees/feat)`, assert result equals `<tmp>/worktrees`; (b) sibling-default with prefix-form — mock returns `<tmp>/foo`, call from `<tmp>/foo.worktrees/feat`, assert result equals `<tmp>/foo.worktrees`; (c) explicit `spawn.worktrees_dir:` template override — `cfg = {"spawn": {"worktrees_dir": "<CONTAINER_PATH>/custom-worktrees"}}`, mock walk-up returns `<tmp>/hub`, assert result equals `<tmp>/custom-worktrees` (proves the token substitution anchors on the walked-up root, not the input `git_root`).
  - All tests pass under `python plugins/mill/unit_tests/test-paths.py`.
- **Commit:** `fix(_paths): route resolve_worktrees_dir through walk-up`

### Card 4: Codeguide twin — walk-up in `_sibling_anchor_default`

- **Reads:**
  - `plugins/codeguide/scripts/resolve.py`
  - `plugins/codeguide/scripts/_sibling.py`
  - `plugins/mill/scripts/_paths.py`
- **Modifies:**
  - `plugins/codeguide/scripts/resolve.py`
- **Creates:** none
- **Requirements:**
  - Add an inline private helper `_resolve_main_worktree_root(toplevel: pathlib.Path) -> pathlib.Path` to `plugins/codeguide/scripts/resolve.py`. Use the stdlib `subprocess` module directly (codeguide does not have a `_subprocess_util` shim). Implementation mirrors the mill helper: `subprocess.run(["git", "-C", str(toplevel), "rev-parse", "--git-common-dir"], capture_output=True, text=True)`; on non-zero `returncode`, `raise SystemExit(f"git rev-parse --git-common-dir failed for {toplevel}: {result.stderr.strip()!r}")`; otherwise `pathlib.Path(result.stdout.strip())`, resolve relative paths against `toplevel` via `(toplevel / common_dir).resolve()`, and return `common_dir.parent`.
  - Update `_sibling_anchor_default(toplevel)` to call `_resolve_main_worktree_root(toplevel)` first and pass the result into `resolve_path("codeguide", main_root)` instead of the raw `toplevel`.
  - Do NOT modify `plugins/codeguide/scripts/_sibling.py` — its byte-for-byte twin invariant with `plugins/mill/scripts/_sibling.py` must be preserved.
  - No unit tests are added in this card. Codeguide regression coverage is provided by the integration test in Batch 02.
- **Commit:** `fix(codeguide): route _sibling_anchor_default through walk-up`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` runs the full mill unit suite. The new and patched cases inside `test-paths.py` cover Cards 1–3 directly. Card 4 (codeguide) has no unit-test coverage in this batch — its verification is the integration test in Batch 02. No mill unit-test changes are required outside `test-paths.py`; in particular, `test-inplace.py` already mocks `resolve_worktrees_dir` at the wrapper boundary and continues to pass unchanged.
