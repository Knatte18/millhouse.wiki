## GitHub issues

Denne tasken dekker følgende åpne issues — implementer-tråden skal laste ned alle via `gh issue view <N>` før den starter:

- #403 mill-merge: _archive_tag.py absent from 2.0.0 cache package
- #404 wiki._client: ConnectionResetError on set_phase during Handoff (WinError 10054, no retry)
- #405 mill-start: discussion review errors in multi-task hub because --slug not forwarded to millpy-review-discussion.py
- #407 mill-merge: transient wiki daemon ConnectionRefusedError during Home.md [done] flip has no retry
- #409 millpy-merge-in-subagent verify-fix: reports success but applies no fix and commits nothing
- #413 mill-plan: phase not flipped to `planned` after plan-fix rounds complete
- #414 config: unknown key warning for llm.claude.psmux.shell_path added in replace-claude-p-with-psmux
- #417 mill-cleanup: stale bash poll-loops hold directory handles after mill-go session ends

Les hvert issue i sin helhet — de inneholder detaljerte reproduksjonstrinn og feilmeldinger.

- Sources: #421 -- mill-plan SKILL.md falsely states verify: MUST start with PYTHONPATH=
- Sources: #422 -- mill-plan Handoff: invokes mill-self-report as Python CLI, not Skill tool
- Sources: #423 -- millpy-review-plan: holistic review timeout after 1800s on large plan
- Sources: #425 -- millpy-implement: classifies deterministic verify failure as transient
- Sources: #426 -- millpy-implement: dirty tree after success -- uncommitted gofmt change
- Sources: #427 -- millpy-implement/fix: scope_violations always reports .active/.portals/.wiki
- Sources: #428 -- millpy-claude-sub: bulk wrapper fails with large prompts on Windows
- Sources: #429 -- config.local.yaml in task worktree silently ignored by load_config
- Sources: #430 -- millpy-review-discussion: slug detection uses hub, globs stale .active markers
- Sources: #431 -- review backend: parse_verdict fails (ERROR) when reviewer omits yaml block
- Sources: #432 -- _review_common._read_for_bulk: holistic review crashes (PermissionError)
- Sources: #433 -- millpy-claude-sub: bulk response-poll cap (300s) kills holistic reviews
- Sources: #434 -- mill-cleanup: misidentifies empty dirs under wts/ as orphan worktrees