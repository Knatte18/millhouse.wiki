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

## Rebase main history periodically [rebase-main-history]

Recurring maintenance: Millhouse commits every tiny housekeeping change (spec renames, status markers, tweaks) directly on `main`, which is correct on a feature branch but creates noise on `main`. Periodically walk recent history and squash tight clusters into single logical commits before they pile up. Going forward: prefer worktree+branch for all non-trivial work so squashing happens naturally at merge time.

## Rebuild skills index [[skills-index-rebuild]](proposal-skills-index-rebuild)

Regenerate `SKILLS.md` at repo root from each skill's frontmatter, once the v2 skill catalog is stable. Deferred from v1 per `ref-v1-reuse.md`.

## Implement mill-list (M1.4) [m1-4-mill-list]

Parse task headings from Home.md and print one line per task (slug, title, proposal marker). Shares the heading regex with mill-add and _sidebar. Targeted ~30-60 LOC per roadmap/M1-bootstrap.md.

## Add handler reviewer-template + cluster support [handler-template-cluster-support]

Post-v2.0 follow-up for the review system. Cluster reviewers evaluate the same artefact via N parallel workers, then a handler aggregates their opinions into a single verdict. Cost wins come from provider-side prompt caching — upload the common bulk once, reference it cheaply from N worker calls + 1 handler call.

**Requirement (hard constraint): purely additive.** No changes to existing templates, backends, `build_tool_rule`, or `render_prompt`. The cluster reviewer presents the same `run(prompt_text) -> str` interface as simple reviewers; cluster mechanics stay inside its module.

**Components to add:**

- `_llm_gemini.py` — Gemini provider with `cachedContent` API integration. Upload a context once, reference it in subsequent calls. Amortizes across the N workers + 1 handler call in a single review.
- `_reviewer_cluster_g25flash_handler_sonnet.py` (or similar naming) — cluster reviewer module. Has `MODE = "bulk"` from the backend's perspective. Internally:
  1. Receive the fully-rendered `prompt_text` from the backend.
  2. Upload to Gemini cache (once).
  3. Spawn N Gemini workers in parallel, each referencing the cache. Same prompt; variance comes from LLM non-determinism. Collect N outputs.
  4. Render the handler prompt from `templates/review-handler.md` with the N outputs injected.
  5. Call the handler (Claude or Gemini — configurable). Return the handler output as the reviewer's final response.
- `templates/review-handler.md` — handler/aggregator prompt. Lift from v1 `doc/prompts/handler.md` with verbatim-evidence requirement + finding-dedup rules. Handler sees N reviewer outputs and consolidates them into one verdict + finding list.

**Config wiring:** `review.<type>.{reviewer|batch|holistic}: cluster_g25flash_handler_sonnet` — same config slot as simple reviewers. Zero changes to backends or schemas.
