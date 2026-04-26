# Batch: mill-claim-multiselect

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: mill-claim-multiselect
cards: 4
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [spawn-core]
```

## Batch Scope

Ships the new `mill-claim` entrypoint AND the multi-select picker that both `mill-spawn` and `mill-claim` use. Adds the dirty-tree numbered prompt to `mill-claim`. After this batch, the user can `python plugins/mill/scripts/mill-claim.py` from the hub to claim a task in cwd, with branch checkout via `git checkout -b`, no new worktree.

External interface for downstream batches:

- `mill-claim.py` (entrypoint).
- `_spawn_core.pick_task_single_or_multi(tasks, slug=None) -> (mode, picked, candidates)` — extends Card 8's `pick_task_single`. `mode` is `"single"`, `"multi"`, or `"empty"`; `picked` is one `Task` or a list of `Task`. The `--slug` short-circuit and `[s]` fast-path remain single-only; multi only fires from the numbered prompt.
- `_spawn_core.multi_select_groom_then_claim(wiki_path, source_slugs, merged_title, merged_slug, merged_body, has_proposal=False) -> Task` — single wiki transaction: read Home.md → `_tasks_md.remove_entry` per source slug → `_tasks_md.append_entry` for the merged entry → regenerate sidebar → commit+push under the wiki lock. Returns the merged `Task` parsed from the new Home.md.
- `_spawn_core.detect_inplace(active_data, git_root) -> bool` — used by Batch 05. Returns `True` when `active_data["branch"] == <current branch in git_root>` AND there is no `<container>/worktrees/<slug>/` directory.

Batch-local decisions:

- The "carry uncommitted changes onto the new branch" option (B2 option 2) maps to `git checkout -b <branch>` with no stash — git carries dirty changes onto the new branch by default.
- The "stash and restore" option (B2 option 1) uses `git stash push -m "mill-claim stash before <slug>"` → `git checkout -b <branch>` → `git stash pop` (restoring on the new branch).
- The "abort" option exits 1 with no side effects. Print a clear message.
- The merged-body assembly in `multi_select_groom_then_claim` is plain string concatenation — the script does not consult an LLM. The user (frontend Claude session) drafts the body in chat; the script reads it from stdin one line per source-bullet, terminated by an empty line. Format per bullet: `- (from <source-slug>) <one-line summary>`. The user can also type a plain multi-line body; the script accepts everything until a single line containing `END` is read on stdin.
- Slug validation in the multi-select prompt: re-prompt on bad slug; abort after 3 bad attempts.

## Cards

### Card 10: `_spawn_core.pick_task_single_or_multi` + multi-select prompt

- **Reads:** `plugins/mill/scripts/_spawn_core.py` (Card 8 just landed), `plugins/mill/scripts/_tasks_md.py` (slug regex), `plugins/mill/unit_tests/test-spawn-core.py`.
- **Modifies:** `plugins/mill/scripts/_spawn_core.py`, `plugins/mill/unit_tests/test-spawn-core.py`.
- **Creates:** none.
- **Requirements:**
  1. Add `pick_task_single_or_multi(tasks, slug=None) -> tuple[str, Task | list[Task] | None, list[Task]]`. Return shape:
     - `("single", picked_task, [])` — single-select via `--slug`, `[s]` fast-path, OR numbered-prompt single number.
     - `("multi", [task_a, task_b, ...], [])` — numbered-prompt with comma-separated input.
     - `("empty", None, [])` — no candidates.
  2. The numbered prompt now accepts:
     - `1` (single), `1, 3` (multi), `1,3,4` (multi).
     - Any non-numeric → re-prompt up to 3 times before returning `("empty", None, [])`-style abort (or raise — pick `ValueError` on max retries; main() converts to SystemExit).
     - Indices out of range → re-prompt with the same retry logic.
     - De-duplicate selections silently (`1, 1` → one entry).
  3. Add `multi_select_groom_then_claim(wiki_path, source_slugs, merged_title, merged_slug, merged_body, has_proposal=False) -> Task`:
     - Acquire wiki lock.
     - Read Home.md.
     - For each source slug in order: `text = _tasks_md.remove_entry(text, slug)`.
     - `text = _tasks_md.append_entry(text, merged_slug, merged_title, merged_body, has_proposal=has_proposal)`.
     - `text = _tasks_md.claim(text, merged_slug)` — mark `[active]` so the standard claim flow already saw the entry as active.
     - Write Home.md, regenerate sidebar.
     - Commit message: `f"task: groom-and-claim {len(source_slugs)}->1 ({merged_slug}; absorbed {', '.join(source_slugs)})"`.
     - Release lock.
     - Re-parse the new Home.md, return the merged `Task` from `_tasks_md.parse(updated_text)` whose slug == `merged_slug`.
  4. Add `detect_inplace(active_data: dict, git_root: Path) -> bool`:
     - `active_data` is `_active.read_all(mill_dir)` (mill_dir derived by caller).
     - Compute current branch via `_subprocess_util.run(["git", "-C", str(git_root), "rev-parse", "--abbrev-ref", "HEAD"])`.
     - If `active_data["branch"] != current_branch` → return `False`.
     - Compute `worktree_path = container / "worktrees" / active_data["slug"]` where `container = git_root.parent`. Also resolve via `_resolve_worktrees_dir`-equivalent if config has an override; for simplicity, accept that `detect_inplace` returns False whenever a directory at `<container>/worktrees/<slug>` exists, regardless of override (consequence: a user with a custom worktrees-dir AND in-place semantics gets a false-negative detection — document this gotcha in the docstring; Batch 05 reads the same config and does the override-aware check there).
     - If `worktree_path.exists()` → return `False`.
     - Else → return `True`.
  5. Tests in `test-spawn-core.py`:
     - `pick_task_single_or_multi` returns `single` for one number, `multi` for `1, 3`.
     - Multi de-dup: `1, 1, 2` → `[task1, task2]`.
     - Out-of-range first attempt then valid → returns valid; uses retry path.
     - Three bad attempts → `ValueError`.
     - `multi_select_groom_then_claim` against a fixture wiki with three tasks: removes all three, appends a merged entry marked `[active]`, parse confirms one entry remains. Sidebar regenerated. Commit message format matches.
     - `detect_inplace` returns True when branch matches + no worktree dir.
     - `detect_inplace` returns False when branch differs.
     - `detect_inplace` returns False when worktree dir exists.
- **Commit:** `feat(spawn-core): add multi-select picker and groom-then-claim transaction`

### Card 11: `mill-claim.py` entrypoint (single-select path)

- **Reads:** `plugins/mill/scripts/mill-spawn.py` (refactored shape from Card 9), `plugins/mill/scripts/_spawn_core.py` (Cards 8 + 10), `plugins/mill/scripts/_active.py`, `plugins/mill/scripts/_paths.py`, `plugins/mill/scripts/_subprocess_util.py`, `plugins/mill/scripts/_wiki.py` (for `sync_pull` / `read_junctions`).
- **Modifies:** none.
- **Creates:** `plugins/mill/scripts/mill-claim.py`, `plugins/mill/unit_tests/test-mill-claim.py`.
- **Requirements:**
  1. Top-level docstring + flow:

     ```
     Flow:
       1. Resolve git_root and wiki_path via _paths.
       2. wiki.sync_pull.
       3. Parse Home.md; pick_task_single_or_multi(tasks, slug=args.slug).
       4. (Multi-select branch — Card 12 lands the body; Card 11 raises NotImplementedError on multi for now.)
       5. Claim the slug in the wiki.
       6. Capture parent branch via _spawn_core.capture_parent_branch(git_root).
       7. Build branch_name from spawn.branch_prefix + slug.
       8. Pre-flight: check working tree status. If dirty, prompt user (numbered) for stash/carry/abort.
       9. git checkout -b <branch_name>.
      10. (If stash: git stash pop after checkout.)
      11. Recreate .active junction → wiki/active/<slug>/.
      12. Write active marker via _spawn_core.write_active_marker(mill_dir, ...).
      13. Write status.md via _spawn_core.write_initial_status(...).
      14. Print the trio: Branch / Status / (no worktree path — say "in-place").
     ```

  2. CLI args via argparse: `--slug <slug>` (skip picker), `--dry-run` (print decisions, no changes). Match `mill-spawn.py`'s flag style for muscle memory.
  3. Dirty-tree prompt body (helper function, kept private to `mill-claim.py` for now — promote to `_spawn_core` only if Batch 05 needs it; otherwise leave here):

     ```
     Working tree has uncommitted changes. What should mill-claim do?
       1) Stash, create branch, then unstash on the new branch (Recommended)
       2) Carry the changes onto the new branch (no stash)
       3) Abort
     >
     ```

     Read input until a valid single number 1/2/3. Re-prompt up to 3 times. On abort or max-retries: exit 1.
  4. mill_dir = `git_root / ".millhouse"` (the cwd's hub `.millhouse/`, NOT a per-worktree one).
  5. The "no `--slug`" path with multi-select picker raises `NotImplementedError("multi-select lands in Card 12")` — Card 11 only ships single-select. This keeps the card boundary clean.
  6. Tests in `test-mill-claim.py`:
     - Top-level smoke import.
     - With mocked `_spawn_core` functions and a tempdir git repo: `main(["--slug", "foo", "--dry-run"])` exits 0 and prints expected dry-run lines.
     - With mocked `_spawn_core`, full main flow against a tempdir wiki + git repo: branch is created via `git checkout -b`; `write_active_marker` called; `write_initial_status` called; `recreate_active_junction` called.
     - Dirty-tree path: simulate dirty tree by writing a tracked file's content; mock `input` to return `"3"` (abort); main exits 1.
     - Dirty-tree path option `1`: mock `input` to return `"1"`; assert `git stash` was invoked (via mocking `_subprocess_util.run`).
- **Commit:** `feat(mill-claim): new in-place claim entrypoint (single-select)`

### Card 12: Multi-select integration in mill-claim AND mill-spawn

- **Reads:** `plugins/mill/scripts/mill-claim.py` (Card 11), `plugins/mill/scripts/mill-spawn.py` (Card 9 refactored), `plugins/mill/scripts/_spawn_core.py` (Cards 8 + 10).
- **Modifies:** `plugins/mill/scripts/mill-claim.py`, `plugins/mill/scripts/mill-spawn.py`.
- **Creates:** none.
- **Requirements:**
  1. In both `mill-claim.py` and `mill-spawn.py`, after `pick_task_single_or_multi` returns, branch on `mode`:
     - `single`: existing flow.
     - `empty`: print the existing "No pickable tasks" message and exit 0.
     - `multi`: NEW path described below; then continue with the merged Task as if it were a single-select.
  2. Multi path (helper function, lives in `_spawn_core.py` as `prompt_merged_entry(source_tasks) -> tuple[str, str, str, bool]` returning `(merged_title, merged_slug, merged_body, has_proposal)`):
     - Print to stderr: the source tasks' titles + first-3-lines-of-body excerpts.
     - Prompt on stdin: `Merged title: ` (free-text; non-empty required, re-prompt 3x).
     - Prompt on stdin: `Merged slug: ` (validate against `[a-z][a-z0-9-]*`, re-prompt 3x).
     - Prompt on stdin: `Extract to proposal? (y/N): ` — `y` sets `has_proposal=True` and the body is written to `<wiki>/proposal-<slug>.md` instead of inline. Default no.
     - Prompt for body: print `Merged body (one line per bullet, terminate with single line "END"):` then read lines until `END`. Body is the joined lines (preserve user formatting; no auto-bullet). If `has_proposal=True`, the Home.md body line is `See [proposal-<slug>.md](proposal-<slug>.md).` and the proposal file gets the typed body.
     - Validate: at minimum the title and slug must be present. Body MAY be empty.
  3. After `prompt_merged_entry`: call `_spawn_core.multi_select_groom_then_claim(wiki, source_slugs, merged_title, merged_slug, body_for_home, has_proposal)`.
  4. If `has_proposal=True`, ALSO write the proposal file in the same wiki transaction. Extend `multi_select_groom_then_claim`'s signature to optionally accept a `proposal_body` kwarg; when set, `proposal-<slug>.md` is created under `wiki_path` and added to the same `_wiki.write_commit_push` paths list.
  5. After `multi_select_groom_then_claim` returns the merged Task, the rest of the flow proceeds as single-select on that slug — mill-spawn creates the worktree, mill-claim does `git checkout -b`. NO double-claim: `multi_select_groom_then_claim` already calls `_tasks_md.claim(text, merged_slug)`, so the existing `_spawn_core.claim_in_wiki` step must be SKIPPED in multi mode. Add a `skip_claim=False` kwarg to the standard flow function or branch on `mode` at the call site; pick branching at the call site for clarity.
  6. Add tests for `prompt_merged_entry` in `test-spawn-core.py` (mock stdin via `monkeypatch.setattr("sys.stdin", io.StringIO(...))`). Add an integration-shape test in `test-mill-claim.py` for the full multi path against a fixture wiki + git repo.
- **Commit:** `feat(spawn,claim): wire multi-select groom-and-claim into both entrypoints`

### Card 13: mill-claim — finalize dirty-tree handling + integration test

- **Reads:** `plugins/mill/scripts/mill-claim.py` (Cards 11, 12). Note: implementer should run `Glob plugins/mill/integration_tests/test-claim*.py` to check for an existing claim integration test before creating new ones.
- **Modifies:** `plugins/mill/scripts/mill-claim.py` (only if Cards 11/12 left rough edges).
- **Creates:** `plugins/mill/integration_tests/test-mill-claim.py`.
- **Requirements:**
  1. Polish the dirty-tree prompt to use the canonical numbered-list format from `mill:conversation`:

     ```
     Working tree has uncommitted changes. What should mill-claim do?
       1) Stash, create branch, then unstash on the new branch (Recommended)
       2) Carry the changes onto the new branch (no stash)
       3) Abort
     >
     ```

     Confirm exact whitespace/format.
  2. Stash failure handling: if `git stash push` succeeds but `git stash pop` fails after checkout (merge conflict on restore), print a clear error: `Stash created but pop failed. Stash list: <output of git stash list>. Resolve manually.` Exit 1 BUT do NOT roll back the branch creation — the branch is already there and the stash still exists.
  3. Integration test in `plugins/mill/integration_tests/test-mill-claim.py`:
     - Use `.scratch/test-mill-claim-<id>/` as a tempdir holding a real bare wiki repo + a real working hub clone. Initialise via `git init --bare wiki.git` then clone into `wiki/`, seed `Home.md` with one task entry, commit, push.
     - Run the actual `mill-claim.py` as a subprocess (`subprocess.run([sys.executable, "plugins/mill/scripts/mill-claim.py", "--slug", "foo"], cwd=hub_path, env={**os.environ, "PYTHONPATH": "plugins/mill/scripts"})`).
     - Assert: branch `foo` exists locally, `<hub>/.millhouse/active.slug.md` exists with slug=foo, `<wiki>/active/foo/status.md` exists, sidebar regen landed, single commit on the wiki for the claim, Home.md shows `[foo] [active]`.
     - Skip the multi-select integration test for now — the `prompt_merged_entry` interactive prompt is hard to exercise from a non-PTY subprocess. Add a `# TODO(integration): multi-select integration test pending PTY harness` comment and rely on the unit-level test for multi.
- **Commit:** `test(mill-claim): integration test for in-place single-select claim`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-spawn-core.py`, `test-mill-claim.py`, `test-mill-spawn.py`, and the existing helper tests. The integration test under `plugins/mill/integration_tests/` is not part of the batch `verify:` — integration tests are run on demand. Manual smoke: from this hub, after the batch lands, run `python plugins/mill/scripts/mill-claim.py --dry-run --slug some-future-slug` to confirm the dry-run path works.
