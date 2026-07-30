# Tasks

# Layer A

## **#080:** Blocking phase-wait gate for mill-plan/mill-go chaining [A]
[phase-wait-gate](proposal-phase-wait-gate.md) [ready-to-merge]

Starting mill-go in an empty thread while mill-plan still runs in another currently halts with a tell-the-operator-to-come-back message, and same for mill-plan vis-a-vis mill-start. Feature request: instead of halting, the entry-gate should invoke the harness's Monitor tool with a blocking shell until-loop that polls status.md's phase field on an interval (no per-check token spend) and resumes automatically once ready. Confirmed the exact readiness signals: mill-go should wait for phase: planned specifically (not approved: true alone, which is set earlier and independently during the Plan Review loop, before Handoff re-checks it and flips phase) -- mill-go's own entry-gate already checks both fields, so the waiter should mirror phase: planned. mill-plan should wait for phase: discussed, written by mill-start at Handoff.
