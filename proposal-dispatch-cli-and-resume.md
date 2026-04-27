## Summary

Ny `mill-run-batch.py` (eller tilsvarende) som kapsler 10-stegs implementer-dispatch så Builder slipper ad-hoc Python (#18). Og fix for at Agent-tool-dispatch ikke støtter `resume=True` — fix-syklus krasjer i dag (#23).

## Scope

Begge handler om hvordan mill-go dispatcher og resumer implementer-sessions.

## Foreslåtte batches

1. **Dispatch-CLI** — ny script som tar slug + batch-navn og håndterer token-map, brief-rendering, session_id, status-skriving og implementer-dispatch (#18)
2. **Agent-resume mekanikk** — Agent-tool-dispatch må støtte resume eller mill-go må tvinge CLI-dispatch for batches som krever resume (#23)

## Original GitHub issues (verbatim)

### Issue #18 — Missing CLI for per-batch implementer dispatch — mill-go forces ad-hoc orchestration scripts

**Labels:** bug

## Feedback

Self-reported gap during mill-go run on 2026-04-26 (related to #15, #16).

### What's missing

The mill-go skill describes the per-batch implementer step as a 10-ish-operation sequence:

1. Look up the batch entry from the Batch Index
2. Resolve `<BATCH_FILE>` and the other token paths
3. Read `task_title` from `active.slug.md`, merged config from `wiki/config.yaml` + `.millhouse/config.local.yaml`
4. Render `templates/implementer-brief.md` with the token map
5. `git rev-parse HEAD` for `start_sha`
6. Generate a fresh `session_id` (uuid4)
7. `_status.set_batch_field` × 3 (state=running, start_sha, implementer_session)
8. `_wiki.write_commit_push` for the state transition
9. `_implementer_sonnet.run(prompt, session_id, resume=False, cwd=...)`
10. Parse the last-line JSON report; branch on `status` (success / stuck-transient / stuck-verify / stuck-logic / malformed)

There is **no CLI in `plugins/mill/scripts/` that does any subset of this end-to-end**. The closest existing CLIs (`mill-review-code.py`, `mill-spawn.py`, etc.) handle adjacent phases. The Builder is forced to either:

- Inline 10 operations as separate tool calls in chat (slow, transcript-bloat, error-prone), OR
- Write a one-off orchestration script in `.scratch/` (which is wrong — `.scratch/` is for ephemeral fixtures, not load-bearing orchestration code).

I did the second on this run. The user correctly pushed back: "SPiller ingen rolle hvor opprettet den. Da mangler det et script for dette."

### Suggested fix

Add `plugins/mill/scripts/mill-go-batch.py` (or similar — `mill-implement.py`?) with surface:

```bash
python plugins/mill/scripts/mill-go-batch.py <batch_name> [--round N] [--resume] [--review-file <path>]
```

Behavior:

- Default (`--round 1`, no `--resume`): full first-implementation flow — render brief, set state, spawn fresh implementer.
- `--resume --round N --review-file <path>`: resume the recorded implementer session with a "Load mill-receiving-review. Read <review-file>. Apply fixes." prompt.
- Stdout: same JSON-line shape the implementer produces, propagated up so the Builder can branch on it without re-parsing the implementer's output blob.

The verdict-parsing / review-loop logic stays in the Builder skill (it's a small loop) but **every state-mutating step is a single subprocess call**.

The same pattern should likely cover the holistic-review fix-dispatch path too, but that can be a follow-up.

### Why this matters

Without it, every mill-go run has the Builder re-deriving the same 10-step preamble from scratch in pseudo-code, with no test coverage and no shared error handling. The Builder is supposed to be a **lean orchestrator** (per the skill's opening line) — that promise is hollow if the orchestration unit isn't actually packaged.

Cross-refs: #15 (no `mill-go.py` entry CLI), #16 (Builder reading helper internals to compensate for missing surface).

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:05:30Z

### Issue #23 — Agent-tool implementer cannot resume for receive-review fix — mill-go's session-resume model breaks under Agent dispatch

**Labels:** bug

## Feedback

Self-reported during mill-go run on 2026-04-26 (related to #18, #22).

### What happened

Batch \`merge-abandon-inplace\` was implemented via Agent-tool dispatch (the alternative to \`_implementer_sonnet.run\` flagged in #22). Code review returned \`REQUEST_CHANGES\`. Per the mill-go skill:

> \`REQUEST_CHANGES\` — set batch state → \`fixing\`. ... **Resume the implementer session** with a new user message:
>
> > Load the \`mill-receiving-review\` skill. Read \`<review-file-abs-path>\`. Apply VERIFY / HARM CHECK / FIX or PUSH BACK per finding. Re-run \`verify:\` from the batch frontmatter. Report the same JSON shape as before, reflecting the post-fix state.
>
> Spawn via \`_implementer_sonnet.run(fix_prompt, session_id=session_id, resume=True, cwd=project_root)\`.

Resume is the load-bearing detail: the warm session knows what it just wrote, why it made specific choices, and which findings might be pushable-back from its own analysis. \`_implementer_sonnet.run\` supports this via \`claude.EXE --session-id ... --resume\`.

**The Agent tool does not.** The agent terminates after returning its result; \`SendMessage\` is documented as the resume mechanism but is not surfaced in this environment (ToolSearch \`select:SendMessage\` returns no match). Concretely: \`SendMessage\` only works on agents that are still listed as runnable; once an agent has completed-and-reported its final result, you cannot SendMessage to its ID. So the Builder is forced to **spawn a fresh Agent** with the review-file pointer and let it cold-start.

### Why this matters

A fresh fix-cycle Agent has none of the warm-context advantages:

1. **Re-reads everything from scratch** — the original implementer just wrote \~10 commits worth of code; the fix-cycle agent has to read the diff and the surrounding code from cold to understand what's there.
2. **No memory of design decisions** — when a reviewer finding says "X is suspicious," the original implementer might have known why X is correct (e.g. compatibility with a sibling helper). A fresh agent can't push back from that knowledge — it can only push back on what it can re-derive.
3. **Cost** — the warm-resume pattern was meant to make fix-cycles cheap (a few hundred tokens of new context, not a full re-bulk). Cold fix-cycles probably double the per-batch token cost when reviews come back \`REQUEST_CHANGES\`.
4. **Skill non-compliance** — the mill-go skill explicitly says "Resume the implementer session" and "the implementer's warm session already knows the code." That promise is broken.

### Possible fixes

#### A — Make Agent dispatch produce a resumable handle

If \`SendMessage\` is supposed to work on completed agents, fix it so it does. The current behavior (or current surface) makes Agent dispatch a non-starter for the receive-review path.

#### B — Use \`_implementer_sonnet.run\` for the fix-cycle even when the original implementer was an Agent

Practically: track \`session_id\` only for CLI-dispatch implementers; on Agent-dispatch + REQUEST_CHANGES, stuff the recent commit messages and changed-file list into the cold fix prompt to soften the warm-context loss. Worse than warm-resume, better than nothing.

#### C — Don't use Agent for implementer dispatch

Restrict Agent to the **fix-cycle** (where any cold-start is acceptable because the review file has the full critique), and keep CLI for the initial implementation (where session continuity is needed). This inverts which path goes through which mechanism.

#### D — Bypass Agent entirely

If the only motivation for Agent dispatch was speed (Agent is in-process, faster than \`claude.EXE\` subprocess), the speed win does not outweigh the inability to resume. Drop Agent for implementer use; keep \`_implementer_sonnet.run\`.

The user's choice in this run was to alternate Agent vs CLI for timing comparison (cf. \`.scratch/timings.md\`). The data so far suggests Agent is roughly 2x faster on identical-shaped batches but the fix-cycle gap means the Agent path is only superior when reviews APPROVE on r1.

### Workaround in this run

Spawned a fresh Agent with the review-file path and a "load mill-receiving-review skill, read review, apply fixes" prompt. Cold start, no session continuity. Filed before result is known.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T15:25:00Z
- **Cross-refs:** #18 (per-batch CLI), #22 (Agent-tool patterns).
