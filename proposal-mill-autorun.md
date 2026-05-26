# mill-autorun — background

## Why

Even with task 30's orchestrator architecture (Thread A discussion, Thread B autonomous coordinator), operator must still manually trigger Thread B after Thread A commits `discussion.md`. That manual hand-off is the last barrier to full claim-to-merge autonomy.

`pipeline.auto_merge: true` and `mill-start --auto` (41) already remove operator intervention from *within* a phase. mill-autorun closes the gap *between* phases.

## What

A thin operator-facing skill:

```
/mill-autorun [--slug <slug>]
```

Flow:

1. Invoke `mill-spawn [--slug <slug>]` → claim task, create worktree.
2. Spawn Thread A (Opus) with `/mill-start --auto` → writes discussion.md, commits + pushes, terminates. Phase=discussed.
3. Poll `status.md phase` until it transitions to `discussed` (or `blocked`).
4. Spawn Thread B (Sonnet orchestrator from task 30) → handles plan + implement + review + merge + self-report autonomously.
5. Return to operator when `Home.md` shows `[done]` (or `[pr-pending]` / blocked).

Implementation is essentially:
- mill-spawn invocation (operator-known)
- Two `Task tool` spawns (Opus for A, Sonnet for B) with explicit prompts
- Phase-poll loop with timeout + halt detection
- Final report

Estimated ~50 lines of Python + a short SKILL.md.

## Dependencies

- **Task 30 (mill-orchestrator)** is hard prerequisite. mill-autorun is a wrapper around Thread B's entry-point. If 30's Thread B isn't programmatically invokable (operator-free), autorun can't drive it.
- **Task 46 (home-md-states-teardown-split)** preferred but not required — gives autorun cleaner status signals (`[ready-to-merge]` vs `[done]` vs `[pr-pending]`).
- **Task wiki-flip-in-merge** preferred — without it, schema-coupled tasks halt autorun on the manual wiki migration step.

## Open questions

- Should autorun support batched runs (claim N tasks in sequence) or just one-at-a-time?
- How does autorun handle halt-paths (stuck implementer, review exhausted, PR-pending) — abort entire pipeline, or fire notification + wait?
- Does autorun spawn Thread B as a new Claude Code session, or invoke the orchestrator skill inline in the current thread? (Latter is simpler; former isolates context budget.)
- Backoff / retry policy for transient failures (rate-limit, network).
- Cost concern: Opus subagent in Thread A burns tokens — should there be a fallback (`--auto-light` that uses Sonnet for discussion)?

## Not-goals

- Not a daemon. mill-autorun is a one-shot pipeline; it does not loop, drain a queue, or watch for new tasks. (That's task 16's mill-autofix territory.)
- Not a replacement for individual skills. `/mill-spawn`, `/mill-start`, `/mill-go` etc. remain usable standalone for non-autonomous workflows.
