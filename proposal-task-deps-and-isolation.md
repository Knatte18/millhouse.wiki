# Replace manual layer letters with depends_on + isolated flags

## Why

Today task layers (`# Layer A`, `# Layer B`, ..., `# Layer Z`) are manually assigned by the operator when adding a task. The letter encodes a DAG of parallel execution (A = no dep; B = depends on something in A; Z = must-run-alone), but the operator has to keep the dependency graph in their head and pick a letter that matches. This invites mis-classification (mill-ghissues-to-tasks 2026-05-27 put four cluster tasks in Z when they were really A — "isolation" was confused with "low priority"). Manual letters also rot: if dependency-A is completed, dependent-B does not auto-promote.

The fix: store the DAG explicitly. Render derives the letters.

## What needs to happen

### Schema

Add two fields to the task dict in `tasks.json`:

- `depends_on: list[str]` — slugs of tasks that must be done before this one. Slugs (not numeric ids) because task numbers can be recycled when a task is removed and a new one is added.
- `isolated: bool` — when true, the task lands in Z and must be done alone.

Default values: `depends_on = []`, `isolated = False`. Existing tasks keep their letters until rewritten — see Migration.

### `_store.py`

- Accept `depends_on` and `isolated` in `upsert_task` / `upsert_tasks_batch` / `merge_tasks`.
- Validate at write: every slug in `depends_on` must exist in the store (else `ValueError`). Reject cycles (`ValueError` with the cycle path).
- Optional convenience: a `set_deps(slug, depends_on)` op so the operator can edit deps without touching brief/body.

### `_render.py`

Rewrite the bucket assignment:

1. Pull all tasks. Build `slug → task` map.
2. **Isolated bucket (Z):** every task with `isolated=True OR status == "done"` (done stays in Done bucket, same as today).
3. **Topo layering for the rest:** filter `depends_on` to only unfinished deps (a dep that is `status == "done"` counts as satisfied). Tasks with empty effective deps → A. Tasks whose effective deps are all in A → B. Continue.
4. **Layer letter cap:** A-Y (25 layers). If you'd hit Z by depth, raise — but show it loudly so the operator can untangle.
5. **Cycle defense at render time too:** if topo doesn't terminate, raise; render should never silently truncate the graph.

### Display

In Home.md, each task line shows its deps by number, not slug:

```
## **#012:** Replace manual layer letters … [B]
[task-deps-and-isolation](proposal-task-deps-and-isolation.md)
Depends on: #006

<brief>
```

If a referenced slug is missing from the store (typo, deletion), render `#???: <slug> (missing)` so the typo is visible at a glance.

### Migration

Existing tasks have `group: A/B/D/Z` strings. Two options:

- (a) **Soft:** keep `group` as a write-through field; render prefers computed layer when `depends_on` is populated, falls back to `group` otherwise. Operator rewrites tasks incrementally.
- (b) **Hard:** sweep all current tasks once, write `depends_on=[]` and `isolated = (group == 'Z')`, drop the `group` field. Cleaner; small migration step.

Recommend (b) — the field count is small, the migration is a one-liner.

### Out of scope

- UI for editing deps (today: edit `tasks.json` directly or via `set_deps` once added).
- Promoting Done tasks back to backlog (separate concern).

## Done when

- `depends_on` + `isolated` are first-class fields in `tasks.json` and the protocol.
- `_render.py` computes layer letters from the DAG; manual `group` field is gone (or downgraded to a fallback).
- Home.md shows `Depends on: #NNN` for any task with deps, and `#???: <slug> (missing)` for dangling references.
- Cycle and missing-dep validation rejects bad upserts.
- The existing 13 tasks are migrated to the new schema.

## Sources

- Discussion 2026-05-27: layer-letter mis-classification surfaced manual layering as a maintenance burden.

## After

Depends on: wiki-v3-followups (#006) — both edit `wiki/_render.py`; serialize to avoid merge conflicts.
