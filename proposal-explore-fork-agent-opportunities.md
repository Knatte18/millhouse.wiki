## Background

Claude Code supports spawning a "fork" agent (Agent tool, subagent_type: "fork") which
continues from the *current* conversation's own context rather than starting fresh with
zero memory. This differs from mill's current dispatch pattern (mill:mill-implementer /
mill:mill-reviewer / general-purpose agents via Agent-mode dispatch in mill-go), which
always starts a subagent from zero and requires a full brief file to be composed and
handed in, then the full report text relayed back into the orchestrator's own context.

This is related to, but distinct from, the mill-go context-bloat investigation
(`.scratch/report-mill-go-context-bloat.md`, 2026-07-11 -- not committed, lives in
gitignored .scratch/, so re-derive or ask the operator if it is unavailable). That
investigation's primary confirmed culprit was the notification -> Write -> `.out.md`
duplication step in Agent-mode dispatch, a *symptom* of always forcing a fresh-context
round trip. Forking is a different, complementary angle worth its own investigation: it
may let scoped/exploratory work happen inside a branch of the *same* context (no
re-briefing needed) while still protecting the orchestrator's own context from what that
branch accumulates.

Also cross-reference the deferred `mill-orchestrator` task (id 0) -- a larger, separate
architectural proposal (Thread A/Opus discussion-only + Thread B/Sonnet
pure-orchestrator) with its own context-budget evidence section. Forking is a distinct
mechanism from that Thread A/B split; note during explore where the two ideas overlap,
complement, or conflict rather than assuming they're the same fix.

## Scope -- run via the standard mill pipeline, one phase per mill-start/-plan/-go step

1. **Explore (mill-start explore phase).** Investigate WHERE and WHEN forking could
   plausibly help across mill's orchestration surfaces: mill-go's Agent-mode dispatch
   (implementer/reviewer/fixer roles, per-batch and holistic variants), mill-start's own
   explore phase, review dispatch (millpy-review-{discussion,plan,code}.py and their
   backends), and any other skill under plugins/mill/skills/*.md that spawns an Agent.
   Understand fork's actual mechanics and constraints -- what state is shared vs.
   isolated, token/cost implications relative to a fresh Agent call, whether it composes
   with mill's existing brief-file + JSON-verdict contracts, and whether it is even
   available/appropriate for the dispatch modes mill uses today (bulk vs. tool-use
   reviewer MODE, resumable/crash-safe mill-go phases). Read current Claude Code / Agent
   SDK documentation on fork semantics rather than assuming.
2. **Discuss (mill-start discussion phase).** Present concrete proposed adoption sites
   to the operator -- which dispatch(es), what changes, expected effect on
   context/tokens -- for discussion before any plan is written. Do not proceed to plan
   without explicit operator approval of the proposal. It is an acceptable outcome for
   this phase to conclude that forking helps only in specific spots, or not at all.
3. **Implement (mill-plan + mill-go).** Once the proposal from step 2 is approved, plan
   and implement only the agreed changes.

## Non-goals

- Not a mandate to fork every dispatch site -- scope is whatever survives the discussion
  in step 2.
- Not the same task as the deferred Thread A/B orchestrator split (id 0); that stays a
  separate, larger proposal unless the discussion phase concludes they should merge.
