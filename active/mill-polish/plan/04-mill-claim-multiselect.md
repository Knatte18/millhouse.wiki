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
- `_spawn_core.pick_task_single_or_multi(tasks, slug=None) -> (mode, picked, candidates)` — extends Card 9's `pick_task_single`. `mode` is `"single"`, `"multi"`, or `"empty"`; `picked` is one `Task` or a list of `Task`. The `--slug` short-circuit and `[s]` fast-path remain single-only; multi only fires from the numbered prompt.
- `_spawn_core.multi_select_groom_then_claim(wiki_path, source_slugs, merged_title, merged_slug, merged_body, has_proposal=False, proposal_body=None) -> Task` — single wiki transaction: read Home.md → `_tasks_md.remove_entry` per source slug → `_tasks_md.append_entry` for the merged entry → mark merged entry `[active]` via `_tasks_md.claim` → regenerate sidebar → optionally write `proposal-<slug>.md` → commit+push under the wiki lock. Returns the merged `Task`.

Note: the earlier draft of this batch exposed `_spawn_core.detect_inplace` for Batch 05's use. Batch 05 now uses `_inplace.is_inplace` (config-aware) instead, so `detect_inplace` is not part of the external interface and must NOT be added to `_spawn_core.py`. Card 11 below is updated accordingly.

Batch-local decisions:

- "Carry uncommitted changes" maps to `git checkout -b <branch>` with no stash — git carries dirty changes onto the new branch by default.
- "Stash and restore" uses `git stash push -m "mill-claim stash before <slug>"` → `git checkout -b <branch>` → `git stash pop`.
- "Abort" exits 1 with no side effects.
- The merged-body assembly is plain string concatenation — the script does not consult an LLM. The user (frontend Claude session) drafts the body in chat; the script reads it from stdin until a single line `END`.
- Slug validation in the multi-select prompt: re-prompt on bad slug; abort after 3 bad attempts.

## Cards

### Card 11: `_spawn_core.pick_task_single_or_multi` + multi-select prompt

- **Reads:**
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/_tasks_md.py`
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
- **Modifies:**
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
- **Creates:** none
- **Requirements:**
  1. Add `pick_task_single_or_multi(tasks, slug=None) -> tuple[str, Task | list[Task] | None, list[Task]]`. Return shape: `("single", picked_task, [])`, `("multi", [task_a, task_b, ...], [])`, `("empty", None, [])`.
  2. Numbered prompt accepts `1`, `1, 3`, `1,3,4`. Non-numeric input → re-prompt up to 3 times, then `ValueError`. Out-of-range indices → re-prompt with the same retry logic. De-duplicate selections silently.
  3. Add `multi_select_groom_then_claim(wiki_path, source_slugs, merged_title, merged_slug, merged_body, has_proposal=False, proposal_body=None) -> Task`. Acquire wiki lock; read Home.md; for each source slug `text = _tasks_md.remove_entry(text, slug)`; `text = _tasks_md.append_entry(text, merged_slug, merged_title, merged_body, has_proposal=has_proposal)`; `text = _tasks_md.claim(text, merged_slug)`; write Home.md; regenerate sidebar. If `has_proposal=True` and `proposal_body` provided, also write `<wiki>/proposal-<slug>.md`. Commit message: `f"task: groom-and-claim {len(source_slugs)}->1 ({merged_slug}; absorbed {', '.join(source_slugs)})"`. Release lock. Re-parse new Home.md, return the merged `Task` whose slug == `merged_slug`.
  4. (REMOVED — earlier drafts added `_spawn_core.detect_inplace`. Batch 05's `_inplace.is_inplace` is the only in-place detector going forward; do NOT add `detect_inplace` to `_spawn_core.py`.)
  5. Tests: `pick_task_single_or_multi` returns `single` for one number, `multi` for `1, 3`. Multi de-dup `1, 1, 2` → `[task1, task2]`. Out-of-range first attempt then valid succeeds. Three bad attempts → `ValueError`. `multi_select_groom_then_claim` against fixture wiki with three tasks: removes all three, appends merged entry marked `[active]`, parse confirms one entry remains, sidebar regenerated, commit message format matches. With `has_proposal=True` + `proposal_body`, asserts `proposal-<slug>.md` written. (No tests for `detect_inplace` — function not added in this batch; in-place detection lives in `_inplace.is_inplace` from Batch 05.)
- **Commit:** `feat(spawn-core): add multi-select picker and groom-then-claim transaction`

### Card 12: `mill-claim.py` entrypoint (single-select path)

- **Reads:**
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/scripts/_wiki.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/mill-claim.py`
  - `plugins/mill/unit_tests/test-mill-claim.py`
