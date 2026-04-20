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

## Rebuild skills index [[skills-index-rebuild]](proposal-skills-index-rebuild)

Regenerate `SKILLS.md` at repo root from each skill's frontmatter, once the v2 skill catalog is stable. Deferred from v1 per `ref-v1-reuse.md`.

## Implement mill-list (M1.4) [m1-4-mill-list]

Parse task headings from Home.md and print one line per task (slug, title, proposal marker). Shares the heading regex with mill-add and _sidebar. Targeted ~30-60 LOC per roadmap/M1-bootstrap.md.
