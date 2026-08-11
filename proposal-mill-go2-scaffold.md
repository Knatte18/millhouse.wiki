# mill-go2 scaffold (opt-in skill, no fork yet) — background

## Why

This is step 1 of a 3-task split of the original `mill-go2-fork-implementer` proposal
(split agreed 2026-08-11 after the task was flagged as too large for one pass). The
other two tasks are `mill-go2-fork-implementer` (fork-based implementer dispatch) and
`mill-go2-fork-fixer` (fork-based fixer/NIT-fix dispatch) — both depend on this one.

The eventual goal (see the other two tasks for the full Webster/Loomyard research and
rationale) is an experimental alternative to mill-go where the implementer and fixer
roles are dispatched via `Agent(subagent_type: "fork")` instead of a fresh cold
`Agent()` call, so each batch inherits the driver's already-loaded plan/codebase
context for free. Before either fork experiment lands, there needs to be a working,
independently-testable `/mill-go2` skill that behaves identically to `/mill-go` under a
new name — this task is exactly that, and nothing more.

## What needs to happen

- Clone mill-go's entry / prepare / `status.md` phase-gate / DAG-order / handoff
  machinery (`plugins/mill/skills/mill-go/SKILL.md`, ~1400 lines) into a new skill
  directory, e.g. `plugins/mill/skills/mill-go2/SKILL.md`, under a distinct skill name
  (`mill-go2`) so it can be invoked separately (`/mill-go2`) without touching mill-go's
  own invocation path.
- Dispatch behavior stays **unchanged** in this task: every role (implementer, fixer,
  reviewer) still uses mill-go's existing cold, non-forked `Agent()` dispatch pattern.
  Functionally, mill-go2 should behave identically to mill-go at the end of this task —
  the only difference is the name/invocation path.
- Explicitly opt-in and experimental: not wired into mill-plan's default handoff.
  mill-plan continues to hand off to `/mill-go` unless the operator explicitly invokes
  `/mill-go2`.
- Decide and document how mill-go2 avoids silently drifting out of sync with mill-go as
  mill-go itself continues to evolve (see Open questions) — this task should leave a
  clear answer for that, not just a working clone.

## Open questions

- Sync strategy: is `mill-go2/SKILL.md` a one-time fork-and-diverge (accept drift,
  mill-go2 is now its own file forever), or does it need some mechanism to periodically
  re-sync the shared (non-dispatch) machinery from mill-go? A full re-sync mechanism is
  probably out of scope for an experimental skill — leaning toward accept-drift, but
  worth deciding explicitly rather than defaulting silently.
- Does any shared machinery belong in a common helper module instead of being
  duplicated in both SKILL.md files (e.g. the phase-gate / DAG-order logic already
  lives in `_status.py` / `_plan_dag.py` — is there anything left un-factored that's
  currently only inline in mill-go/SKILL.md prose rather than in a `_*.py` helper)?
- Where does the new skill's config live — does it need its own `roles.mill-go2.*`
  section in `mill-config.yaml`/the plugin template, or does it reuse
  `roles.implementer.*` / `roles.code-review.*` etc. unchanged until the fork tasks
  actually need to diverge?

## Related

- `mill-go2-fork-implementer` — depends on this task; swaps the implement dispatch step
  to `Agent(fork)`.
- `mill-go2-fork-fixer` — depends on this task; swaps the fix dispatch step to
  `Agent(fork)`.
- `plugins/mill/skills/mill-go/SKILL.md` — the file being cloned; see its "Why not
  fork?" section (~line 399) for the baseline rationale the fork tasks reopen.
