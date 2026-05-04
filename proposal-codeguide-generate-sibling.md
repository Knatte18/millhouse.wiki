# codeguide-generate sibling mode placement — background

## Why

codeguide-generate SKILL.md does not specify where to place `_codeguide/` dirs in sibling mode. The design intent is that sibling and inline produce identical folder structures: each source project gets its own `_codeguide/` at the mirrored path under `<container>/codeguide/<rel>/`. For example, a project at `src/csharp/MyProject/` in the repo gets docs at `<container>/codeguide/src/csharp/MyProject/_codeguide/` in sibling mode — mirroring what inline mode would place at `<repo>/src/csharp/MyProject/_codeguide/`.

Agents given the SKILL.md without this rule defaulted to placing all docs under the single repo-level `_codeguide/modules/`, collapsing the per-project structure.

## What needs to happen

1. Add an explicit placement rule to codeguide-generate SKILL.md under the sibling-mode section:
   - In sibling mode, create `_codeguide/` at `<sibling_anchor>/<rel_to_git_toplevel>/_codeguide/` — mirroring the inline layout under the sibling anchor. Do NOT place all docs under a single top-level `_codeguide/modules/`.
2. Add a worked example showing a multi-project repo.
3. Verify `resolve.py`'s sibling walk already handles this layout correctly (it does — `_sibling_walk` mirrors the inline walk under the anchor).

## Folded

#106
