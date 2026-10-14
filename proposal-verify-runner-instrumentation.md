# Instrument and bound the verify runner — background

## Why

A single verify command took 87 minutes in NORCE-DrillingAndWells/Models on 2026-10-13.
Establishing why took two days and three sessions of transcript archaeology,
because the runner recorded nothing but `[mill-bg] HEARTBEAT` every 30 seconds
and then died with the worktree at teardown.

The cause is now known, and it sits in the consuming repo rather than in mill.
`NORCE.Models.Tests/Cuttings/CuttingsFixtureBootstrap.cs` is a `[SetUpFixture]` that runs whenever the gitignored
fixture CSVs under `NORCE.CommonLib.Harness/Fixtures/cuttings/` are missing — which is true in every fresh worktree.
It shells out to `dotnet run --project NORCE.CommonLib.Harness.csproj` with stdout and stderr redirected,
and calls `StandardOutput.ReadToEnd()` before `WaitForExit(300_000)`.
`dotnet run` starts MSBuild nodes with `/nodeReuse:true`; those nodes inherit the pipe handles and outlive the harness,
so `ReadToEnd` blocks until they hit their idle timeout, around 15 minutes.
The 300-second `WaitForExit` never fires, because the read blocks first.
The timeline from a freshly spawned worktree confirms it: testhost at 09:42:48, thirteen `/nodeReuse:true` nodes at
09:42:55 and 09:43:01, fixture CSVs written 09:43:13, run ending around 10:00.
A second run in the same worktree, with the fixtures now present and no harness, took 2 m 23 s.

That also explains the shape of the thing: only a worktree's *first* run is slow, whoever runs it —
the pre-flight, batch 1, or a person at a prompt.
The 87-minute case was the same mechanism with the nodes held alive longer.

The bug is theirs to fix and they are fixing it.
What belongs here is the two days, not the bug.
Wall time per command and a heartbeat naming what is running would have shown a single command sitting at 15 minutes
on its first invocation in a fresh worktree, and the inherited-pipe signature is recognisable from there.
Instead the only durable artifact was "the PID is still alive", which is compatible with every hypothesis at once.

This is not a pre-flight problem.
The pre-flight is being removed by the companion task, but the same runner executes the batch gates,
the merge-in recompute and the done-gate, and the same blind spot covers all of them.

## What needs to happen

Make a running verify observable, and bound it.

- **START and END lines per command.** `START <cmd> cwd=<cwd>` when a verify command is launched, and `END exit=<rc> wall=<s>` when it returns, written to the job's log. Wall time belongs in the JSON summary too, so an orchestrator and a user can see it without reading the log.
- **A first-run-in-this-worktree flag.** A wall time means little without knowing whether it was that worktree's first verify. It is the axis the NORCE case fell along, and a one-off bootstrap that only fires on a cold worktree is a general shape, not a NORCE peculiarity. Note what the flag must mean: first run in the worktree, not first run after a build. Deleting `bin/` and `obj/` and rebuilding gave 2 m 19 s against 2 m 16 s warm, so the build boundary is not where the cost lives.
- **Don't inherit the same pipe trap.** The runner captures output with `subprocess.run(..., capture_output=True)`, which waits for EOF on the pipe — not for the child to exit. Any verify command that starts `dotnet` with MSBuild node reuse hands those pipe handles to nodes that outlive it, and mill blocks for their idle timeout exactly as the NORCE harness did. Redirect to a file and read it after exit, or set `MSBUILDDISABLENODEREUSE=1` in the verify subprocess's environment. Reaching a timeout is not a defence here: it converts a silent hang into a failed gate, which is better but still wrong. Both remedies are confirmed to work: the reporting repo applied them to its own harness launch — `MSBUILDDISABLENODEREUSE=1` plus `DOTNET_CLI_USE_MSBUILD_SERVER=0`, and an asynchronous read alongside `WaitForExit(timeout)` — and a fixtureless verify went from about 18 minutes to 163 seconds.
- **Heartbeats that say something.** `millpy-bg.py` emits a bare `[mill-bg] HEARTBEAT` every 30 seconds (`_HEARTBEAT_INTERVAL_S`). It should name the command currently running and how long it has been running, so "slow" can be told from "stuck" while it is still happening rather than afterwards.
- **Logs that survive teardown.** The log lived in the worktree's `.scratch/` and was deleted with the worktree. At minimum the summary and timing lines must be copied into durable state before the worktree goes away.
- **A default timeout that fails loudly.** Generous enough not to kill a legitimately slow suite, and the number has to be chosen against real suites rather than against a bug. A 30-minute floor was proposed for the reporting repo while its first run took 17 m 28 s. That run is now 163 seconds — the bootstrap is fixed — so no repo in play needs a floor anywhere near that, and the real suites are 2 to 4 minutes. Size the default so a genuinely slow suite survives it, and let a repo raise it in config. The timeout must fail the gate visibly. The old `baseline_verify_timeout_minutes` fail-safe converted a timeout into "leave the baseline unset", which silently degraded to a stricter gate; that fallback disappears with the mechanism it belonged to, and nothing should replace it with another quiet degradation.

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
