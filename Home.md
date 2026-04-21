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

## Add handler reviewer-template + cluster support [handler-template-cluster-support]

Post-v2.0 follow-up for the review system. When cluster reviewers (e.g. `g25flash-x3-sonnet`: 3 workers + 1 handler synth) are implemented, we need:

- `templates/review-handler.md` — handler prompt; lift from v1 `doc/prompts/handler.md` with verbatim-evidence requirement + finding-dedup rules.
- Additional reviewer files: `_reviewer_g25flash_x3_sonnet.py`, etc. Each calls N workers in parallel, then feeds outputs to the handler.
- Layer 02's architecture already supports this (reviewer modules declare MODE; backend is agnostic to cluster vs simple). Implementation is additive — no changes to production code, just new reviewer modules + one template.
