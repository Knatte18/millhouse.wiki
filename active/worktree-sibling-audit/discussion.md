# Discussion: 2 — par-A — Audit & extend worktree-context fix to all _sibling.resolve_path callers

```yaml
task: 2 — par-A — Audit & extend worktree-context fix to all _sibling.resolve_path callers
slug: worktree-sibling-audit
status: discussing
parent: main
```

## Problem

Sibling-path resolution (`_sibling.resolve_path(role, repo_root)`) maps a `(role, repo_root)` pair to an adjacent directory using string transformation only — `<repo_root>.parent / role` (hub-form) or `<repo_root>.parent / f"{repo_root.name}.{role}"` (prefix-form). Callers across `plugins/mill/scripts/` pass `git_root = resolve_git_root()`, which returns the cwd's git toplevel. From inside a child worktree (e.g. `<container>/worktrees/<slug>/`), that toplevel is the **worktree's** root, not the **main** worktree's root. Sibling resolution then yields nonsense paths such as `<container>/worktrees/<slug>.wiki` that don't exist on disk.

Issue #42 first surfaced the symptom in `_paths.resolve_wiki_path`. The bug-1 task (`mill-merge-parent-fallback`, commit f845e0d, merged 2026-04-28) was supposed to fix that instance — but on inspection the fix did NOT use a walk-up-to-main-worktree mechanism. It added an escape hatch: a `paths.wiki:` override key in `.millhouse/config.local.yaml` that lets the operator manually pin the wiki path. The bug class itself is still live: `resolve_wiki_path`'s fall-through still calls `resolve_path("wiki", git_toplevel)` with the worktree's own toplevel.

Issue #52 then surfaced the next instance in `_inplace.is_inplace`: same shape, different role (`"worktrees"` instead of `"wiki"`), same wrong sibling. `_inplace` interprets "no worktree dir for this slug" as evidence of in-place mode and returns `True`, which would steer mill-merge down the wrong branch (skip `git worktree remove`, leave the directory intact).

The audit-and-fix needs to:

1. Identify every caller that resolves a sibling off `git_root` from a context that could be a child worktree.
2. Introduce a real walk-up mechanism that returns the main worktree's root from any worktree's git_root.
3. Route every affected caller through it so the bug class disappears once instead of being patched per-instance.
4. Add a regression-guard test that synthesises a real `git worktree` and asserts every resolver returns the same path whether called from main or from a worktree.

**Why now:** the bug is causing concrete misbehaviour today. `_inplace.is_inplace` returns `True` from any child worktree where the worktrees-dir override is unset, and mill-merge would silently take the in-place branch — skip `git worktree remove`, fail to delete the worktree directory. The fix is also a prerequisite for the container-restructure task (which moves `hub/` → `wts/<repo>/`); landing the audit first means container-restructure inherits a correct walk-up rather than working around a broken sibling resolver.

## Scope

