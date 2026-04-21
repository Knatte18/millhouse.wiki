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

## Update roadmap to reflect Layer 02 done [roadmap-sync-layer-02]

Roadmap files under `specs/roadmap/` are stale after Layer 02 — M2 still reads "not started" and M2-review.md lists the old M2.1–M2.5 sub-milestones we did not follow. Decide: rewrite roadmap to match the converged Layer 02 design (as captured in `specs/active/layer-02/`), or scrap the per-M files and keep only `roadmap/README.md` as a high-level status index.

## Review-finding severity vocabulary — revisit [review-severity-vocab]

Layer 02 unified all review types on `BLOCKING` / `NIT`. v1 split: code/plan used `BLOCKING` / `NIT`, discussion used `GAP` / `NOTE`. A discussion-gap is semantically different from a code-blocker (missing criterion vs must-fix). The short label also doesn't encode what is legitimately push-back-able per `mill-receiving-review`. Reconsider whether to keep unified or re-split, and whether the label should carry more structure (e.g. `BLOCKING-VERIFY`, `BLOCKING-CONSTRAINT`).
