## Background

The codeguide plugin is already shipped (`plugins/codeguide/`). The hub repo has not been seeded yet. Manual seeding now would require keeping docs fresh on every manual commit — exactly the failure mode the workflow is designed to avoid.

## When to run

After mill-go can orchestrate its first real task through plan + implement + merge. The seeding task itself becomes the first mill-go task, and every subsequent card's commits via `/git-commit` → `@codeguide:codeguide-update` keep it alive automatically.

## Sequence

1. From hub root: `/codeguide-setup` (inline) or `/codeguide-setup --sibling` (sibling repo — preferred for the hub).
2. Optionally `/codeguide-generate` to bulk-document existing source files.
3. Commit the seeded tree (inline → hub history; sibling → its own repo).

`resolve.py` handles both modes transparently; consuming skills don't care which layout is used.

## Out of scope

- Manual seeding before mill-go is operational.
- Hook-based fallbacks.
- Any changes to the codeguide plugin itself.
