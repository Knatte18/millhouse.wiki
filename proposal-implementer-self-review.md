## Summary

I dag: Builder dispatcher code-review etter implementer er ferdig → fix-agent starter kaldt (uten kontekst fra implementeringen). Forslag: implementer kaller selv reviewer i samme varme session, og kjører fix-syklus uten Builder-roundtrip. Gir varm kontekst, billigere fix-cycles, krasj-resume mulig. Stor arkitekturell endring i mill-go-modellen.

## Scope

Stor arkitekturell endring. Designes som plan-task med flere batches.

## Avhengigheter

Bør koordineres med `holistic-fix-agent` (#16) — begge endrer mill-go agent-dispatch-modellen. Vurder å designe sammen.

## Original GitHub issues (verbatim)

### Issue #30 — enhancement: implementer self-spawns reviewer and applies fixes in one warm CLI session, enabling resume after crash

**Labels:** enhancement

## Feedback

Currently, Builder (Orchestrator) is responsible for dispatching code reviews and spawning fix agents after REQUEST_CHANGES. This design has several drawbacks:

1. **No warm resume for fix cycles** — when Builder dispatches a fix via Agent tool, the fix agent starts cold (no memory of implementation decisions). CLI-mode supports session_id resume, but Builder must reconstruct the fix prompt from the review file.
2. **PC shutdown mid-fix loses state** — Builder tracks batch state in status.md, but the implementer session context is gone on restart.
3. **Builder context grows** — each review round adds to Builder's context, making Opus cost scale with fix cycles.

## Proposed design

The implementer (Sonnet CLI session) self-spawns the reviewer after completing implementation:

```
implementer-session (single warm CLI session, entire lifecycle):
  implement cards → verify → commit
  → python mill-review-code.py --batch <name>   # Bash call from within implementer
  → read JSON verdict
  → load mill-receiving-review skill
  → fix BLOCKING + NIT findings → verify → commit
  → repeat until APPROVE
  → report final JSON to Builder: {"status":"success","commit_sha":"..."}
```

Builder receives only progress notifications (stdout JSON lines) and the final result. Builder never reads review files or plan cards.

## Resume after crash

`implementer_session_id` is already persisted in status.md per batch. On orchestrator restart:
- Reads status.md, sees `state: fixing`, `implementer_session_id: <uuid>`
- Calls `claude --resume <uuid>` with a brief "continue where you left off" message
- Implementer resumes with full conversation history: which cards are done, which findings were addressed, where verify left off

This is strictly better than current design on crash-recovery: today Builder re-constructs fix context from review file; with self-spawn-review the implementer's warm history IS the context.

## Constraint

Requires CLI-mode dispatch. Agent tool (in-process) has no session_id and no local history — resume is impossible. This is an additional argument for preferring CLI over Agent for implementer dispatch.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T17:51:26Z
