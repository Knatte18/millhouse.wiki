# Batch: state-on-worktree

```yaml
task: 11 — par-C — Container layout overhaul + cwd-as-hub everywhere + gitignore-split
batch: state-on-worktree
cards: 4
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [create-hub-links]
```

## Batch Scope

This batch moves task working state out of the wiki and onto the task branch in the worktree itself: `status.md`, `discussion.md`, `plan/`, and `reviews/` now live at the worktree root (`<wts>/<slug>/`), tracked by git on the task branch. The review subsystem (`_review_common.resolve_path` and the three review CLI scripts) switches its base-path resolution from "wiki + slug template" to "active worktree + worktree-relative template". `wiki/config.yaml` `paths:` block is updated to the worktree-relative shape so that `_review_common.resolve_path` reads the new templates. After this batch lands, a fresh `mill-spawn` writes status.md to the new worktree and commits it on the task branch — and review scripts read `discussion.md`, `plan/`, `reviews/` from the worktree, not the wiki. The cleanup-on-merge story (the `git rm -r reviews/ discussion.md plan/ status.md` commit before squash) is wired in batch 04 with the rest of `mill-merge` SKILL.md changes; no merge happens in this batch. Local decision diverging from shared: `_spawn_core.write_initial_status` now commits to the task branch in the new worktree, not to the wiki — this is a workflow shift, not just a path shift.

## Cards

### Card 11: `_spawn_core.write_initial_status` writes to worktree root + commits to task branch

- **Reads:**
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/scripts/millpy-spawn.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
  - `plugins/mill/unit_tests/test-millpy-spawn.py`
  - `wiki/active/container-restructure/discussion.md`
- **Modifies:**
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/millpy-spawn.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
  - `plugins/mill/unit_tests/test-millpy-spawn.py`
- **Creates:** none
- **Requirements:** Change `_spawn_core.write_initial_status`'s signature from `write_initial_status(wiki_path, slug, title, ts, parent_branch, branch)` to `write_initial_status(worktree_path, slug, title, ts, parent_branch, branch)`. The function now writes `status.md` directly at `worktree_path / "status.md"` (worktree root, NOT `worktree_path / ".millhouse" / "status.md"` — the file is git-tracked on the task branch). After writing, the function stages and commits the file ON THE TASK BRANCH inside the worktree: run `git -C <worktree_path> add status.md`, then `git -C <worktree_path> commit -m "spawn: init status for {slug}"`. Do NOT push — pushing the task branch is a separate operation handled later by mill-go or mill-merge (the wiki is no longer in the loop for this commit). The wiki commit-push call (`_wiki.write_commit_push(wiki_path, [status_rel], ...)`) is removed entirely from this function. Return the absolute path to the written status.md (still `<worktree_path>/status.md`). Update the millpy-spawn.py callsite to pass `worktree_path` instead of `wiki_path` and adjust the status-path log line. Tests in `test-spawn-core.py` use a temp git repo (initialised in the fixture) and assert: status.md exists at worktree root, `git log --oneline status.md` returns one commit with the expected message, and the file content matches the rendered template. Tests in `test-millpy-spawn.py` extend the spawn fixture to assert no status.md is written into the wiki for the new slug (the file under `wiki/active/<slug>/` does NOT appear).
- **Commit:** `refactor(spawn): write status.md to worktree root on task branch`

