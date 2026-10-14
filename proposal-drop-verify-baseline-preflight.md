# Drop the eager verify-baseline pre-flight — background

## Why

`millpy-implement.py --stage baseline` runs before batch 1 of every task.
It executes the plan's verify commands against the task worktree and records which tests already failed,
so the later batch gates can ignore exactly those failures.
The payoff of the mechanism is "keep implementing on a broken parent branch, with the regression gate disabled for the tests that are already red" — which is the wrong direction.
Those are the tests most likely to be touched by the work in flight, and the ones the gate is least able to afford losing.

The owner's principle settles it: tests that already fail on parent should not exist.
Defective code does not belong in a parent branch, `main` included.
A verify that fails on parent is a stop condition, not a fact to record and work around.

### Evidence

In NORCE-DrillingAndWells/Models the field has never once been non-empty:
all 156 occurrences across 86 commits touching it, on every branch, read `[]`.
Every task in that repo has paid the pre-flight's full cost for an answer that was always "nothing to waive".

In millhouse's own history it has fired — six distinct non-empty captures against 121 empty ones,
plus `module_verify_baseline: pre-existing-failures` twice.
That does not argue for keeping it.
Each of those firings switched off the regression gate for tests that were already red,
in a repo whose `main` currently has nine failing unit tests.
It is #1102's argument demonstrated rather than refuted: a red parent was baselined around instead of being fixed.

### Cost

Issue #1191 measured the pre-flight at 22, 87 and 7 minutes in NORCE-DrillingAndWells/Models
for a `dotnet test` that takes about two minutes.
The 87-minute run did a single verify command
(`module_wide: skipped (no module-wide verify configured)`, `per_batch: computed 1`) —
no doubling and no contention from other worktrees.
The worktree was not cold in the build sense — a sibling session had built the solution in it 17 minutes earlier —
but the pre-flight was still the first *test* run in that worktree, and that turns out to matter.
Measured afterwards in a freshly spawned worktree of the same repo:
restore and build took 36 seconds, the first `dotnet test` then took 17 m 28 s,
and an immediately repeated run in the same worktree took 2 m 23 s.
A follow-up measurement in that same worktree isolated what the penalty attaches to:
deleting every `bin/` and `obj/`, rebuilding, and running the suite twice gave 2 m 19 s and 2 m 16 s.
Fresh assemblies on an already-exercised path cost nothing.
What the slow run had that the others did not was being the first execution from that worktree path at all —
consistent with the machine's Cortex XDR evaluating an unknown path once, though that is not proven.

Part of the 87 minutes is therefore that penalty, and the rest is still unexplained.
Explaining it is the companion instrumentation task's job, not this one's.
Note what the penalty means for this task: removing the pre-flight moves that first-run cost to batch 1's first verify rather than eliminating it.
The saving is one suite run per task.
The case for removal rests on what the mechanism does to the gate, not on the clock.

## What needs to happen

Remove the mechanism outright.
Do not make it lazy, and do not replace it with a cheaper parent-branch check —
whatever gate already keeps the parent green (CI, the PR that merged into it, `mill-merge`'s own verify) is the thing that should be keeping it green,
and re-establishing that per task duplicates it.

In scope for removal:

- `plugins/mill/scripts/_verify_baseline.py` in its entirety.
- The `--stage baseline` branch of `plugins/mill/scripts/millpy-implement.py`, including `_baseline_preflight_skip_reason`, `_run_baseline_stage` and `_run_module_wide_standalone`.
- `verify_baseline_failures` and `module_verify_baseline` in `_status.py` (getters, setters, and the status.md fields themselves).
- The baseline-aware filtering in `_implementer_common._run_verify_gates`, so a gate means "this batch's verify passes", full stop.
- `plugins/mill/skills/mill-go-base/SKILL.md` section "0.5. Baseline pre-flight" and the speculative early launch in the entry-gate-wait section, including the `<worktree_root>/.millhouse/baseline-preflight-log.txt` handshake between them.
- `pipeline.baseline_verify_timeout_minutes` from both `mill-config.yaml` and `plugins/mill/templates/mill-config.yaml` (the two must stay in sync).
- `plugins/mill/integration_tests/test-baseline-waiver.py`, whose whole subject is the waiver behaviour.
- The `--stage baseline` references in `millpy-merge-in-subagent.py`.

Explicitly NOT in scope — a removal that greps for the word "baseline" will take these with it:

- `pipeline.done_gate_baseline_preflight` and `_done_gate.run_preflight`, that is mill-go-base section 0.55, which sits directly above 0.5 and shares the name.
  It is a different, opt-in mechanism: it captures a self-capturing regression or snapshot suite's baseline from the pre-implementation commit so Handoff can compare against it.
  It stays.
- Anything in a consuming repo. In NORCE-DrillingAndWells/Models the `NORCE.Models.NumericalBaseline` project, `.scratch/numerical-baseline/` and `-p:RunBaseline=true` catch solver-numerics drift and are critical.
  Mill does not invoke them today and must not start.

## Consequences to accept

With strict gates, a batch whose own verify command covers an already-broken test will fail that gate and halt the task.
That is the intended behaviour: the agent investigates, and if parent is genuinely red, the task stops and says so.
It is a live risk in millhouse specifically, whose `main` has nine failing unit tests
(`test-bg-liveness.py`, `test-long-path.py`, `test-mill-go-base-agent-only.py`, `test-junction.py`, `test-millpy-validate-plan.py`, `test-phase-wait.py`, `test-shortcut-wrapper.py`, `test-safe-rmtree.py`, `test-plan-validate.py`).
Fixing those is not part of this task, but it should be sequenced soon after it.

## Related

- #1102 — the original argument, closed as consolidated into a wiki task `mill-infra-reliability-misc-r2` that was never created. That is why the pre-flight was still running.
- #1191 — the measurements above.
- #1098, #1101 — earlier optimisations of the mechanism this task removes.
- The companion task on instrumenting and bounding the verify runner, which covers the unexplained 87 minutes and applies to the verify sites that survive this removal.
