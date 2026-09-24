# Tasks

# Layer A

## **#000:** Repair two failing unit tests on main [A]
[fix-stale-unit-tests](proposal-fix-stale-unit-tests.md)

test-millpy-validate-plan mock lacks the new done_gate kwarg, and test-mill-go-base-agent-only still bans the literal millpy-bg, which SKILL.md now legitimately uses.

## **#001:** Entry-gate wait: drop nonexistent Monitor persistent:true [A]
[monitor-persistent-entry-wait](proposal-monitor-persistent-entry-wait.md)

mill-plan and mill-go-base tell the orchestrator to call Monitor with persistent: true, but the harness has no such parameter and caps the wait at ~30m, well under entry_wait_timeout_minutes.
