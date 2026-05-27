# Share task display + render-order helpers with millpy-spawn

## Why

Two pieces of logic that should be one are currently duplicated (or absent):

1. **Extended title** — the `**#003:** Title [Z]` string that Home.md shows for every task is built inline inside `wiki/_render.py:render`. `millpy-spawn` prints tasks with bare `picked['title']` + bracketed slug, which is not the same shape the operator sees in the wiki. Operators have to mentally map between the two.
2. **Render order** — Home.md shows tasks bucketed by layer (A → ... → Z → Unspecified → Done), id-sorted within each bucket. `millpy-spawn`'s pick list comes straight from `list_tasks_brief`, which is TinyDB insertion order — effectively random. The two views disagree, and picking by number is unreliable.

Both pieces of behavior already live (correctly) in `_render.py`. Extracting them as helpers gives `millpy-spawn` the same view, and any future list-style script (mill-status, mill-inspect, etc.) gets it for free.

## What needs to happen

### Extract two helpers in `wiki/_render.py`

- `extended_title(task: dict) -> str` — returns the same `**#NNN:** Title [Group]` (or `**#NNN:** Title` when group is None) that Home.md uses. Centralize all formatting choices (id zero-padding, bold delimiters, colon, bracketing) here.
- `render_order(tasks: list[dict]) -> list[dict]` — returns the input list in the same order Home.md renders it. Same bucketing rules as `render()` (Done is its own bucket regardless of group; Unspecified after lettered groups; Done last). Within each bucket, id ascending.

Refactor `render()` to call these helpers instead of inlining the logic. Unit-test `test-wiki-render` already pins the format; add tests for the two helpers in isolation.

### Use them in `millpy-spawn`

In `_spawn_core.py` (or `millpy-spawn.py` directly), pull tasks via `wiki.list_tasks_brief`, run them through `render_order`, and print each line as `<N>) {extended_title(task)}` in the numbered pick prompt. `--slug` short-circuit and the multi-select flow stay the same — only the display layer changes.

### Apply to other list views

Sweep `millpy-status.py`, `millpy-inspect.py`, any other script that shows a task list to the user. Use the new helpers everywhere a task is rendered to the operator.

## Done when

- `extended_title` and `render_order` live in `wiki/_render.py` and are unit-covered.
- `render()` is a thin orchestrator that calls them.
- `millpy-spawn` shows tasks in Home.md order with Home.md titles.
- No other script formats a task display string by hand.

## Dependency

After `task-deps-and-isolation` (#012) — that task rewrites `_render.py`'s bucket logic from manual `group` strings to topo-derived layers. Extracting the helpers should sit on top of the final bucket logic to avoid two competing rewrites.
