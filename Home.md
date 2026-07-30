# Tasks

# Layer A

## **#080:** Blocking phase-wait gate for mill-plan/mill-go chaining [A]
[phase-wait-gate](proposal-phase-wait-gate.md) [active]

Starting mill-go in an empty thread while mill-plan still runs in another currently halts with a tell-the-operator-to-come-back message, and same for mill-plan vis-a-vis mill-start. Feature request: instead of halting, the entry-gate should invoke the harness's Monitor tool with a blocking shell until-loop that polls status.md's phase field on an interval (no per-check token spend) and resumes automatically once ready. Confirmed the exact readiness signals: mill-go should wait for phase: planned specifically (not approved: true alone, which is set earlier and independently during the Plan Review loop, before Handoff re-checks it and flips phase) -- mill-go's own entry-gate already checks both fields, so the waiter should mirror phase: planned. mill-plan should wait for phase: discussed, written by mill-start at Handoff.

# Done

## **#067:** Agent-dispatch boundary gaps: source-read guidance, fork directive-echo, and raw FileNotFoundError on missing agent-output
[mill-agent-dispatch-guidance-gaps](proposal-mill-agent-dispatch-guidance-gaps.md) [done]

mill-plan/mill-start give no guidance that source-code reads for plan/discussion accuracy must target the task worktree rather than CLAUDE_PLUGIN_ROOT cache, which can silently diverge in this self-hosted repo. A fork dispatched via Agent(subagent_type: fork) echoed prior conversation context instead of executing its assigned directive. millpy-fix.py --stage finalize crashes with a raw FileNotFoundError instead of a clean message when --agent-output file is missing.

## **#079:** mill-plan: Requirements find/replace fences lose byte-exactness under list-nested indentation
[mill-plan-requirements-byte-exactness-gap](proposal-mill-plan-requirements-byte-exactness-gap.md) [done]

Self-discovered during a mill-plan run: when a docs-editing card's Requirements quotes exact source text in a fenced code block nested under a - **Requirements:** list item, natural Markdown list-continuation indentation gets baked into the fence's literal byte content, so the Find: text no longer byte-matches the source file and silently breaks any literal old_string Edit-tool match an implementer would use. _plan_validate.run's self-run gate has no check that catches this -- it was caught only by an independent holistic plan reviewer diffing quoted text against actual source. Two possible fixes: (a) mill-plan/SKILL.md's Phase: Plan guidance explicitly warns that source-verbatim fences in Requirements must be dedented to column 0 regardless of surrounding list nesting, or (b) _plan_validate gains a check flagging a card's quoted Find:-style fence as suspicious when it isn't a literal substring of the file(s) named in that card's Edits:.
