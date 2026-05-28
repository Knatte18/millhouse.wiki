# Replace manual layer letters with depends_on + isolated flags

## Why

Today task layers (`# Layer A`, `# Layer B`, ..., `# Layer Z`) are manually assigned by the operator when adding a task. The letter encodes a DAG of parallel execution (A = no dep; B = depends on something in A; Z = must-run-alone), but the operator has to keep the dependency graph in their head and pick a letter that matches. This invites mis-classification (mill-ghissues-to-tasks 2026-05-27 put four cluster tasks in Z when they were really A -- "isolation" was confused with "low priority"). Manual letters also rot: if dependency-A is completed, dependent-B does not auto-promote.

The fix: store the DAG explicitly. Render derives the letters.

## What needs to happen

### Schema

Add two fields to the task dict in `tasks.json`:

- `depends_on: list[str]` -- slugs of tasks that must be done before this one. Slugs (not numeric ids) because task numbers can be recycled when a task is removed and a new one is added.
- `isolated: bool` -- when true, the task lands in Z and must be done alone.

Default values: `depends_on = []`, `isolated = False`. Existing tasks keep their letters until rewritten -- see Migration.

### `_store.py`

- Accept `depends_on` and `isolated` in `upsert_task` / `upsert_tasks_batch` / `merge_tasks`.
- Validate at write: every slug in `depends_on` must exist in the store (else `ValueError`). Reject cycles (`ValueError` with the cycle path).
- Optional convenience: a `set_deps(slug, depends_on)` op so the operator can edit deps without touching brief/body.

### `_render.py`

Rewrite the bucket assignment:

1. Pull all tasks. Build `slug -> task` map.
2. **Isolated bucket (Z):** every task with `isolated=True OR status == "done"` (done stays in Done bucket, same as today).
3. **Topo layering for the rest:** filter `depends_on` to only unfinished deps (a dep that is `status == "done"` counts as satisfied). Tasks with empty effective deps -> A. Tasks whose effective deps are all in A -> B. Continue.
4. **Layer letter cap:** A-Y (25 layers). If you would hit Z by depth, raise -- but show it loudly so the operator can untangle.
5. **Cycle defense at render time too:** if topo does not terminate, raise; render should never silently truncate the graph.

### Display

In Home.md, each task line shows its deps by number, not slug:

```
## **#012:** Replace manual layer letters ... [B]
[task-deps-and-isolation](proposal-task-deps-and-isolation.md)
Depends on: #006

<brief>
```

If a referenced slug is missing from the store (typo, deletion), render `#???: <slug> (missing)` so the typo is visible at a glance.

### Migration

Existing tasks have `group: A/B/D/Z` strings. Two options:

- (a) **Soft:** keep `group` as a write-through field; render prefers computed layer when `depends_on` is populated, falls back to `group` otherwise. Operator rewrites tasks incrementally.
- (b) **Hard:** sweep all current tasks once, write `depends_on=[]` and `isolated = (group == 'Z')`, drop the `group` field. Cleaner; small migration step.

Recommend (b) -- the field count is small, the migration is a one-liner.

### Out of scope

- UI for editing deps (today: edit `tasks.json` directly or via `set_deps` once added).
- Promoting Done tasks back to backlog (separate concern).

## Done when

- `depends_on` + `isolated` are first-class fields in `tasks.json` and the protocol.
- `_render.py` computes layer letters from the DAG; manual `group` field is gone (or downgraded to a fallback).
- Home.md shows `Depends on: #NNN` for any task with deps, and `#???: <slug> (missing)` for dangling references.
- Cycle and missing-dep validation rejects bad upserts.
- The existing tasks are migrated to the new schema.

## Sources

- Discussion 2026-05-27: layer-letter mis-classification surfaced manual layering as a maintenance burden.
- Folded from #14 (shared-task-display-helpers), 2026-05-29: same `_render.py` rewrite touch-surface.
- Folded observation 2026-05-29: orphan `proposal-*.md` cleanup did not fire during `remove_task` daemon flow (see "Related cleanup" below).

## After

Depends on: wiki-v3-followups (now done) -- both edit `wiki/_render.py`; was originally serialized to avoid merge conflicts.

---

## Folded in from #14: shared task display + render-order helpers

### Why

Two pieces of logic that should be one are currently duplicated (or absent):

