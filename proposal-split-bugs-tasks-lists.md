# Separate bugs and enhancements — background

## Why

Bugs and enhancements have categorically different work shapes:

- **Bugs** are quick-fixes — prose changes, small refactors, isolated assertion failures. CC can usually resolve them autonomously: pick from queue, plan, implement, review, merge. User attention is needed only for unusual blockers.
- **Enhancements** are design changes — new features, architectural shifts, cross-cutting refactors. These require explicit user discussion (`mill-start`) before any plan can be written. Autonomous picking would produce bad designs.

Today they share `Home.md` under `## Bugs` and `## Enhancements` section headings (added 2026-04-27 as a temporary group-and-sort). A permanent split would let an autonomous bug-runner work the bug queue without blocking on user input, while enhancements stay in the human-driven discussion → plan → implementation flow.

## Design questions

- **Data model.** One `Home.md` with two sections (current state)? Two separate files (`Home.md` for enhancements, `Bugs.md` for bugs)? GH Issues as the canonical bug queue + `Home.md` for enhancements only?
- **Sidebar shape.** Two parallel lists, merged with category icons, or grouped section headers within the existing `_Sidebar.md`?
- **Routing.** `mill-ghissues-to-tasks` should auto-classify each incoming GH issue as bug-or-enhancement. Heuristic candidates: GH labels, body length, whether the issue describes a fix or a feature.
- **Workflow.** Bug-flow: spawn → plan → go → merge with no `mill-start` discussion phase? Or always go through discussion but in a minimal "confirm-only" mode? Enhancement-flow keeps current discussion-driven flow.
- **`mill-spawn` picker.** Two queues with separate pickers, or one queue with a `--bug` flag, or auto-classified at pick-time.
- **Autonomous bug-runner.** Daemon-like loop: pick top bug → minimal mill-start (auto-skip if `[bug]` tag) → mill-plan → mill-go → mill-merge → repeat. Halt on stuck-state or unusual review-pushback.

## Dependencies / open questions

- `mill-ghissues-to-tasks` needs auto-classification (label-driven heuristic at minimum).
- Existing 6 bugs in Home.md (currently numbered 1-6 after the 2026-04-27 regroup) need a migration path under whatever data model wins.
- SKILL.md updates for `mill-spawn` / `mill-start` / `mill-go` if bug-flow skips or compresses the discussion phase.
- Coupling with `wiki-commit-noise` — autonomous bug-runner would multiply commit volume; the noise-reduction work in that task may need to land first or in tandem.

## Related

- 2026-04-27 `Home.md` regroup: `## Bugs` / `## Enhancements` section headings as starting point and proof-of-concept that the parser tolerates non-task `##` headings.
- `mill-ghissues-to-tasks` (existing skill) — the natural home for the auto-classification heuristic.
- `wiki-commit-noise` — related lifecycle concern for any high-volume autonomous flow.
