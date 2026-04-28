# Worktree-context fix audit for `_sibling.resolve_path` callers — background

## Why

Bug 1 (`mill-merge-parent-fallback`, merged 2026-04-28) fixed one instance of a wider bug class: `_paths.resolve_wiki_path` was resolving the wiki sibling off the WORKTREE's git_root (e.g. `<container>/worktrees/<slug>/`) instead of the main worktree's repo root (`<container>/hub/` or wherever main lives). Result: sibling resolution returned bogus paths like `<container>/worktrees/<slug>.wiki` that didn't exist.

The bug-1 fix was narrow — it patched the wiki-path resolver but did not generalize to every other caller of `_sibling.resolve_path` in the codebase.

Issue #52 surfaced the next instance of the bug class: `_inplace.is_inplace` calls `_sibling.resolve_path("worktrees", git_root)` from the same worktree-rooted git_root. Same wrong sibling path. `_inplace` then misreads "no worktree dir for this slug" as evidence we're in-place, returns `mode=inplace`, and would steer mill-merge down the wrong branch entirely.

Root cause is consistent: anywhere we resolve a sibling path off `git_root` without first walking up to the main worktree, the resolution will silently give wrong results when called from a worktree context.

## What needs to happen

### 1. Audit all callers of `_sibling.resolve_path`

`grep -rn "_sibling.resolve_path\|sibling.resolve_path" plugins/mill/scripts/` and look at:

- Every call site
- What the call returns (a sibling directory: wiki, worktrees, codeguide, etc.)
- Whether it's invoked from a context that could be a worktree's git_root

Likely callers (from the bug-1 + #52 evidence):

- `_paths.resolve_wiki_path` — already fixed by bug 1
- `_inplace.is_inplace` — known broken (#52)
- `_paths.resolve_worktrees_dir` — same shape, probably broken
- `_paths.resolve_codeguide_path` (if exists) — same shape, probably broken
- Any helper in mill-spawn / mill-cleanup / mill-status that resolves siblings off `git_root`

### 2. Apply the bug-1 fix mechanism

The bug-1 fix walks up to the main worktree using `git rev-parse --git-common-dir` before resolving siblings. The mechanism is already in the codebase from bug 1 — extract it to a helper if not already done, and route every sibling-resolution call through it.

Probable implementation: add a `_paths.resolve_main_worktree_root(git_root)` helper that:

- Calls `git -C <git_root> rev-parse --git-common-dir` → returns `<container>/hub/.git` (or `<container>/wts/<repo>/.git` after container-restructure)
- The parent of `--git-common-dir`'s result is the main worktree's root
- Hand THAT root to `_sibling.resolve_path` in every caller

Update every `_sibling.resolve_path(role, git_root)` call site to use `_sibling.resolve_path(role, resolve_main_worktree_root(git_root))` instead — OR change `_sibling.resolve_path` itself to do the walk internally.

### 3. Test coverage

Add a test that synthesizes a worktree layout and asserts every sibling-resolver returns the SAME path whether called from main or from a worktree. This makes future bug-class regressions catch-able.

## Open questions

- Should `_sibling.resolve_path` itself do the walk-up, or should every caller wrap it? Wrapping is more explicit but requires updating N call sites; auto-walk inside the resolver is one change but hides the magic. Likely **auto-walk** — there's no use case where a caller WANTS the worktree-rooted resolution.

- Container-restructure (separate task) changes the layout fundamentally (`wts/<repo>/` instead of `hub/`). Should worktree-sibling-audit land BEFORE container-restructure (so the audit covers today's layout, then container-restructure adapts) OR AFTER (so we audit the final layout)? Likely **before** — the bug exists today and is causing incorrect behavior right now (mill-merge in-place misclassification).

- Should bug 1's specific fix be re-examined to confirm it actually used the right mechanism (git-common-dir walk) and not some narrower wiki-only patch? If it used a narrow patch, the audit also fixes bug 1's fix.

## Related

- Bug 1 (`mill-merge-parent-fallback`) — narrowly fixed `_paths.resolve_wiki_path` for the same class of bug. Worktree-sibling-audit generalizes.
- Issue #42 — original report of `_paths.resolve_wiki_path` symptom
- Issue #47 — re-confirmation of #42 from bug-1 implementer thread
- Issue #52 — `_inplace.is_inplace` instance, the trigger for this audit task
- Container-restructure (separate task) — changes the worktree layout; this audit is a prerequisite for that task to land cleanly.

---

## Original GitHub issue (verbatim)

### Issue #52 — _inplace.is_inplace: same worktree-sibling-path bug class as #42/#47, applied to worktrees-dir resolution

**Labels:** bug

`_inplace.is_inplace` resolves the worktrees container directory via `_sibling.resolve_path("worktrees", git_root)` from the current `git_root`. When called from inside a worktree, `git_root` is the worktree's own toplevel — e.g. `C:\Code\millhouse\worktrees\mill-merge-parent-fallback`. Sibling resolution then yields `C:\Code\millhouse\worktrees\mill-merge-parent-fallback.worktrees`, which doesn't exist.

`_inplace.is_inplace` interprets "no worktree dir for this slug under <worktrees-dir>" as evidence that we're in in-place mode and returns `True` (mode=inplace). But this is plainly NOT in-place — `git worktree list` shows three worktrees: hub, gemini-tests, this one.

Going down the in-place branch in mill-merge would do the wrong thing: try to remove `.active`, leave the worktree directory intact, etc.

Same root cause as #42 / #47. Bug 1 (mill-merge-parent-fallback) just merged a fix for `_paths.resolve_wiki_path`'s instance of this bug, but the fix did not generalize to ALL callers of `_sibling.resolve_path` from a worktree context. `_inplace` is one such uncovered caller. Other callers may exist too — needs an audit.

Workaround: add `spawn.worktrees_dir:` to `.millhouse/config.local.yaml` to escape-hatch the bad sibling resolution.
