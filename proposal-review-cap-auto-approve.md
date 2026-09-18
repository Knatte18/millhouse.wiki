# Auto-approve on review-round cap — background

## Why

Today, when a review-round cap (`pipeline.max_review_rounds` or equivalent) is exhausted without convergence, mill-go-base and mill-plan's Phase: Plan Review self-resolve-then-escalate or halt — the operator has to intervene manually. For low-stakes or time-pressured runs, the user would rather the orchestrator apply every currently-outstanding suggested change from the last review round, treat the result as approved, and proceed straight to handoff, instead of halting.

## What needs to happen

Add a new config flag (name TBD at plan time, e.g. `pipeline.auto_approve_on_cap` or scoped per review role) that, when true, changes the cap-exhausted behavior:

1. On hitting the review-round cap with the batch/plan still not converged, apply every suggested change from the most recent review round (the same set that would otherwise trigger another fix round).
2. Treat the round as approved unconditionally — skip any further review round.
3. Proceed to handoff/finalize as if a normal APPROVE had landed.

Default remains today's behavior (self-resolve-then-escalate or halt) when the flag is unset or false — this is opt-in.

## Dependencies / open questions

- Which review loop(s) this applies to: mill-plan's Phase: Plan Review, mill-go-base's Code Review loop, or both — needs a decision at plan time.
- Interacts with the existing "substituted review round needs min 2" rule (a single APPROVE, human or auto, must never alone satisfy convergence) — this flag is a deliberate override of that gate specifically at cap-exhaustion, not a general relaxation of it, and the plan should make that boundary explicit.
- Relationship to the currently-broken `pipeline.max_review_rounds` config read (see the `_config: config.local.yaml pipeline.max_review_rounds is silently ignored` bug, tracked separately) — that bug should likely be fixed before or alongside this, since the new flag is meaningless if the round cap it triggers on isn't actually being read from config.

## Related

- Logged from a conversation on 2026-09-18, alongside a GitHub-issues triage batch for millhouse.
