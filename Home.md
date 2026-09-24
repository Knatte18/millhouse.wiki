# Tasks

# Layer A

## **#000:** Repair two failing unit tests on main [A]
[fix-stale-unit-tests](proposal-fix-stale-unit-tests.md) [ready-to-merge]

test-millpy-validate-plan mock lacks the new done_gate kwarg, and test-mill-go-base-agent-only still bans the literal millpy-bg, which SKILL.md now legitimately uses.

## **#004:** Auto-name task sessions <slug>:<phase> [A]
[session-naming](proposal-session-naming.md) [ready-to-merge]

Sessions can only be named via claude -n or /rename, so mill should pass -n <slug>:<phase> where it launches claude, or print the ready command where it only tells the user to open the next session.

# Layer B

## **#001:** Entry-gate wait: drop nonexistent Monitor persistent:true [B]
[monitor-persistent-entry-wait](proposal-monitor-persistent-entry-wait.md) [ready-to-merge]
Depends on: #000

mill-plan and mill-go-base tell the orchestrator to call Monitor with persistent: true, but the harness has no such parameter and caps the wait at ~30m, well under entry_wait_timeout_minutes.

# Layer C

## **#002:** mill-go-base / mill-plan documentation gaps [C]
[mill-go-plan-doc-gaps](proposal-mill-go-plan-doc-gaps.md) [active]
Depends on: #001

Undocumented or misleading behaviour: inferred success logging on the plain finalize path, re-dispatch idempotency for Commit: none cards with external side effects, and the plan done_gate Decision that never reaches mill-config.yaml.

# Done

## **#003:** _plan_validate and baseline verify gate gaps
[plan-verify-gate-gaps](proposal-plan-verify-gate-gaps.md) [done]
Depends on: #000

_plan_validate should locate indent-drift errors by line and enforce a 1-based card start (or the review template should be reworded), and the baseline verify computation should not record zero failures when a compound && command short-circuits early.
