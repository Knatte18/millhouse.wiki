# Tasks

<!--
Tasks appear below as `## <slug>` headings, one per task.
Add new tasks with `/mill-add <slug> --description "..."`.
List active tasks with `/mill-list`.

Archived (completed) tasks live under `archive/<slug>/` in this wiki.
Abandoned tasks return here with a note.
-->

## skills-index-rebuild

Rebuild mill-skills-index fresh once the v2 skill catalog is stable. Generates SKILLS.md at repo root from each skill's frontmatter. Deferred from v1 per ref-v1-reuse.md.

## Preview the new task heading format

<!-- slug: demo-task-heading-format -->

Dummy task added to let the user evaluate the proposed HTML-comment variant of the Home.md shape. Delete this entry once the format decision lands â€” see M1.3 discussion.

## Preview the bracketed-slug format [demo-task-bracketed-slug]

Third candidate format for Home.md headings. Slug lives in square brackets after the title â€” visible in GitHub render, unambiguous, still parseable via regex `^##\s+(.+?)\s+\[([a-z][a-z0-9-]*)\]\s*$`. Delete this entry once the format decision lands.