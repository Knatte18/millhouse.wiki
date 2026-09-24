# Tasks

# Done

## **#000:** Repair two failing unit tests on main
[fix-stale-unit-tests](proposal-fix-stale-unit-tests.md) [done]

test-millpy-validate-plan mock lacks the new done_gate kwarg, and test-mill-go-base-agent-only still bans the literal millpy-bg, which SKILL.md now legitimately uses.

## **#002:** mill-go-base / mill-plan documentation gaps
[mill-go-plan-doc-gaps](proposal-mill-go-plan-doc-gaps.md) [done]
Depends on: #???: monitor-persistent-entry-wait (missing)

Undocumented or misleading behaviour: inferred success logging on the plain finalize path, re-dispatch idempotency for Commit: none cards with external side effects, and the plan done_gate Decision that never reaches mill-config.yaml.
