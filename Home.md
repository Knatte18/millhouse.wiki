# Tasks

# Layer A

## **#002:** Drop the eager verify-baseline pre-flight [A]
[drop-verify-baseline-preflight](proposal-drop-verify-baseline-preflight.md) [active]

millpy-implement --stage baseline runs before batch 1 of every task, records which tests already fail on the parent, and lets the batch gates waive exactly those. That keeps implementation going on a broken parent with the regression gate switched off for the reddest tests. The owner's principle is that such tests should not exist: a verify that fails on parent is a stop condition, not a fact to work around. Remove the mechanism outright -- not lazily, and with no cheaper replacement check, since whatever already keeps the parent green is the thing that should. In NORCE-DrillingAndWells/Models the field has never been non-empty in 156 recorded values; in millhouse it has fired six times, each time disabling the gate for already-red tests. Scope note: mill-go-base section 0.55 (done_gate_baseline_preflight) shares the name but is a different mechanism and stays.

# Layer B

## **#003:** Instrument and bound the verify runner [B]
[verify-runner-instrumentation](proposal-verify-runner-instrumentation.md)
Depends on: #002

A single dotnet test took 87 minutes in NORCE-DrillingAndWells/Models and the cause is still unknown. A doubled run, the build itself, machine contention and a dead worker were each ruled out; heartbeats arrived every 30 seconds and the worker PID stayed alive, which is the entire extent of what the logs can say, and the log then died with the worktree at teardown. One real finding came out of the hunt: the first execution from a newly created worktree path takes 17m28s against 2m23s for a repeat, while deleting bin/obj and rebuilding on an already-exercised path costs nothing -- so the penalty attaches to the path, not the build, and a timeout sized from the warm suite would kill legitimate runs. The same runner drives the batch gates, the merge-in recompute and the done-gate, so the blind spot outlives the pre-flight being removed separately. Add START and END lines per command with wall time and exit code, flag whether a run is the first from its worktree path, make the heartbeat name the running command and its elapsed time, copy timing lines into state that survives teardown, and add a generous default timeout that fails the gate loudly.

# Done

## **#000:** mill-merge: run the deterministic path as one script
[mill-merge-script](proposal-mill-merge-script.md) [done]

Replace the 591-line mill-merge SKILL.md turn-by-turn path with millpy-merge.py that runs entry checks, PR-state gate, lock, cleanup commit, archive tag, Home.md done, lock release and report in one call, returning JSON; the model is only called for mill-merge-in conflicts, dead-parent confirmation and halts. Adds per-step timing.

## **#001:** Migrate mill's generic skills to the shared scribe plugin
[scribe-migration](proposal-scribe-migration.md) [done]

Issue #1170, millhouse side: delete mill's generic prose/conversation/code-quality/code-comments/testing/handoff, move the csharp and python plugins' skills into scribe and drop the golang/csharp/python plugins, keep a thin mill-specific layer building on scribe:<skill>, rewrite mill:<skill> references to scribe:<skill>, and make mill-setup check scribe@scribe is installed.
