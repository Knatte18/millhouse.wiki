# Proposal: Autonomous orchestrator pipeline

## Problem

The current mill pipeline conflates roles:

- **Thread A (mill-start)** runs the user discussion, but also kicks off discussion review inline — mixing interactive and autonomous work in the same thread.
- **mill-go** is an orchestrator, but reads files directly (briefs, plan, discussion.md), bloating its context over a long task.
- **Planning** is done by the Builder thread, which must hold enough context to both plan and later coordinate implementation.
- **User approval** is required at discussion-review and plan-review stages even though the reviewer's findings and fix suggestions are almost always correct.

## Proposed architecture

### Thread A — Discussion (Opus)

Runs mill-start as today, but with one change: produces a **richer `task/discussion.md`** and exits. No review is triggered from Thread A.

**Richer discussion.md format** (new fields required):

```yaml
files_affected:
  - path/to/file.py  # reason: ...
files_not_affected:
  - path/to/other.py  # reason: explicitly out of scope
constraints:
  - backwards compat: public API must not change
  - performance: no new O(n²) paths in hot loop
ambiguities:
  - "Config key X not documented — Planner should default to Y"
```

The file-scope section is the key addition: it reduces Planner guesswork and keeps reviewer/fixer subagents focused on the right files.

**Model:** Opus — this is where requirements are shaped; quality matters most here.

---

### Thread B — Orchestrator (Sonnet)

Fully autonomous after Thread A exits. Pure coordinator: **never reads source files**. Reads only:

- `task/status.md` — own resume state
- Short JSON verdict reports from subagents

Spawns all subagents; each is single-purpose and short-lived. B's context stays small throughout — ~100–300 tokens per subagent verdict, ~20 verdicts over a full task.

**State persistence:** B writes the current phase to `task/status.md` after each phase completes, enabling clean resume after a crash or auto-compact.

---

### Phase 1 — Discussion review loop

```
B spawns Reviewer(discussion) → writes task/reviews/discussion-<round>.md
B reads verdict JSON (APPROVE / GAPS_FOUND + file list)
  APPROVE → advance to Phase 2
  GAPS_FOUND →
    B spawns Fixer(discussion) → reads review file + named files only → patches discussion.md
    repeat up to review.discussion.rounds
  Still blocked → Phase 1 blocked handler
```

Reviewer and Fixer are separate subagents. Fixer receives the review file (which contains detailed fix suggestions per finding) and the specific files named in findings — nothing else. Context is minimal and targeted.

---

### Phase 2 — Planning (Opus)

```
B spawns Planner(Opus) → reads discussion.md + files_affected list
  Planner writes task/plan/ (as today)
  Planner never asks questions — guesses if ambiguous, logs guesses in task/plan/assumptions.md
  Returns JSON: {status: "done", assumptions: [...]}
B reads verdict JSON
```

**Model:** Opus — highest reasoning quality for the plan that drives all subsequent implementation.

Planner scope is bounded by `files_affected` from discussion.md, reducing exploratory file reads.

---

### Phase 3 — Plan review loop

```
B spawns Reviewer(plan) → writes task/reviews/plan-<round>.md
B reads verdict JSON
  APPROVE → advance to Phase 4
  REQUEST_CHANGES →
    B spawns Fixer(plan) → reads review + named plan sections → patches task/plan/
    repeat up to review.plan.rounds
  Still blocked → Phase 3 blocked handler
```

Same pattern as Phase 1.

---

### Phase 4 — Implementation

As current mill-go: batched implementers, holistic code review, self-fix rounds. No change to this phase's internal logic.

---

### Self-reporting in this architecture

mill-self-report is auto-fired from `mill-plan` (after plan approval) and the orchestrator (Thread B, at end of Phase 4 / Handoff). mill-merge does not self-report — only the orchestrator does. Cross-thread merges are not auto-reflected.

What self-report reads (all on disk, all written by sub-agents):

