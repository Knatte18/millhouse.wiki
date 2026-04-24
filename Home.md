# Tasks

<!--
Tasks appear below as `## <Title> [<slug>]` headings, one per task.
When a task has long-form background, the slug is wrapped as a link
to `proposal-<slug>` at wiki root: `## <Title> [[<slug>]](proposal-<slug>)`.

Add new tasks with `/mill-add`.
List active tasks with `/mill-list`.

Archived (completed) tasks live under `archive/<slug>/` in this wiki.
Abandoned tasks return here with a note.
-->

## Handler/cluster reviewer [[cluster-reviewer]](proposal-cluster-reviewer)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## Codeguide seed for the hub repo [[codeguide-seed]](proposal-codeguide-seed)

One-shot /codeguide-setup + /codeguide-generate run to seed the hub's _codeguide/ tree. Deferred until mill-go can orchestrate its first real task — the codeguide plugin is already shipped, only the seeding remains.

## mill-spawn in-place mode (no worktree) [[spawn-inplace]](proposal-spawn-inplace)

Allow mill-spawn to claim a task on a new branch in the current folder instead of creating a worktree — for the common single-task hub workflow.
