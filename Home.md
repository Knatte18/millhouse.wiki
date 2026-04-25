# Tasks

<!--
Tasks appear below as two-line blocks:
  ## <Title>
  [<slug>]                           (plain, no proposal)
  ## <Title>
  [[<slug>]](proposal-<slug>)        (linked, proposal file exists)

Add new tasks with `/mill-add`.
List active tasks with `/mill-list`.

Archived (completed) tasks live under `archive/<slug>/` in this wiki.
Abandoned tasks return here with a note.
-->

## Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## Codeguide seed for the hub repo
[[codeguide-seed]](proposal-codeguide-seed)

One-shot /codeguide-setup + /codeguide-generate run to seed the hub's _codeguide/ tree. Deferred until mill-go can orchestrate its first real task — the codeguide plugin is already shipped, only the seeding remains.

## mill v2 housekeeping: fix, cleanup, and convenience
[mill-polish] [active]

Batch of small improvements accumulated during initial setup: remove Home.md comment block, fix mill-setup PYTHONPATH snippet, add gitignore phase for standard mill paths, add wiki-mutation rule to mill:workflow, restore v1 shortcut scripts, add mill-spawn in-place mode, and add numbered option lists to all interactive skills (mill-groom, mill-ghissues-to-tasks, mill-self-report, etc.).