- `task/discussion.md` — Thread A's output.
- `task/plan/` — Planner output, including `task/plan/assumptions.md` (where Planner logs guesses for ambiguities).
- `task/reviews/*.md` — Reviewer and Fixer output for every round.
- `task/status.md` — phase timeline + batch states.

**Free-form observation channel.** Sub-agents that notice something report-worthy but lack a natural artifact (e.g. Implementer says "the brief was unclear about X", Fixer says "review finding 3 contradicted finding 5") append a one-liner to `task/notes.md`. Self-report reads `notes.md` alongside the structured artifacts. Empty/missing notes.md is fine.

The orchestrator (Thread B) does NOT read notes.md — it remains lean. The file is purely a write-only channel from sub-agents to the eventual self-report invocation.

---

### Blocked handling

When any phase exhausts its retry budget without APPROVE:

1. B writes `task/blocked.md`:
   ```
   Phase: <1|2|3|4>
   Reason: <last reviewer verdict summary>
   Last review: task/reviews/<file>
   Suggested action: <manual fix / reconsider discussion>
   ```
2. B sends notification via `notify` backend.
3. B exits.

**Resume:** After manual fix, re-run Thread B. It reads `task/status.md`, determines which phase completed, and resumes from the blocked phase. Completed phases are not re-run.

---

## What B never does

- Read source files (`Read`, `Grep`, `Glob` on repo files)
- Write plan or implementation content itself
- Ask the user questions
- Make implementation decisions

B's only decisions: which subagent to spawn next, and whether to advance or retry based on the verdict JSON.

---

## Model assignment

| Thread / Agent | Model  | Reason |
|---|---|---|
| Thread A (discussion) | Opus | Requirements shaping; highest quality |
| Thread B (orchestrator) | Sonnet | Coordination only; no deep reasoning needed |
| Planner | Opus | Plan quality drives all implementation |
| Reviewer (discussion/plan/code) | Sonnetmax | As today |
| Fixer (discussion/plan) | Sonnet | Targeted edits from explicit review instructions |
| Implementer | Sonnet | As today |

---

## Relationship to existing tasks

- **Task 15 (implementer-self-review):** The warm-context reviewer-in-same-session idea may be less relevant in this architecture — each fixer already has targeted context from the review file. Evaluate whether task 15 is still needed after this ships.
- **Task 16 (mill-autofix):** The autonomous bug queue drainer can build on top of this pipeline rather than reimplementing it. Revisit scope after this ships.
- **Task 29 (mill-merge-subagent):** Same philosophy (delegate to subagent, return JSON verdict) — consistent with this design.
- **Follow-up: `mill-autorun` (to be added after this lands):** A thin operator-facing skill that closes the manual gap between Thread A and Thread B. Operator runs `/mill-autorun`; the skill spawns Thread A with `/mill-start --auto`, waits for `status.md phase=discussed`, then triggers Thread B. Whole pipeline runs autonomously from claim to merge.

  **Design implication for this task:** Thread B's entry-point must be invokable both interactively (operator runs `/mill-orchestrator` or whatever the skill is named) AND programmatically (mill-autorun spawns it without operator presence). That means:
  - Thread B starts from `status.md phase=discussed` without requiring fresh operator input
  - Thread B's halt-paths (Planner stuck, review exhausted, mill-merge blocked) must produce clear status.md state that mill-autorun can detect and surface to the operator
  - No interactive prompts inside Thread B's autonomous loop — every halt must commit a `blocked_reason` to `status.md` and exit cleanly

  If Thread B is designed with these constraints from day one, mill-autorun becomes a ~50-line wrapper. If not, retro-fitting autorun later requires reshuffling the orchestrator's interface.

---

## Open questions

- Does mill-start need a schema change for the new discussion.md fields, or is it additive (old hubs work, new fields optional)?
- Should Planner run in a new CC thread (Agent spawn) or as a subagent via the SDK? Same question for Reviewer/Fixer.
- Phase 2 timeout: Planner on Opus may be slow. What is the right `planner_timeout`?
