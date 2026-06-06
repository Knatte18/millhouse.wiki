# Replace subprocess dispatch with Claude Code Agent tool -- background

## Why

millpy-bg.py uses Python `subprocess` to spawn background workers (review scripts, implementers, etc.) and writes a log file that the skill polls for the `[mill-bg] EXIT` marker. The psmux layer that routes these spawns through the VS Code terminal has been unreliable from the start: EXIT markers go missing, wrapper PIDs die before writing completion, and the polling loop has no safe fallback. Issue #420 is a direct symptom. The root problem is that subprocess-based background dispatch is fundamentally fragile on Windows -- process lifetime, stdio flushing, and session cleanup are all unpredictable.

## What needs to happen

Replace the subprocess dispatch layer with Claude Code Agent-tool calls. Instead of spawning `millpy-review-discussion.py` as a subprocess, the skill invokes it as an inline subagent via the Agent tool -- the same mechanism Claude Code uses for all subagent work. The skill awaits the result directly, with no log-file polling, no PID tracking, and no EXIT marker.

Concretely:

1. Identify all call sites where millpy-bg.py is currently used (review-discussion, review-plan, review-code, implement).
2. For each call site, replace the `millpy-bg` invocation in the SKILL.md with an Agent-tool call.
3. Retire millpy-bg.py, _bg.py, and check_bg_status once all call sites are migrated.
4. Update all SKILL.md instructions that reference the millpy-bg polling pattern.

## Decisions

- **Agent tool is the default dispatcher.** No config flag -- Agent replaces subprocess unconditionally.

## Open questions

- Do review scripts need refactoring to return structured output to the calling skill rather than writing files to disk?
- What is the migration order -- review first, then implementer, or all at once?

## Deadline

15. juni 2026.
