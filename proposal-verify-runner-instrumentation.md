# Instrument and bound the verify runner — background

## Why

A single verify command took 87 minutes and nobody can say why.

Measured in NORCE-DrillingAndWells/Models on 2026-10-13, from the task session's transcript.
The pre-flight job ran exactly one command — its summary lines read
`module_wide: skipped (no module-wide verify configured)` and `per_batch: computed 1` —
and that command, `dotnet test NORCE.Models.Tests --nologo -clp:ErrorsOnly`, normally finishes in about two minutes.

Every cheap explanation was checked and ruled out:

- **Not a doubled run.** One command, one run.
- **Not a cold worktree.** A sibling session had already built the solution in that same worktree 17 minutes earlier. A cold `dotnet test` in a freshly spawned worktree of that repo, with a warm global NuGet cache, measures 36 seconds.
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
- **Heartbeats that say something.** `millpy-bg.py` emits a bare `[mill-bg] HEARTBEAT` every 30 seconds (`_HEARTBEAT_INTERVAL_S`). It should name the command currently running and how long it has been running, so "slow" can be told from "stuck" while it is still happening rather than afterwards.
- **Logs that survive teardown.** The log lived in the worktree's `.scratch/` and was deleted with the worktree. At minimum the summary and timing lines must be copied into durable state before the worktree goes away.
- **A default timeout that fails loudly.** Generous enough not to kill a legitimately slow suite — in the reporting repo the fast suite takes 2 to 4 minutes and the slow tests about 2, so 15 to 20 minutes is a reasonable starting default. It must fail the gate visibly. The old `baseline_verify_timeout_minutes` fail-safe converted a timeout into "leave the baseline unset", which silently degraded to a stricter gate; that fallback disappears with the mechanism it belonged to, and nothing should replace it with another quiet degradation.

Applies to the verify sites that survive the pre-flight removal:
`_implementer_common._run_verify_gate` and `_run_verify_gates`, `_done_gate.run_gate` and `run_preflight`,
and the merge-in recompute path.

## Dependencies

Sequenced after the pre-flight removal task.
That task deletes `_verify_baseline.py`, the `--stage baseline` branch and `pipeline.baseline_verify_timeout_minutes`;
instrumenting code that is about to be deleted is wasted work, and the new timeout default replaces the removed knob
rather than sitting beside it.

## Related

- #1191 — the measurements and the four instrumentation asks above.
- #1102 — the pre-flight removal argument, handled by the companion task.
- LoomYard#609 — the verification protocol this repo needs, including durable logs and a timeout.