- **Requirements:**
  1. Top-level docstring + flow: resolve `git_root` and `wiki_path` via `_paths`; `wiki.sync_pull`; parse Home.md; `pick_task_single_or_multi(tasks, slug=args.slug)`. Multi-select branch raises `NotImplementedError("multi-select lands in Card 13")` for now. On single, claim the slug in the wiki via `_spawn_core.claim_in_wiki`; capture parent branch; build `branch_name` matching `mill-spawn.py`'s convention: `branch_name = f"{branch_prefix}/{slug}" if branch_prefix else slug` (with `/` separator — NEVER bare concatenation). Pre-flight check working tree status (if dirty, prompt user numbered for stash/carry/abort); `git checkout -b <branch_name>`; if stash chosen, `git stash pop` after checkout; recreate `.active` junction via `_spawn_core.recreate_active_junction`; write active marker via `_spawn_core.write_active_marker`; write status.md via `_spawn_core.write_initial_status`. Print the trio: Branch / Status / "in-place".
  2. CLI args via argparse: `--slug <slug>` (skip picker), `--dry-run` (print decisions, no changes). Match `mill-spawn.py`'s flag style.
  3. Dirty-tree prompt body (helper kept private to `mill-claim.py` for now): print numbered options 1) Stash+restore (Recommended) 2) Carry 3) Abort; read input until valid 1/2/3; re-prompt up to 3 times; on abort or max-retries exit 1.
  4. `mill_dir = git_root / ".millhouse"`.
  5. Tests in `test-mill-claim.py`: top-level smoke import; with mocked `_spawn_core` functions and a tempdir git repo, `main(["--slug", "foo", "--dry-run"])` exits 0 and prints expected dry-run lines; full main flow against tempdir wiki + git: branch created via `git checkout -b`; `write_active_marker` called; `write_initial_status` called; `recreate_active_junction` called. Dirty-tree path: simulate dirty tree by writing a tracked file's content; mock `input` to return `"3"` (abort); main exits 1. Dirty-tree path option `1`: mock `input` to return `"1"`; assert `git stash` invoked.
- **Commit:** `feat(mill-claim): new in-place claim entrypoint (single-select)`

### Card 13: Multi-select integration in mill-claim AND mill-spawn

- **Reads:**
  - `plugins/mill/scripts/mill-claim.py`
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
  - `plugins/mill/unit_tests/test-mill-spawn.py`
  - `plugins/mill/unit_tests/test-mill-claim.py`
- **Modifies:**
  - `plugins/mill/scripts/mill-claim.py`
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
  - `plugins/mill/unit_tests/test-mill-spawn.py`
  - `plugins/mill/unit_tests/test-mill-claim.py`
- **Creates:** none
- **Requirements:**
  1. In both `mill-claim.py` and `mill-spawn.py`, after `pick_task_single_or_multi` returns, branch on `mode`. `single`: existing flow. `empty`: print "No pickable tasks" and exit 0. `multi`: NEW path described below; then continue with the merged Task as if it were a single-select.
  2. Multi path uses a new helper `_spawn_core.prompt_merged_entry(source_tasks) -> tuple[str, str, str, bool, str | None]` returning `(merged_title, merged_slug, body_for_home, has_proposal, proposal_body)`. The helper prints to stderr the source tasks' titles + first-3-lines-of-body excerpts; prompts on stdin: `Merged title:` (free-text, non-empty, re-prompt 3x); `Merged slug:` (validate against `[a-z][a-z0-9-]*`, re-prompt 3x); `Extract to proposal? (y/N):` — `y` sets `has_proposal=True`. Then prompts for the body: `Merged body (one line per bullet, terminate with single line "END"):` and reads lines until `END`. If `has_proposal=True`, `body_for_home = f"See [proposal-{slug}.md](proposal-{slug}.md)."` and `proposal_body` is the typed body; otherwise `body_for_home` is the typed body and `proposal_body=None`.
  3. After `prompt_merged_entry`: call `_spawn_core.multi_select_groom_then_claim(wiki, source_slugs, merged_title, merged_slug, body_for_home, has_proposal=has_proposal, proposal_body=proposal_body)`.
  4. Multi mode SKIPS the standard `_spawn_core.claim_in_wiki` call — `multi_select_groom_then_claim` already includes the claim. Branch on `mode` at the call site for clarity.
  5. Add tests for `prompt_merged_entry` in `test-spawn-core.py` (mock stdin via `monkeypatch.setattr("sys.stdin", io.StringIO(...))`). Add an integration-shape test in `test-mill-claim.py` for the full multi path against a fixture wiki + git repo (via mocks where the test can stand in).
- **Commit:** `feat(spawn,claim): wire multi-select groom-and-claim into both entrypoints`

### Card 14: mill-claim — finalize dirty-tree handling

- **Reads:**
  - `plugins/mill/scripts/mill-claim.py`
- **Modifies:**
  - `plugins/mill/scripts/mill-claim.py`
- **Creates:** none
- **Requirements:**
  1. Polish the dirty-tree prompt to use the canonical numbered-list format from `mill:conversation`: `1) Stash, create branch, then unstash on the new branch (Recommended)  2) Carry the changes onto the new branch (no stash)  3) Abort`.
  2. Stash failure handling: if `git stash push` succeeds but `git stash pop` fails after checkout (merge conflict on restore), print `Stash created but pop failed. Stash list: <output of git stash list>. Resolve manually.`. Exit 1; do NOT roll back the branch creation.
  3. Integration test deferred — leave a one-line `# TODO(integration): full mill-claim integration test pending PTY harness for the dirty-tree prompt` comment at the top of `mill-claim.py`. Do NOT create `plugins/mill/integration_tests/test-mill-claim.py` in this batch (would land outside the batch's `verify:` reach). Coverage of the in-place claim flow comes from unit-level tests added in Cards 12/12.
- **Commit:** `feat(mill-claim): finalize dirty-tree prompt + stash error handling`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-spawn-core.py`, `test-mill-claim.py`, `test-mill-spawn.py`, and the existing helper tests. The integration test under `plugins/mill/integration_tests/` is run on demand. Manual smoke: from this hub, after the batch lands, run `python plugins/mill/scripts/mill-claim.py --dry-run --slug some-future-slug` to confirm the dry-run path works.
