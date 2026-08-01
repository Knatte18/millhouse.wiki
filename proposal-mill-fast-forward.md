# mill-fast-forward: skip-review pipeline for simple/mechanical tasks — background

## Why

The full pipeline (mill-start discussion + review, mill-plan + plan-review,
mill-go implement + code-review, per-round fixer loops) is overkill for
genuinely simple or mechanical tasks — small doc fixes, one-line config
changes, renames, anything where the "review" step would just be reading the
same three lines back. Today there's no shortcut: every task pays the full
discuss/plan/review/implement/review cost regardless of size.

## What needs to happen

A new skill (working name `mill-fast-forward`, invoked in an already-spawned
worktree, same entry shape as `mill-start`/`mill-plan`/`mill-go`) that:

1. Reads the task the same way `mill-start` does — `00-overview.md`,
   `_mill/status.md`, any existing discussion/plan content if present.
2. Skips discussion rounds, plan-review rounds, and code-review rounds
   entirely — no reviewer dispatch at all.
3. Makes the fix directly itself (single agent, no implementer/reviewer
   split), commits, and runs the task's `verify:` command before declaring
   done — reusing mill-go's existing "done gate" concept
   (mill-go/SKILL.md ~L877-937: don't set `phase: done` if verify fails;
   leave phase where it was so the operator can inspect).
4. On verify success, calls `_status.append_phase(status_path, "done",
   timestamp)` directly — confirmed `done` is the correct terminal value
   (mill-go's phase table treats `phase: done` as "task complete, suggest
   `/mill-finalize`"; mill-merge's Step reads `phase: done` to decide
   whether to proceed with squash).

## Dependencies / open questions

- **Eligibility gate**: who decides a task qualifies as "simple enough" to
  fast-forward? Leaning toward: the operator's choice to invoke this skill
  *is* the gate (no automatic heuristic inside the skill) — same trust
  model as `mill-start` not second-guessing why the operator started a
  task. Needs a decision during planning.
- **Discussion/plan artifacts**: does fast-forward still write anything to
  `00-discussion.md` / `plan/` (even a one-line "skipped, fast-forwarded"
  note), or jump straight from `00-overview.md` to a commit with no
  intermediate artifacts at all? Affects what `mill-merge`/`mill-finalize`
  expect to find later.
- **Entry phase**: should this be callable from any starting phase (fresh
  `discussed`-less task, already-`discussed`, already-`planned`), or only
  from one specific starting point? Affects how much of mill-start's
  overview-reading logic needs to be duplicated vs. reused.
- **Failure handling**: if the direct fix doesn't actually satisfy `verify:`,
  does the skill retry itself N times, or immediately halt and hand back to
  the operator (no fixer-review loop since there's no reviewer to generate
  fix instructions)? Leaning toward immediate halt — matches "no review
  loop" being the whole point of this skill.
- Naming: `mill-fast-forward` vs. something shorter (`mill-quick`,
  `mill-yolo`) — bikeshed during planning, not blocking.

## Related

Self-discovered during a live session, direct feature request from the
operator (no GitHub issue). Sibling in spirit to `phase-wait-gate`
(already implemented) but orthogonal — that one collapses *waiting* between
pipeline stages; this one collapses the *stages* themselves for
low-risk tasks.
