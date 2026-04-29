# Batch: create-hub-links

```yaml
task: 11 — par-C — Container layout overhaul + cwd-as-hub everywhere + gitignore-split
batch: create-hub-links
cards: 5
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [foundation]
```

## Batch Scope

This batch ships the unified junction/hardlink creation path and wires it into `mill-spawn` and `mill-claim`. Net effect: every newly-spawned worktree gets `.millhouse/wiki`, `.others`, `.active`, AND `tasks.md` (the previously-skipped hardlink) — all from one helper, with a token-scope filter so the same helper works for the main worktree (no slug, skips slug-bearing entries) and for child worktrees (slug present, all entries created). `wiki/config.yaml` is updated atomically with the spawn/claim wiring (see Shared Decision: wiki/config.yaml change atomicity) so a fresh clone reading the new config produces the new junction targets immediately. Working state still lives in `wiki/active/<slug>/` after this batch — moving state onto the worktree is batch 03's job. The external interface this batch produces is `_setup.create_hub_links(target_root, wiki_path, tokens)`, which batches 03 and 04 use unchanged. Local decision diverging from shared: this batch writes wiki/config.yaml `junctions:` block but NOT `paths:` block (paths block is moved in batch 03 alongside the worktree-relative review-template wiring).

## Cards

### Card 6: `_setup.create_hub_links` shared helper

- **Reads:**
  - `plugins/mill/scripts/_wiki.py`
  - `plugins/mill/scripts/_junction.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_active.py`
  - `wiki/active/container-restructure/discussion.md`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/_setup.py`
  - `plugins/mill/unit_tests/test-setup-hub-links.py`
- **Requirements:** New module `_setup.py` exposing `create_hub_links(target_root: Path, wiki_path: Path, tokens: dict[str, str]) -> dict[str, list[Path]]`. The helper iterates BOTH `_wiki.read_junctions(wiki_path)` AND `_wiki.read_hardlinks(wiki_path)` (the missing-hardlink bug fix is folded here). For every entry it scans the target template for `<TOKEN>` references using a regex, intersects with the supplied `tokens` dict, and silently SKIPS the entry if any required token is absent — this is the token-scope filter from discussion.md `## Decisions → junctions-block-semantic` that lets the same helper handle main worktree (no `<SLUG>`) and child worktrees (`<SLUG>` present). For each surviving junction entry: resolve the template via `_junction.resolve_target`, ensure the target directory exists when the template carries `<SLUG>` (per existing mill-spawn behaviour), then call `_junction.create(target, link_path)`. For each surviving hardlink entry: resolve target template the same way, then check inode equality with `Path.stat().st_ino` — skip on match (idempotent), back up to `<link>.bak` and remove on inode mismatch, then create via `Path.hardlink_to`. Return a dict `{"junctions": [created_paths...], "hardlinks": [created_paths...]}` for caller-side logging. Cross-volume hardlink failure surfaces with a clear ValueError naming the source/target paths (matches existing mill-setup phase 4.5 behaviour). `_junction.resolve_target`'s strict ValueError on unknown tokens is preserved — filtering happens BEFORE the call, so unknown tokens still raise. New test file `test-setup-hub-links.py` covers: token-scope filter (no `<SLUG>` skips `.active`); mixed slug+non-slug entries; hardlink inode skip; hardlink inode-mismatch backup-and-recreate; both empty config blocks return empty lists; cross-volume hardlink raises with a clear message. Tests use `tempfile.TemporaryDirectory()` and a synthesised `wiki/config.yaml` written from a YAML dict.
- **Commit:** `feat(setup): add _setup.create_hub_links helper with token-scope filter`

### Card 7: `_spawn_core.recreate_active_junction` signature + target change

