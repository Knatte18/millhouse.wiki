# Audit and clean up stale V2 references

## Why

The wiki migration from V2 (Home.md as source of truth) to V3 (TinyDB tasks.json owned by the daemon; Home.md auto-rendered) is complete, but stale V2 references remain scattered through the codebase — both in code logic and in skill documentation. They surface as confusing decisions made for "the wrong documented reason" (e.g. mill-setup skipping Home.md overwrite because "v2 shape" is detected), and they will keep biting any future contributor reading the docs.

Concrete instance that prompted this task: mill-setup's Home.md check uses a `# Tasks` first-line probe with the comment "Home.md is already v2 shape". In V3 the file is auto-rendered by the daemon and that check is a tautology — the right outcome ("don't overwrite") happens for the wrong reason ("v2 shape detected"). Same kind of stale logic likely lives in mill-claim / mill-spawn / mill-cleanup / mill-add / mill-fold / mill-groom and across SKILL.md docs.

## What needs to happen

1. **Grep audit.** Sweep `plugins/mill/scripts/` and `plugins/mill/skills/` for tokens: `v2 shape`, `V2 ` / `V3 `, `Home.md` (as a *source*), `_tasks_md` (V2 helper), `_sidebar.regenerate`, `_wiki.write_commit_push` (paired with markdown writes), `# Tasks` (as a probe). Produce a finding list.
2. **Classify each finding:** (a) safe-to-delete, (b) needs replacing with V3 equivalent (e.g. `wiki._client.list_tasks_brief` instead of `_tasks_md.parse`), (c) just doc rot in a SKILL.md.
3. **Fix in passes:** code-logic findings first (highest risk of silent wrong behavior), SKILL.md doc rot second.
4. **Specific known target:** mill-setup's "v2 shape" probe — replace with explicit V3 check (e.g. `tasks.json exists` or `daemon health-check passes`), or remove the gate entirely if the daemon owns the file.
5. **Done when:** no `v2 shape` / V2-helper references remain in `plugins/mill/`; the operative gates in mill-setup / mill-claim / mill-spawn read V3 state, not Home.md shape.

## Out of scope

- Functional V3 fixes (those are tracked separately, e.g. `wiki-v3-followups`).
- Removing V2 helper modules wholesale — only the references; module deletion is a separate cleanup once nothing imports them.

## Sources

- Discussion 2026-05-27: mill-setup "v2 shape" detection found post-V3-adoption.
