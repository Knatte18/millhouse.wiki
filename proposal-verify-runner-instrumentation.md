# Instrument and bound the verify runner — background

## Why

A single verify command took 87 minutes and nobody can say why.

Measured in NORCE-DrillingAndWells/Models on 2026-10-13, from the task session's transcript.
The pre-flight job ran exactly one command — its summary lines read
`module_wide: skipped (no module-wide verify configured)` and `per_batch: computed 1` —
and that command, `dotnet test NORCE.Models.Tests --nologo -clp:ErrorsOnly`, normally finishes in about two minutes.

Every cheap explanation was checked and ruled out:

- **Not a doubled run.** One command, one run.
- **Not the build.** A sibling session had already built the solution in that same worktree 17 minutes earlier, and restore plus build in a freshly spawned worktree of that repo measures 36 seconds.
- **Partly a first-execution-from-a-new-path penalty, which is its own finding.** In that freshly spawned worktree the first `dotnet test` took 17 m 28 s and an immediately repeated run took 2 m 23 s. A follow-up run isolated what the penalty attaches to: deleting every `bin/` and `obj/`, rebuilding and running twice gave 2 m 19 s and 2 m 16 s, so fresh assemblies on an already-exercised path cost nothing. What the slow run had was being the first execution from that worktree path at all — consistent with the machine's Cortex XDR evaluating an unknown path once, not proven. The 87-minute job was also its worktree's first run, so it is the same phenomenon several times over. It narrows the gap; it does not close it.
- **Not contention.** A scan of every session transcript on the machine found no other `dotnet build/test/run` between 11:30Z and 13:17Z. There is no `NuGet.config` and no `Directory.Build.props`, so all worktrees share the warm global package folder.
- **Not a dead worker.** `[mill-bg] HEARTBEAT` arrived every 30 seconds throughout, and `check_bg_status` reported the same live PID at 11:51Z and at 13:04Z.

So the worker lived and the clock ran, and that is the entire extent of what the logs can tell us.
Whatever the `dotnet` child was doing for 85 minutes left no trace, because the log carried nothing but heartbeats
and then died with the worktree at teardown.

This is not a pre-flight problem.
The pre-flight is being removed by the companion task, but the same runner executes the batch gates,
the merge-in recompute and the done-gate, and the same blind spot covers all of them.
The next 87 minutes will land somewhere else and be exactly as unexplainable.

## What needs to happen

Make a running verify observable, and bound it.

- **START and END lines per command.** `START <cmd> cwd=<cwd>` when a verify command is launched, and `END exit=<rc> wall=<s>` when it returns, written to the job's log. Wall time belongs in the JSON summary too, so an orchestrator and a user can see it without reading the log.
- **Enough detail to recognise the first-run penalty.** A run's wall time means little without knowing whether it was the first execution from that worktree path. Record that flag — and note what it must mean: first run in the worktree, not first run after a build. The two were measured apart, and only the former carries the penalty. Separating build time from test time is worth doing where the runner can see the boundary, but the build is seconds either way; the flag is what makes the number readable.
- **Heartbeats that say something.** `millpy-bg.py` emits a bare `[mill-bg] HEARTBEAT` every 30 seconds (`_HEARTBEAT_INTERVAL_S`). It should name the command currently running and how long it has been running, so "slow" can be told from "stuck" while it is still happening rather than afterwards.
- **Logs that survive teardown.** The log lived in the worktree's `.scratch/` and was deleted with the worktree. At minimum the summary and timing lines must be copied into durable state before the worktree goes away.
- **A default timeout that fails loudly.** Generous enough not to kill a legitimately slow suite. Beware the obvious number: a 15-to-20-minute default, sized from the reporting repo's 2-to-4-minute warm suite, would have killed that repo's legitimate 17 m 28 s first run. The default has to clear the first-run penalty, so 30 minutes is a safer floor for that repo, or the ceiling has to be first-run aware. The timeout must fail the gate visibly. The old `baseline_verify_timeout_minutes` fail-safe converted a timeout into "leave the baseline unset", which silently degraded to a stricter gate; that fallback disappears with the mechanism it belonged to, and nothing should replace it with another quiet degradation.

Applies to the verify sites that survive the pre-flight removal:
`_implementer_common._run_verify_gate` and `_run_verify_gates`, `_done_gate.run_gate` and `run_preflight`,
and the merge-in recompute path.

## Open question

The penalty itself is unexplained and worth one cheap experiment on the next freshly spawned worktree:
run its very first `dotnet test` with `--logger trx` and CPU sampling, and read the per-test durations.
Uniformly slower tests point at path-reputation scanning or IO; a handful of slow ones point at something test-specific.

Note where the fix would then live.
If it is the endpoint-protection agent evaluating an unknown path, the remedy is an exclusion for the worktrees container, not anything in mill.
This task's deliverable is making the next occurrence legible, either way — not curing it.

## Dependencies

Sequenced after the pre-flight removal task.
That task deletes `_verify_baseline.py`, the `--stage baseline` branch and `pipeline.baseline_verify_timeout_minutes`;
instrumenting code that is about to be deleted is wasted work, and the new timeout default replaces the removed knob
rather than sitting beside it.

## Related

- #1191 — the measurements and the four instrumentation asks above.
- #1102 — the pre-flight removal argument, handled by the companion task.
- LoomYard#609 — the verification protocol this repo needs, including durable logs and a timeout.