- **Reads:**
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/_junction.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
- **Modifies:**
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/unit_tests/test-spawn-core.py`
- **Creates:** none
- **Requirements:** Change the function signature from `recreate_active_junction(wiki_path, slug, mill_dir)` to `recreate_active_junction(slug, mill_dir, container_path)`. The new target is `container_path / "portals" / slug` (matches `<CONTAINER_PATH>/portals/<SLUG>/` from the new junctions block). Behaviour preserved: ensure target dir exists, idempotently remove existing junction at `mill_dir.parent / ".active"`, call `_junction.create`. Update the docstring; in particular, drop the line that says "mill-spawn does NOT call this helper" — after batch 02, mill-spawn does NOT call it directly (it goes through `_setup.create_hub_links`), so the comment is now true for a different reason. Update tests in `test-spawn-core.py` to reflect the new signature and new target shape. Note: the `wiki_path` parameter is removed entirely; callers (mill-claim) supply `container_path` instead, computed via `_paths.resolve_main_worktree_root(git_root).parent`.
- **Commit:** `refactor(spawn-core): retarget .active to portals/<slug>; drop wiki_path arg`

### Card 8: `millpy-spawn.py` use `_setup.create_hub_links` + portal entry

- **Reads:**
  - `plugins/mill/scripts/millpy-spawn.py`
  - `plugins/mill/scripts/_setup.py`
  - `plugins/mill/scripts/_junction.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/unit_tests/test-millpy-spawn.py`
- **Modifies:**
  - `plugins/mill/scripts/millpy-spawn.py`
  - `plugins/mill/unit_tests/test-millpy-spawn.py`
- **Creates:** none
- **Requirements:** Replace the manual junction-creation loop (currently lines ~194–207) with a single `_setup.create_hub_links(worktree_path, wiki_path, tokens)` call. Tokens dict already has `<HUB_PATH>`, `<CWD_PATH>`, `<CONTAINER_PATH>`, `<WIKI_PATH>`, `<REPO>`, `<SLUG>` — all required tokens are present so every junction in `wiki/config.yaml` is created (including the new `.others` and the retargeted `.active`). After `create_hub_links` returns, add an explicit step that creates the portal entry: junction at `<container>/portals/<slug>` → `<worktree_path>` (the just-created child worktree). Use `_junction.create` directly with `target=worktree_path`, `link_path=container_path / "portals" / slug`. Ensure `<container>/portals/` exists (create with `parents=True, exist_ok=True` if missing). The portal entry is NOT in `wiki/config.yaml` `junctions:` block because portals point INTO worktrees, while junctions in the config point OUT FROM worktrees — different scope. Drop the now-unused `_junction` import if `_junction.create` is no longer called directly elsewhere in this script (keep it if still used). Status writing (`_spawn_core.write_initial_status`) stays unchanged in this batch — moving it to the worktree is batch 03's job. Extend `test-millpy-spawn.py`: assert that after spawn the portal entry exists and resolves to the new worktree path; assert that `tasks.md` hardlink exists in the new worktree (inode matches `wiki/Home.md`); assert that `.others` junction exists.
- **Commit:** `feat(spawn): unify junction/hardlink creation through _setup.create_hub_links + portal`

### Card 9: `millpy-claim.py` portal creation + `recreate_active_junction` callsite

- **Reads:**
  - `plugins/mill/scripts/millpy-claim.py`
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/_junction.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/unit_tests/test-millpy-claim.py`
- **Modifies:**
  - `plugins/mill/scripts/millpy-claim.py`
  - `plugins/mill/unit_tests/test-millpy-claim.py`
- **Creates:** none
- **Requirements:** Update the `_spawn_core.recreate_active_junction(...)` callsite (currently `wiki_path, slug, mill_dir`) to the new signature `(slug, mill_dir, container_path)`. Compute `container_path` via `_paths.resolve_main_worktree_root(git_root).parent`. Add idempotent portal-entry creation immediately before or after the `recreate_active_junction` call: if `<container>/portals/<slug>` does not exist, create it as a junction targeting the current worktree (via `_paths.resolve_main_worktree_root(git_root)` for the in-place case, or `<container>/wts/<slug>` for the worktree-mode case — same answer in both, since claim is in-place). If `<container>/portals/<slug>` exists and resolves to the right target, skip. If it exists but points elsewhere, remove and recreate. Use `_junction.create`/`_junction.remove` for the operations; do NOT introduce a new helper for "idempotent junction" — inline the three-state check. Extend `test-millpy-claim.py` to verify portal entry creation, idempotent re-claim (re-running claim on the same slug doesn't error), and the new `recreate_active_junction` call signature.
- **Commit:** `feat(claim): add portal entry creation; update recreate_active_junction sig`

### Card 10: `wiki/config.yaml` `junctions:` block update

- **Reads:**
  - `wiki/config.yaml`
  - `wiki/active/container-restructure/discussion.md`
- **Modifies:**
  - `wiki/config.yaml`
- **Creates:** none
- **Requirements:** Update the `junctions:` block to the final shape from discussion.md `## Technical context → wiki/config.yaml changes`. Specifically: keep `.millhouse/wiki: <WIKI_PATH>` unchanged; add `.others: <CONTAINER_PATH>/portals/`; change `.active` from `<WIKI_PATH>/active/<SLUG>/` to `<CONTAINER_PATH>/portals/<SLUG>/`. Other config blocks (`repo:`, `spawn:`, `paths:`, `llm:`, `implementers:`, `pipeline:`, `review:`, `notify:`, `groom:`, `hardlinks:`) are NOT touched in this card — `paths:` moves in batch 03 (Card 14). Update the header comment on the `junctions:` section to mention `.others` and the portal-based `.active` target. Commit goes to the wiki repo (separate from the source-repo commits in batches 01–05). Use `_wiki.write_commit_push` from a Python invocation; do NOT manually edit and `git add` since the wiki commit conventions live in that helper. Commit message must mention that the new `.others` and retargeted `.active` are consumed by `_setup.create_hub_links` from the same task.
- **Commit:** `chore(wiki-config): add .others junction; retarget .active to portals/<SLUG>/`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` — every test passes including the new `test-setup-hub-links.py` and the extended `test-millpy-spawn.py`/`test-millpy-claim.py`. Manual smoke-check is appropriate here but not required for the gate: spawn a throwaway worktree against the live wiki/config.yaml and verify the portal entry, `.others`, and `tasks.md` hardlink all materialise. The card writes the wiki/config.yaml change in the same batch as the consumers, so a re-spawn between Card 8 and Card 10 would produce a worktree without `.others` (consistent with the old config still in place) — implementer is expected to land the cards in numerical order to avoid this transient state.
