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

## mill-spawn in-place mode (no worktree)
[[spawn-inplace]](proposal-spawn-inplace)

Allow mill-spawn to claim a task on a new branch in the current folder instead of creating a worktree — for the common single-task hub workflow.

## mill-setup: ensure standard mill paths are gitignored
[setup-gitignore]

mill-setup only adds hardlink paths to .gitignore (Phase 4.5). It should also guarantee that .millhouse/, .active, and .scratch/ are gitignored — even if they don't exist yet at setup time. Currently these entries must be added manually.

## mill:workflow: enforce mill scripts for all wiki mutations
[workflow-wiki-mutation-rule]

Add an explicit rule to mill:workflow skill: never edit Home.md, tasks.md, or _Sidebar.md directly — always use the appropriate mill script (mill-add, mill-merge, mill-abandon, etc.). Without this rule, compliance depends on context and habit rather than a loaded, session-start instruction.

## Add shortcut scripts for common hub operations
[shortcut-scripts]

Bring back the v1 convenience scripts — small PowerShell/bash one-liners for frequent tasks (e.g. update-plugins, open wiki, show task status). Catalogue what v1 had, decide which carry over to v2, and add them to the repo root or a scripts/ folder.

## Remove HTML comment header from Home.md
[remove-home-comment-block]

The <!-- --> block at the top of Home.md documents the heading format but adds visual clutter. The format is already specified in ref-formats.md and _tasks_md.py. Remove it from the template and from the live Home.md.

## mill-setup: fix PYTHONPATH snippet — use export, not $env:
[fix-setup-pythonpath-syntax]

The "How to invoke the helpers" section in mill-setup SKILL.md uses PowerShell syntax for setting PYTHONPATH. Claude Code's Bash tool is always a Unix shell — replace with `export PYTHONPATH=...`.
