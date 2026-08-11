# Surface reviewer cost (time, tool calls) + a review-summary command — background

## Why

Reviewers currently run as opaque cost centers: the orchestrator dispatches a reviewer,
waits, and gets back a verdict/findings report, but nothing about *how expensive* that
round was (wall-clock time, tool-call count, model, effort) is visible without digging
into raw session logs. The user wants a quick way to see review cost + outcome at a
glance, either baked into each report or surfaced by the orchestrator right after each
review completes.

## Current state (confirmed by reading the code)

The data is mostly already flowing through the pipeline, just discarded before it
reaches a report:

- `_llm_claude.py::_invoke()` already computes wall-clock duration
  (`dt = time.monotonic() - start`) for every reviewer call, but `dt` is never returned
  or threaded back to the caller.
- The `claude -p --output-format stream-json` CLI already emits a final `"type": "result"`
  event that (per Claude Code's headless JSON schema) carries `duration_ms`, `num_turns`,
  and `total_cost_usd` alongside `session_id`. `_parse_stream_json()` in `_llm_claude.py`
  only extracts `final_text` and `session_id` from that event — the cost/turn fields are
  parsed for `is_error`/`subtype` (rate-limit detection) but otherwise ignored.
- `session_id` is already threaded end-to-end: `_reviewer_single.run()` returns it, and
  `_review_code.py` (and the analogous plan/discussion backends) already stash it on the
  result dict (`result.reviews[0]["session_id"] = session_id`). Model and effort are also
  already known at dispatch time (they're read from `mill-config.yaml` role/scope config
  to build the reviewer spec).

So the missing piece isn't a new instrumentation layer — it's: (1) stop discarding
`duration_ms` / `num_turns` (or `dt` as a fallback) from the stream-json `result` event,
(2) carry it alongside `session_id` on the review result dict the same way, and (3) either
render it into the report template or have the orchestrator print it after each round.

## What needs to happen

1. Extend `_parse_stream_json()` to also return `duration_ms`/`num_turns`/`total_cost_usd`
   (or fall back to the already-computed `dt` if the CLI's schema omits them) — likely
   returning a small dataclass/dict instead of the current `(text, session_id)` tuple, so
   the change doesn't ripple as a growing positional-tuple.
2. Thread that metadata through `_reviewer_single.run()` and into each backend's
   `result.reviews[...]` dict (`_review_discussion.py`, `_review_plan.py`, `_review_code.py`),
   alongside the existing `session_id`.
3. Decide where it surfaces — two options the user raised, not mutually exclusive:
   - Bake a short cost line into the review report itself (report template addition).
   - Have the orchestrator print it right after each review round finishes (cheaper,
     no template/schema changes needed).
4. New quick command/skill: orchestrator prints a summary table for the current task's
   reviews — columns for tool-calls, model, effort, time-spent per review round, plus each
   round's top-level verdict/finding. Reads from the per-round data already written under
   `_mill/reviews/` (or wherever the round history lives) plus the metadata from (2).

## Open questions

- Does the installed Claude CLI version actually emit `num_turns`/`duration_ms` on the
  `result` event, or does that need probing against the current CLI first? If absent,
  `dt` (wall-clock) is a safe fallback for "time-spent" even without a native tool-call
  count.
- "Tool-call count" needs a source if the CLI doesn't report it directly — may require
  counting `tool_use` blocks while iterating stream-json lines in `_parse_stream_json()`
  (the loop already iterates every event; this would be an additive counter).
- Table command scope: per-task (all rounds for the active worktree) vs. global (across
  all active tasks)? User's phrasing ("tabell over alle reviews") suggests per-task by
  default.