### Card 12: `_review_common.resolve_path` worktree-relative

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/unit_tests/test-review-common.py`
  - `wiki/active/container-restructure/discussion.md`
- **Modifies:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/unit_tests/test-review-common.py`
- **Creates:** none
- **Requirements:** Change `resolve_path(path_tmpl, slug, wiki_root)` to `resolve_path(path_tmpl, slug)`. The new body computes `container_path` internally via `_paths.resolve_main_worktree_root(Path.cwd()).parent`, then `active_worktree = _paths.resolve_active_worktree(container_path, slug)`, and returns `active_worktree / path_tmpl` after stripping any `<SLUG>` substitution from `path_tmpl` for backward-compat (templates after Card 14 don't contain `<SLUG>`, but the strip protects against half-deployed configs during a re-clone). Drop the `wiki_root` parameter and any reference to it in the docstring. The function still returns an absolute `Path` with no on-disk-existence check — the caller chooses to read or write. The slug parameter remains for forward-compatibility with future per-slug routing inside the worktree, even though the current templates don't substitute it. Tests in `test-review-common.py`: replace existing fixture-based tests with a tempfile fixture that creates `<container>/wts/<slug>/.millhouse/active.slug.md` and asserts `resolve_path("discussion.md", slug)` resolves to `<container>/wts/<slug>/discussion.md`; cover `plan/`, `reviews/`, and a hypothetical nested template like `reviews/r1/holistic.md`; cover the slug-mismatch error from `resolve_active_worktree`.
- **Commit:** `refactor(review-common): resolve_path returns worktree-relative path`

### Card 13: `_review_*.py` + `millpy-review-*.py` updated for new resolve_path

- **Reads:**
  - `plugins/mill/scripts/_review_discussion.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/scripts/millpy-review-discussion.py`
  - `plugins/mill/scripts/millpy-review-plan.py`
  - `plugins/mill/scripts/millpy-review-code.py`
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/unit_tests/test-review-discussion-flow.py`
  - `plugins/mill/unit_tests/test-review-plan-flow.py`
  - `plugins/mill/unit_tests/test-review-code-flow.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_discussion.py`
  - `plugins/mill/scripts/_review_plan.py`
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/scripts/millpy-review-discussion.py`
  - `plugins/mill/scripts/millpy-review-plan.py`
  - `plugins/mill/scripts/millpy-review-code.py`
  - `plugins/mill/unit_tests/test-review-discussion-flow.py`
  - `plugins/mill/unit_tests/test-review-plan-flow.py`
  - `plugins/mill/unit_tests/test-review-code-flow.py`
- **Creates:** none
- **Requirements:** Update every `resolve_path(...)` call inside the three `_review_*.py` backend modules to use the new two-arg signature (drop the trailing `wiki_root` argument). Update each module's `run(...)` signature: the `wiki_root` parameter stays in the signature ONLY where it is still used for OTHER purposes (e.g. constraints reading, lockfile paths) — drop it from each function that no longer needs it after this refactor. The three CLI scripts (`millpy-review-discussion.py`, `millpy-review-plan.py`, `millpy-review-code.py`) currently set `wiki_root = (mill_dir / "wiki").resolve()` from the junction — replace this with `wiki_root = _paths.resolve_wiki_path(Path.cwd())` if `wiki_root` is still passed to `_review_*.run(...)`; otherwise drop the variable. The `project_root = Path.cwd()` line stays. The CLI scripts must continue to accept zero positional args (per the existing argparse setup). Extend the three flow tests: instead of asserting review files land at `<wiki>/active/<slug>/reviews/...`, assert they land at `<container>/wts/<slug>/reviews/...`. Use the same tempfile fixture shape as Card 12. Note: this card depends on Card 14 (paths block update) for the new `paths:` shape to actually be in `wiki/config.yaml`; land Card 14 immediately after this one to avoid a half-deployed state where the code expects worktree-relative templates but the config still has `active/<SLUG>/discussion.md`.
- **Commit:** `refactor(review): drop wiki_root from resolve_path callers`

### Card 14: `wiki/config.yaml` `paths:` block worktree-relative

- **Reads:**
  - `wiki/config.yaml`
  - `wiki/active/container-restructure/discussion.md`
- **Modifies:**
  - `wiki/config.yaml`
- **Creates:** none
- **Requirements:** Replace the existing `paths:` block:
  ```yaml
  paths:
    discussion_file: active/<SLUG>/discussion.md
    plan_dir:        active/<SLUG>/plan/
    reviews_dir:     active/<SLUG>/reviews/
  ```
  with the worktree-relative shape:
  ```yaml
  paths:
    discussion_file: discussion.md
    plan_dir:        plan/
    reviews_dir:     reviews/
  ```
  No `<SLUG>` token in the new templates — the slug is consumed by `_paths.resolve_active_worktree(container_path, slug)` to pick the worktree, and the templates are joined onto that worktree path. The header comment above `paths:` must be updated: drop the line referencing `<SLUG>` substitution by `_review_common.resolve_path`, since the templates no longer contain `<SLUG>`. Other config blocks unchanged. Commit goes to the wiki repo via `_wiki.write_commit_push`.
- **Commit:** `chore(wiki-config): paths block becomes worktree-relative (drop <SLUG>)`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` — passes including the rewired flow tests in `test-review-*.py`. Implementer should land Card 13 and Card 14 in the same review round if practical; the flow tests work against a tempfile-synthesised wiki/config.yaml so they don't depend on the live wiki update, but a manual smoke-check after Card 14 (re-run a discussion review on a fresh slug) confirms end-to-end. After this batch, `_spawn_core.write_initial_status` writes status.md to the new worktree on the task branch and `_review_common.resolve_path` resolves discussion/plan/reviews paths to the worktree — but no scripts that READ state from the worktree exist yet (`millpy-status` etc. are still reading from wiki). That gap is closed in batch 04.