1. **Extended title** -- the `**#003:** Title [Z]` string that Home.md shows for every task is built inline inside `wiki/_render.py:render`. `millpy-spawn` prints tasks with bare `picked['title']` + bracketed slug, which is not the same shape the operator sees in the wiki. Operators have to mentally map between the two.
2. **Render order** -- Home.md shows tasks bucketed by layer (A -> ... -> Z -> Unspecified -> Done), id-sorted within each bucket. `millpy-spawn`'s pick list comes straight from `list_tasks_brief`, which is TinyDB insertion order -- effectively random. The two views disagree, and picking by number is unreliable.

Both pieces of behavior already live (correctly) in `_render.py`. Extracting them as helpers gives `millpy-spawn` the same view, and any future list-style script (mill-status, mill-inspect, etc.) gets it for free.

### What needs to happen

#### Extract two helpers in `wiki/_render.py`

- `extended_title(task: dict) -> str` -- returns the same `**#NNN:** Title [Group]` (or `**#NNN:** Title` when group is None) that Home.md uses. Centralize all formatting choices (id zero-padding, bold delimiters, colon, bracketing) here.
- `render_order(tasks: list[dict]) -> list[dict]` -- returns the input list in the same order Home.md renders it. Same bucketing rules as `render()` (Done is its own bucket regardless of group; Unspecified after lettered groups; Done last). Within each bucket, id ascending.

Refactor `render()` to call these helpers instead of inlining the logic. Unit-test `test-wiki-render` already pins the format; add tests for the two helpers in isolation.

NB: once layer letters are derived from the DAG (per the main scope above), `extended_title` should use the derived letter, not the stored `group` field. Same for `render_order`'s bucketing.

#### Use them in `millpy-spawn`

In `_spawn_core.py` (or `millpy-spawn.py` directly), pull tasks via `wiki.list_tasks_brief`, run them through `render_order`, and print each line as `<N>) {extended_title(task)}` in the numbered pick prompt. `--slug` short-circuit and the multi-select flow stay the same -- only the display layer changes.

#### Apply to other list views

Sweep `millpy-status.py`, `millpy-inspect.py`, any other script that shows a task list to the user. Use the new helpers everywhere a task is rendered to the operator.

### Done when (folded)

- `extended_title` and `render_order` live in `wiki/_render.py` and are unit-covered.
- `render()` is a thin orchestrator that calls them.
- `millpy-spawn` shows tasks in Home.md order with Home.md titles.
- No other script formats a task display string by hand.

---

## Related cleanup: orphan `proposal-*.md` not removed on `remove_task`

Observed 2026-05-29 during a bulk Done-task cleanup. After calling `wiki._client.remove_task` for each of 7 done tasks, the `# Done` section of Home.md was correctly cleared, but the corresponding `proposal-*.md` files remained in the wiki clone (6 of them -- one task had no proposal).

`wiki/_server.py:345-350` has the orphan-detection-and-unlink logic in `_render_and_commit_all`, and it works when invoked directly (verified: glob + unlink against the same wiki path correctly removed all 6). But the daemon flow that runs after `remove_task` never resulted in the orphans being staged for the commit -- the commits land (one per remove) but contain only `Home.md`, `_Sidebar.md`, `tasks.json`. The 6 `proposal-*.md` files were untouched on disk and unstaged in git until directly unlinked from outside the daemon.

Likely root cause: in `wiki/_sync.py:147-175`, `commit_push` runs `git add -- <rel_paths>`. The `commit_paths` list in `_render_and_commit_all` (line 360) includes the orphan filenames, but `git add` of a deleted-but-already-gone file may be a no-op rather than staging the deletion in this code path. Worth a closer look:

- Is `_render_and_commit_all` actually invoked for `OP_REMOVE_TASK` (line 207) when the daemon mode is in-process (auto-mode from `_client._dispatch`)?
- Does `_run` swallow the `git add` failure when a path is already deleted?
- Is there a path-normalisation bug (`commit_paths` uses str, `unlink` uses `Path`)?

Either way, the symptom belongs in the same touch-surface as this task (`wiki/_render.py` + `wiki/_server.py`) so handle it here.

Repro:
1. `wiki._client.remove_task(wiki_path, "<slug-with-proposal>")`
2. Inspect `wiki/proposal-<slug>.md` -- still present on disk, untracked-as-deleted in git.
