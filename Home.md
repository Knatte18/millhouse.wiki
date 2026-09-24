# Tasks

# Done

## **#000:** Repair two failing unit tests on main
[fix-stale-unit-tests](proposal-fix-stale-unit-tests.md) [done]

test-millpy-validate-plan mock lacks the new done_gate kwarg, and test-mill-go-base-agent-only still bans the literal millpy-bg, which SKILL.md now legitimately uses.

## **#001:** Entry-gate wait: drop nonexistent Monitor persistent:true
[monitor-persistent-entry-wait](proposal-monitor-persistent-entry-wait.md) [done]
Depends on: #000

mill-plan and mill-go-base tell the orchestrator to call Monitor with persistent: true, but the harness has no such parameter and caps the wait at ~30m, well under entry_wait_timeout_minutes.

## **#002:** mill-go-base / mill-plan documentation gaps
[mill-go-plan-doc-gaps](proposal-mill-go-plan-doc-gaps.md) [done]
Depends on: #001

Undocumented or misleading behaviour: inferred success logging on the plain finalize path, re-dispatch idempotency for Commit: none cards with external side effects, and the plan done_gate Decision that never reaches mill-config.yaml.

## **#004:** Auto-name task sessions <slug>:<phase>
[session-naming](proposal-session-naming.md) [done]

Sessions can only be named via claude -n or /rename, so mill should pass -n <slug>:<phase> where it launches claude, or print the ready command where it only tells the user to open the next session.
