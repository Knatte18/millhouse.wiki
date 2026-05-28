# Wiki-daemon + bg-worker + test-suite robustness on Windows

## Why

Four cross-cutting infrastructure bugs that surfaced after the V3 wiki daemon went live and bg-worker became the standard implementer launcher. All four are on the client / harness / test-infra side of the daemon-or-worker boundary -- the daemon and worker themselves are healthy, but consumers don't degrade gracefully when the OS or other concurrent work disturbs them.

## What needs to happen

### `_client.set_phase` TimeoutError under concurrent daemon load (#400)

`wiki/_client.py::_connect_send_recv` calls `sock.recv(4096)` with a fixed timeout. Under concurrent writes (two tasks reaching `mill-go` Handoff or `mill-merge` simultaneously, both serializing through the daemon), the daemon is alive but momentarily busy; `recv` exceeds the timeout and raises a bare `TimeoutError` up through the skill. Manual retry succeeds immediately.

Fix: wrap the recv in a bounded retry loop (e.g. 3 attempts at 2s / 4s / 8s). After exhaustion, raise `WikiBusyError` (new) rather than raw `TimeoutError` so the caller can distinguish "daemon dead" from "daemon busy". Skills that consume `set_phase` can then retry once at the next user-action boundary instead of crashing.

**Repro:** drive two write ops (`set_phase` + `upsert_task`) against the daemon concurrently from two python processes.

### test-fold.py flaky on "daemon did not start within timeout" (#395)

`plugins/mill/unit_tests/test-fold.py` intermittently fails under cold cache + CPU load with:

```
FAIL: append to task body via daemon round-trip: daemon did not start within timeout
```

Suggests a daemon-spawn race: the test issues a round-trip before the daemon socket is reachable. Two fixes:

1. Bump the spawn timeout on Windows from its current value to ~2x.
2. Replace the fixed sleep / bare timeout with a `wait_for_socket_reachable` helper that polls `sock.connect((host, port))` with `errno.ECONNREFUSED` until success or timeout. Apply across all daemon-spawning tests.

Recommend (2): fixes the class, not the symptom.

### `_bg.is_bg_worker_alive` raises chained SystemError on Windows (#393)

Current implementation catches `OSError` from `os.kill(pid, 0)` and falls through to the log-mtime fallback. But on Windows when the PID is recycled to a process the caller has no rights to (or to certain system-process PIDs), Python's C-API can raise a chained `SystemError: <built-in function kill> returned a result with an exception set` in addition to the underlying OSError. The `except OSError as exc:` block catches the OSError but not the chained SystemError, which then propagates up through `is_bg_worker_alive` and crashes the caller.

Fix: catch `OSError, SystemError` (or `Exception` with explicit re-raise of `KeyboardInterrupt` / `SystemExit`) in the os.kill probe. Treat any unexpected exception as "ambiguous" and fall through to the mtime fallback.

Hit during the bg-worker-and-shell-edge-cases task session after a Windows logout/login killed all psmux-spawned implementer workers.

### millpy-bg children killed by Windows logout; monitor sees stuck state (#391)

When a Windows user-session logout fires (machine sleep, RDP disconnect, explicit logout), the implementer bg-worker and its claude CLI children are SIGTERM'd. mill-go's monitor sees no further log activity; bg-log retains only `WORKER START`. Batch state in `status.md` stays at `running` indefinitely.

Two layers of fix:

1. **Detect:** mill-go monitor polls `_bg.is_bg_worker_alive` periodically while waiting for `[mill-bg] EXIT`. When the worker is gone but the log lacks EXIT, infer Windows-logout death (or any abrupt termination) and surface `stuck_type=infrastructure` with the documented recovery action.
2. **Recover:** add a `mill-go resume --from-killed <batch>` flag (or document the manual sequence) that re-fires `millpy-implement.py` with `--resume` against the same warm session ID -- the claude session itself survives the logout if it had checkpointed.

Optional: spawn the worker via `start /B` + `CREATE_BREAKAWAY_FROM_JOB` so logout doesn't propagate SIGTERM. Risk-trade: orphaned workers if the operator forgets to clean up; benefit: no death-on-logout.

## Done when

- All 4 referenced GitHub issues closed.
- `_client` retries `recv` timeouts and raises `WikiBusyError` on exhaustion.
- Daemon-spawning tests use a `wait_for_socket_reachable` helper; `test-fold.py` is no longer flaky in CI under cold cache + CPU load (10 consecutive green runs).
- `_bg.is_bg_worker_alive` returns cleanly on Windows even on chained `SystemError`.
- mill-go monitor can distinguish "worker died" from "worker working" and documents the Windows-logout recovery path.

## Sources

- #400, #395, #393, #391