**In:**
- New helper `_paths.resolve_main_worktree_root(git_root)` that walks up via `git rev-parse --git-common-dir`.
- Update `_paths.resolve_wiki_path` and `_paths.resolve_worktrees_dir` so that both call `resolve_main_worktree_root(git_root)` **unconditionally at the top**, and use its return value as the anchor for *both* code paths — the config-override branch (`paths.wiki:` override resolution; `spawn.worktrees_dir:` template-token substitution where `HUB_PATH` / `CONTAINER_PATH` / `REPO` are derived from the *main* worktree's root) and the sibling-default fallthrough (`_sibling.resolve_path(role, ...)`). The walk-up is not a fallthrough-only step.
- Mirror the fix in the `codeguide` plugin: add an equivalent helper in `plugins/codeguide/scripts/resolve.py` and update `_sibling_anchor_default(toplevel)` to walk up before calling `_sibling.resolve_path`.
- Unit tests (mill only) for the new helper using mocked `_subprocess_util.run` (mill). **Codeguide does not have a unit-test scaffold and will not get one in this task** — codeguide regression coverage comes from the integration test below.
- One new integration test (`plugins/mill/integration_tests/test-worktree-sibling-resolution.py`) that creates a real `git init` + `git worktree add` fixture and asserts `resolve_wiki_path`, `resolve_worktrees_dir`, AND codeguide's `_sibling_anchor_default` return identical paths whether called from the main worktree or from a child worktree.

**Out:**
- mill-merge / mill-cleanup orchestration logic — only their `_paths.*` callers are touched indirectly.
- The `paths.wiki:` and `spawn.worktrees_dir:` config-override keys — kept as legitimate knobs for non-default layouts (shared wiki on a separate volume, etc.). They are NOT removed.
- The container-restructure task (`hub/` → `wts/<repo>/`). Tracked separately. The walk-up mechanism is layout-agnostic and continues to work after that restructure.
- `_sibling.resolve_path` itself — its public API (`resolve_path(role, repo_root) -> Path`) and its identical-twin contract between mill and codeguide are unchanged. Only its callers change.
- `_review_common.resolve_path` — different function (substitutes `<SLUG>` in a template path), not a sibling resolver. Untouched.
- Renaming or relocating any module.

## Decisions

### walk-up-mechanism-location

- Decision: Add `_paths.resolve_main_worktree_root(git_root: Path) -> Path` in mill, and a parallel helper inside `plugins/codeguide/scripts/resolve.py`. Update the wrappers (`resolve_wiki_path`, `resolve_worktrees_dir` in mill; `_sibling_anchor_default` in codeguide) to call it. `_sibling.resolve_path` stays a pure transform.
- Rationale: `_sibling.py` is an identical-twin module across plugins. Keeping it a pure transform preserves that contract — neither plugin's copy needs subprocess access, and the byte-for-byte rule remains trivially enforceable. The walk-up logic lives one layer above the resolver, where the wrappers already exist (`resolve_wiki_path`, `resolve_worktrees_dir`, `_sibling_anchor_default`), so we are adding behaviour to wrappers rather than to the primitive. Per-call-site walking would force every of the 13+ call sites to remember the walk; per-resolver walking inside `_sibling.py` would couple the primitive to git subprocess invocation.
- Rejected:
  - Walk-up inside `_sibling.resolve_path` itself — pollutes the pure transform with subprocess calls; breaks the identical-twin rule (codeguide's copy would also need subprocess); harder to unit-test in isolation.
  - Per-call-site walking — 19+ call sites means high probability that future code skips the walk; reintroduces the bug class.
  - `walk_up: bool` flag on `resolve_path` — adds a footgun (anyone passing `False` reintroduces the bug); no use case for opting out.

### walk-up-implementation

- Decision: Implement `resolve_main_worktree_root(git_root)` as:
  ```python
  result = _subprocess_util.run(
      ["git", "-C", str(git_root), "rev-parse", "--git-common-dir"]
  )
  if result.returncode != 0:
      raise SystemExit(
          f"git rev-parse --git-common-dir failed for {git_root}: "
          f"{result.stderr.strip()!r}"
      )
  common_dir = Path(result.stdout.strip())
  if not common_dir.is_absolute():
      common_dir = (git_root / common_dir).resolve()
  return common_dir.parent
  ```
- Rationale: `git rev-parse --git-common-dir` returns `.git` (relative to `git_root`) when run from the main worktree, and the absolute path to the main worktree's `.git` directory when run from a child worktree. Resolving the relative case against `git_root` and taking `.parent` produces the main worktree's root in both cases. Behaviour was verified against this repo:
  - From `<container>/hub` → `--git-common-dir` prints `.git` → resolved as `<container>/hub/.git` → parent `<container>/hub` ✓
  - From `<container>/worktrees/worktree-sibling-audit` → `--git-common-dir` prints `C:/Code/millhouse/hub/.git` → already absolute → parent `<container>/hub` ✓
- Rejected:
  - `git worktree list --porcelain` parsing — more output to parse, more failure modes, and `--git-common-dir` is the documented one-shot for this exact question.
  - Walking `..` until `.git` is a directory (not a file) — fragile across `.git`-as-file vs `.git`-as-dir (worktree marker file), and platform path-separator headaches.
  - Returning `None` on failure and falling back to `git_root` — silently restores the bug. Surface failures with `SystemExit` instead.

### codeguide-twin-fix

- Decision: Apply the same walk-up to `plugins/codeguide/scripts/resolve.py`'s `_sibling_anchor_default(toplevel)` so codeguide's sibling anchor resolves off the main worktree root. Add a parallel `_resolve_main_worktree_root` helper inline in `resolve.py` (codeguide imports `subprocess` directly; no `_subprocess_util` shim).
- Rationale: Same bug class — codeguide's [resolve.py:95](plugins/codeguide/scripts/resolve.py#L95) calls `resolve_path("codeguide", toplevel)` with the cwd's git toplevel. From a worktree, the codeguide-anchor lookup also returns the wrong sibling. Identical-twin rule on `_sibling.py` already requires lockstep change; bundling the wrapper-level fix in the same task keeps the two plugins aligned and avoids a second drain.
- Rejected:
  - Defer codeguide to a follow-up task — splits an obvious-pair fix across two task drains; adds a sync hazard if mill lands first and codeguide lags.
  - Test-only fix in codeguide (assert the bug exists, fix later) — tests with no production fix are noise.

### config-overrides-retained

- Decision: Keep `paths.wiki:` (in `.millhouse/config.local.yaml`) and `spawn.worktrees_dir:` (in `.millhouse/config.local.yaml` or wiki `config.yaml`) as supported configuration knobs. Do NOT remove either as part of this task.
- Rationale: Both are legitimately useful for non-default layouts: `paths.wiki:` for placing the wiki on a separate volume; `spawn.worktrees_dir:` for sharing one worktrees container across multiple repos. The walk-up makes the *default* sibling resolution correct from any worktree; the overrides remain explicit-opt-in. Removing them would be a behaviour-breaking change unrelated to fixing the bug class.
- Rejected:
  - Remove `paths.wiki:` (it was added as a bug-1 workaround) — non-trivial to confirm no existing operator config relies on it, and the override has documented utility outside the bug-1 scenario.
  - Remove both — even more disruptive; orthogonal to this audit.

### sequencing-vs-container-restructure

- Decision: Land worktree-sibling-audit before container-restructure.
- Rationale: The bug is causing concrete misbehaviour today (mill-merge in-place misclassification under default config). Container-restructure changes layout (`hub/` → `wts/<repo>/`); the walk-up mechanism is layout-agnostic — it returns the main worktree root from any layout — so container-restructure inherits a correct sibling resolver rather than working around a broken one. Inverting the order would force container-restructure to re-do the walk-up audit on a moving layout.
- Rejected:
  - After container-restructure — defers a live bug behind a larger refactor.
  - Concurrent — adds merge-conflict surface across both tasks.

### test-strategy

- Decision: Unit tests with mocked `_subprocess_util.run` for the walk-up helper itself; one new integration test that synthesises a real `git init` + `git worktree add` fixture and asserts every affected resolver returns identical paths from main vs from worktree.
- Rationale: Existing pattern (`test-paths.py`, `test-inplace.py`) already mocks subprocess and uses `tempfile.TemporaryDirectory`; the unit suite stays fast. Real-git behaviour (`--git-common-dir` semantics, the relative-vs-absolute path quirk) only shows up against a real `git worktree`, which is what the integration test covers. Existing integration test `test-spawn.py` already runs `git init` against `tempfile`-based fixtures, so the infrastructure is reusable.
- Rejected:
  - Mock-only — would not catch a future change to `--git-common-dir` semantics or a `git`-version-specific quirk.
  - Real-git everywhere — too slow for the fast unit feedback loop.

## Technical context

### Files touched

**Mill (production):**
- [plugins/mill/scripts/_paths.py](plugins/mill/scripts/_paths.py) — add `resolve_main_worktree_root(git_root)`; update `resolve_wiki_path` and `resolve_worktrees_dir` to call it.

**Codeguide (production):**
- [plugins/codeguide/scripts/resolve.py](plugins/codeguide/scripts/resolve.py) — add `_resolve_main_worktree_root(toplevel)` helper; update `_sibling_anchor_default(toplevel)` to walk up before calling `_sibling.resolve_path`.

**Mill (tests):**
- [plugins/mill/unit_tests/test-paths.py](plugins/mill/unit_tests/test-paths.py) — add tests for `resolve_main_worktree_root` (mocked subprocess: hub-form, worktree-form, error path) and for `resolve_wiki_path`/`resolve_worktrees_dir` walking up before resolving.
- [plugins/mill/integration_tests/test-worktree-sibling-resolution.py](plugins/mill/integration_tests/test-worktree-sibling-resolution.py) — NEW. `git init` + `git worktree add` against `tempfile`; assert `resolve_wiki_path(hub_root) == resolve_wiki_path(worktree_root)` and same for `resolve_worktrees_dir`.

**Codeguide (tests):**
- None. The `codeguide` plugin has no unit-test scaffold (no `plugins/codeguide/unit_tests/` directory) and is intentionally not getting one in this task. Codeguide regression coverage is provided by the new mill integration test, which exercises `codeguide.resolve._sibling_anchor_default` against a real `git worktree` fixture from both main-worktree and child-worktree cwd.

### Touched call sites (no inline edit; they pick up the fix transparently)

These are listed for review-context only — none of them need direct edits, since `resolve_wiki_path`/`resolve_worktrees_dir` are the wrappers that change:

- `resolve_wiki_path` callers: mill-abandon.py:50, mill-add.py:126, mill-cleanup.py:404, mill-claim.py:165, mill-color.py:88, mill-inspect.py:44, mill-list.py:38, mill-spawn.py:107, mill-status.py:23, mill-terminal.py:43, mill-vscode.py:91, mill-worktree.py:101, mill-worktree.py:273.
- `resolve_worktrees_dir` callers: _inplace.py:66, mill-cleanup.py:203, mill-spawn.py:155, mill-terminal.py:48, mill-vscode.py:96, mill-worktree.py:52.
- `_sibling_anchor_default` caller: codeguide/scripts/resolve.py:116 (inside `resolve()`).

### Reusable shared helpers

- `_subprocess_util.run` (mill) — already used everywhere for `git` subprocesses; reuse for the walk-up.
- The existing `tempfile.TemporaryDirectory()` + `Path(tmp) / "hub"` pattern in `test-paths.py` and `test-inplace.py` — extend it for the new unit tests.
- `plugins/mill/integration_tests/test-spawn.py` — existing example of a real-`git` integration test against tempfile fixtures; mirror its setup for the new `test-worktree-sibling-resolution.py`.

### Verified `git rev-parse --git-common-dir` semantics

Confirmed against `c:\Code\millhouse`:

```
git -C /c/Code/millhouse/hub                    rev-parse --git-common-dir → ".git"
git -C /c/Code/millhouse/worktrees/<slug>       rev-parse --git-common-dir → "C:/Code/millhouse/hub/.git"
```

Helper logic relies on this: relative output → resolve against `git_root` → `.parent`; absolute output → already correct → `.parent`.

### Identical-twin invariant

`plugins/mill/scripts/_sibling.py` and `plugins/codeguide/scripts/_sibling.py` are byte-for-byte copies (modulo a single docstring sentence). This task does NOT change `_sibling.py` — only the wrapper layer above it — so the identical-twin contract is unaffected. If a reviewer suggests pushing the walk-up *into* `_sibling.py`, defer per `walk-up-mechanism-location`.

## Constraints

- All path resolution goes through `_paths.py` (mill) — established invariant in [CLAUDE.md](CLAUDE.md) `## Path invariants`. New walk-up helper goes there, not into `mill-*.py` CLI scripts.
- Junctions are IDE/terminal convenience only — never resolve via `.millhouse/wiki`. The walk-up uses real git data only.
- Plugin scripts reference `${CLAUDE_PLUGIN_ROOT}`, never the source repo. The walk-up helper takes a `Path` argument and uses no plugin-relative paths, so this constraint is satisfied trivially.
- Tests must not require a real `claude` CLI; integration tests may invoke real `git`. Pattern matches existing `test-spawn.py`.

## Testing

### Unit tests (fast; mocked subprocess)

**`test-paths.py` additions** — exercise `resolve_main_worktree_root`:

- Hub-form path: mocked `_subprocess_util.run` returns `(returncode=0, stdout=".git\n")`; assert helper returns `git_root` (the input).
- Worktree-form path: mocked `_subprocess_util.run` returns absolute `<hub>/.git`; assert helper returns `<hub>` regardless of the `git_root` argument.
- Failure path: mocked `_subprocess_util.run` returns `returncode=1`; assert `SystemExit` with stderr included in the message.
- Trailing whitespace and CRLF tolerance on `--git-common-dir` output (Windows line endings).

**`test-paths.py` additions** — exercise the wrapper composition:

- `resolve_wiki_path(<worktree_root>)` with mocked `resolve_main_worktree_root` returning `<hub_root>` → assert result equals `resolve_path("wiki", <hub_root>)`. (Hub-form and prefix-form variants.)
- `resolve_worktrees_dir(cfg, <worktree_root>)` same shape — both with `cfg["spawn"]["worktrees_dir"]` set (override path; walk-up still happens for the token substitution context) and unset (sibling default).
- The `paths.wiki:` override path should still win over the walk-up: mocked walk-up plus a config override → override wins.

**Codeguide unit tests:** none — `codeguide` plugin has no unit-test scaffold and is not getting one in this task. The integration test below provides codeguide regression coverage.

### Existing unit-test impact (mandatory updates)

Adding `resolve_main_worktree_root` unconditionally at the top of `resolve_wiki_path` / `resolve_worktrees_dir` breaks every existing test in `test-paths.py` that uses a plain `mkdir`-only fixture (no `git init`). On the unfixed tempfile-only fixtures, `git rev-parse --git-common-dir` returns `returncode=1` and the wrappers raise `SystemExit`.

Every existing test in `test-paths.py` that calls `resolve_wiki_path(...)` or `resolve_worktrees_dir(...)` MUST be updated to patch the walk-up so the test stays pure (no real `git` subprocess):

```python
from unittest.mock import patch

with patch("_paths.resolve_main_worktree_root", return_value=hub):
    got = _paths.resolve_wiki_path(hub)
```

Specific call sites to patch (verified — these all use `tempfile` + `mkdir` and would fail post-fix):
- `test-paths.py:30–36` — hub-form default.
- `test-paths.py:38–44` — prefix-form default.
- `test-paths.py:46–54` — absolute `paths.wiki:` override.
- `test-paths.py:56–64` — relative `paths.wiki:` override.
- `test-paths.py:66–73` — empty `paths:` block fall-through.
- `test-paths.py:75–82` — no `paths:` key fall-through.
- `test-paths.py:84–96` — malformed YAML propagation.

The existing `test-inplace.py` already mocks `resolve_worktrees_dir` directly (see [test-inplace.py:49,67,87,108](plugins/mill/unit_tests/test-inplace.py#L49)) so it bypasses the walk-up entirely — no changes needed there. Plan writer must verify this assumption when scoping batches.

New tests for `resolve_main_worktree_root` itself mock `_subprocess_util.run` (one level deeper); the walk-up wrapper tests mock `resolve_main_worktree_root` (one level shallower). Both layers must be present so each function is tested in isolation.

### Integration test (slow; real git)

**`integration_tests/test-worktree-sibling-resolution.py`** — NEW.

Setup:
1. `tempfile.TemporaryDirectory` → `<tmp>/hub` and `<tmp>/wiki` (sibling-form fixture).
2. `git init` in `<tmp>/hub`, initial commit on `main`.
3. `git -C <tmp>/hub worktree add <tmp>/worktrees/feat feat-branch`.

Assertions:
- `resolve_wiki_path(<tmp>/hub)` == `<tmp>/wiki`.
- `resolve_wiki_path(<tmp>/worktrees/feat)` == `<tmp>/wiki` (this is the regression guard — fails on the unfixed code).
- `resolve_worktrees_dir({}, <tmp>/hub)` == `<tmp>/worktrees`.
- `resolve_worktrees_dir({}, <tmp>/worktrees/feat)` == `<tmp>/worktrees`.
- `codeguide.resolve._sibling_anchor_default(<tmp>/hub)` == `<tmp>/codeguide`.
- `codeguide.resolve._sibling_anchor_default(<tmp>/worktrees/feat)` == `<tmp>/codeguide` (codeguide regression guard).

Repeat the wiki/worktrees-dir/codeguide-anchor assertions with prefix-form fixture (`<tmp>/foo` instead of `<tmp>/hub`, expecting `<tmp>/foo.wiki`, `<tmp>/foo.worktrees`, `<tmp>/foo.codeguide`).

Cleanup: `tempfile.TemporaryDirectory` handles teardown; emit `git worktree remove --force` first if `git worktree list --porcelain` shows the worktree still tracked, to keep `tempfile.cleanup` from tripping on locked refs on Windows.

### TDD candidates

- `_paths.resolve_main_worktree_root` — pure subprocess-driven function with deterministic outputs given mocked input. Write the unit tests first; implementation falls out.

The wrapper changes (`resolve_wiki_path`, `resolve_worktrees_dir`, codeguide's `_sibling_anchor_default`) are simple enough that test-after is fine; the integration test is the durable guard for all three (mill wrappers + codeguide anchor).

## Q&A log

- **Q:** Where does the walk-up live — inside `_sibling.resolve_path`, in a wrapper helper, or per-call-site? **A:** Wrapper helper in `_paths.py` (mill) and `resolve.py` (codeguide). Keeps `_sibling.py` a pure transform and preserves the identical-twin contract.
- **Q:** Should the bug-1 escape hatches (`paths.wiki:`, `spawn.worktrees_dir:`) be removed? **A:** No — they remain legitimate overrides for non-default layouts. The walk-up makes the default correct; the overrides stay explicit-opt-in.
- **Q:** Should codeguide be fixed in this task or deferred? **A:** Same task. Same bug class, same mechanism, identical-twin module already requires lockstep handling.
- **Q:** Mock-only or real-git tests? **A:** Both. Mocks for unit-suite speed (`test-paths.py` only — codeguide has no unit-test scaffold); one new integration test against real `git init`/`git worktree add` as the regression guard for mill wrappers AND codeguide's anchor helper.
- **Q:** Should codeguide get a unit test for the new walk-up helper? **A:** No — codeguide has no unit-test scaffold and is not getting one in this task. The integration test (which exercises real `git worktree`) covers codeguide regression.
- **Q:** What happens to the existing `test-paths.py` tests after the walk-up lands? **A:** They break (the tempfile-only fixtures aren't real git repos, so `git rev-parse --git-common-dir` fails). Plan must update every existing `resolve_wiki_path` / `resolve_worktrees_dir` test to patch `_paths.resolve_main_worktree_root` so the tests stay pure. `test-inplace.py` already mocks `resolve_worktrees_dir` and is unaffected.
- **Q:** What does the audit-test assert? **A:** That `resolve_wiki_path` and `resolve_worktrees_dir` return identical paths whether called from the main worktree or from a child worktree, against a real-`git` fixture in both hub-form and prefix-form layouts.
- **Q:** Land before or after container-restructure? **A:** Before. Live bug today; walk-up is layout-agnostic so container-restructure inherits the fix.
- **Q:** Did bug 1 actually use a walk-up mechanism that this task generalises? **A:** No — bug 1 only added a config-override escape hatch (`paths.wiki:`) plus `slug`/`branch` fields in `status.md`. The walk-up is new in this task; the proposal's wording ("apply the bug-1 fix mechanism") is misleading and is corrected here.
