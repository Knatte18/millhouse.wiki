# Blocking phase-wait gate for mill-plan/mill-go chaining — background

## Why

Today, starting `mill-go` in a fresh thread B while `mill-plan` is still running in thread A gets you a hard halt: mill-go's entry-gate phase table (mill-go/SKILL.md ~76-83) sees `phase` in `discussed`/`discussing`/`planning` and tells the operator to finish mill-plan first, then come back and start mill-go manually. Same shape for mill-plan vis-a-vis mill-start (mill-plan/SKILL.md 32-39, waiting on `phase: discussed`). The operator has to sit and watch thread A, then manually type the next command the moment it's ready.

## What needs to happen

Instead of halting, the entry-gate's "not ready yet" branch should invoke the harness's Bash tool with `run_in_background: true` and a shell `until`-loop that polls the relevant `status.md`/overview field on an interval (e.g. every 10s) and exits once the condition is met — the harness delivers a single completion notification with zero Claude token spend while it waits, and the orchestrator then resumes and proceeds with the normal entry flow. (Not the harness's separate `Monitor` tool — that's for repeated/indefinite notifications, e.g. "tell me every time X happens", and stays armed until timeout even after a one-shot condition has already fired. A single "tell me once X is ready" wait is exactly Bash `run_in_background`'s documented use case.)

**Readiness signal per skill (confirmed by reading the actual SKILL.md gates, not just guessing):**

- mill-go should poll for `status.md`'s `phase: planned` specifically — not `approved: true` in `00-overview.md` alone. `approved: true` is written earlier and independently, at Phase: Plan Review's 4a/4b/4c (mill-plan/SKILL.md ~208-236), while the phase at that point is still `plan-review-rN`/`plan-fix-rN`. `phase: planned` is only written later, at Handoff (mill-plan/SKILL.md ~260-262), which itself re-checks `approved: true` as a guard before flipping phase. So `phase: planned` never appears without `approved: true` already being true, but the reverse isn't so — polling `approved: true` alone risks waking mill-go into a state its own phase-table gate would still reject (mid-Handoff). mill-go's real entry-gate already checks both fields (phase table + a separate `approved: true` confirmation step right after), so the waiter should mirror that: poll for `phase: planned`.
- mill-plan should poll for `status.md`'s `phase: discussed`, written by mill-start at Handoff (mill-start/SKILL.md 236, and 228 for the discussion-fix branch).

**Mechanism:** no new Python poller script needed — the harness's Bash `run_in_background` already supports exactly this pattern (blocking `until`-loop, e.g. `until grep -q '^phase: planned' _mill/status.md; do sleep 10; done`, single notification on exit, no per-check token spend). The work is wiring this into the two SKILL.md entry-gates: when the phase check finds "not ready", dispatch the poll loop via Bash `run_in_background` instead of halting, then fall through to the normal ready-path once the notification arrives.

## Dependencies / open questions

- Needs a timeout / escape hatch (e.g. give up after N minutes, or let the operator interrupt) — otherwise a stuck or abandoned upstream run (mill-plan crashing mid-review, mill-start being abandoned) blocks thread B indefinitely.
- Should the wait be opt-in (explicit flag/phrase) or the automatic default behavior whenever the entry-gate would otherwise halt on a not-ready phase? Needs a decision during planning.
- Worth checking whether the existing `_bg.check_bg_status()` "orchestrator owns the poll cadence" pattern (used elsewhere for background workers) should be left alone or whether this new gate should reuse/extend it — investigation so far found no existing blocking-wait-with-sleep helper anywhere in `plugins/mill/scripts/`.

## Related

Self-discovered during a live session while triaging GitHub issues into wiki tasks on branch `main` (no specific issue number — a direct feature request from the operator).
