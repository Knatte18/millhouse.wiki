# mill-go2 (experimental, fork-based implementer/fixer dispatch) — background

## Why

mill-go dispatches a fresh, cold `Agent()` call per batch for implementer, fixer, and
reviewer — none of them inherit any context from the orchestrator, so each reads its
own brief and re-orients from scratch. mill-go/SKILL.md documents this as a deliberate
choice ("Why not fork?", ~line 399): `Agent(subagent_type: "fork")` (1) always runs on
the **parent's** model, breaking mill's per-role model assignment
(`roles.implementer.model: sonnethigh`, `roles.fixer.model: haiku`, reviewer resolved
via `agents.yaml`, e.g. `sonnetmax`); (2) inherits the parent's full tool grant, which
would break a reviewer's read-only guarantee; (3) has no on-disk brief of its own, so a
crashed fork can't be resumed the way `--resume-incomplete` resumes a briefed dispatch
today.

The sibling repo Loomyard's "Webster" implementer uses exactly this fork mechanism
successfully in production, which raised the question: does mill-go's rejection still
hold, or is there a scoped way to get fork's benefit (batches inherit the driver's
already-loaded plan/codebase context for free, instead of re-reading it cold every
batch) without eating all three costs?

## What Webster actually does (confirmed by reading Loomyard's source)

Read: `internal/websterengine/{fork-prefix,recovery-prefix,master-template,
implementer-body,integration-template}.md`, `docs/reference/webster-contract.md`,
`manifest/designs/webster-parallel-execution.md`.

- Uses Claude Code's own `Agent(subagent_type: "fork")` — an in-session fork inheriting
  the parent driver's full conversation context. Not git-worktree forking, not a
  separate cold process.
- **Strictly sequential**: one fork in flight at a time, one fork per execution batch.
  A parallel (multi-fork/DAG/worktree-isolated) design was explored twice and
  explicitly rejected/parked as speculative — a shared git index in one worktree makes
  concurrent commits risky even for declared-disjoint file sets, and the payoff was
  marginal on typical task sizes (near 1x on a 5-10 card task).
- Minimal report contract back to the driver: `status`, `head_sha`, `deviations` — the
  driver never reads raw fork transcript.
- Two-tier recovery: a warm re-fork of the same batch once, then a **cold,
  context-less** "recovery-strand" agent that self-orients by re-reading the plan files
  from disk (no inherited session at all).
- Every fork's prompt is rendered to a file on disk first; the fork is pointed at it
  ("Read this file and follow it exactly: `<path>`") rather than getting the prompt
  inline — avoids paraphrase drift. This already matches mill-go's own brief-file
  dispatch pattern.

## Resolution the user chose for scope (via AskUserQuestion, this session)

- **Fork both the implementer role and the fixer (NIT-fix) role.** Review stays on
  mill-go's existing fresh, tool-restricted `Agent()` dispatch unchanged — forking a
  reviewer would break its read-only guarantee (disqualifier #2 has no accepted
  mitigation for review specifically).
- **Model consequence, explicitly acknowledged and accepted by the user:** since a fork
  ignores per-call model overrides, mill-go2's own long-lived driver session model
  becomes the *effective* model for both the forked implementer and the forked fixer —
  fixer's normal cheap `haiku` tier is lost when forked; it runs at whatever model
  mill-go2 itself runs on. The user's own follow-up made this explicit: "Ja, så mill-go2
  må typisk kjøre på en grei modell øverst" (mill-go2 must typically run on a solid
  model at the top) — i.e. the driver's own model choice matters far more for mill-go2
  than mill-go's driver model does today, since it's now inherited downstream by two
  roles instead of being irrelevant to them.
- **Recovery:** on a dead/stalled fork (liveness-probe-confirmed not running, or a
  malformed/missing report), fall back to mill-go's existing cold, non-forked `Agent()`
  dispatch for that same batch/fix-round with the same on-disk brief — directly answers
  disqualifier #3, mirroring Webster's own cold recovery-strand.
- **Concurrency:** sequential only, one fork in flight — matches both Webster's real
  production behavior and mill-go's already-sequential batch loop, so no new
  worktree-isolation or concurrent-commit risk is introduced.

## What needs to happen (future work — not started)

Explicitly experimental, not a mill-go replacement: should not be wired into
mill-plan's default handoff; needs its own opt-in invocation path (e.g. a distinct
`/mill-go2` skill the operator invokes deliberately instead of `/mill-go`).

The user leaned toward a **minimal proof-of-concept first pass** when this is picked
up: reuse mill-go's entry/prepare/status.md/phase-gate/DAG-order machinery as-is, and
swap only the implement + fix dispatch steps to `Agent(fork)`, rather than reproducing
mill-go's full ~1400-line stuck-escalation/liveness-probe machinery in a first cut. This
is a recommendation for whoever picks up the task, not a final decision — it was raised
in the context of "write now vs. log for later," not the eventual implementation's
scope.

## Open questions

- How does mill-go2's own effective model get chosen/configured — a new
  `roles.mill-go2.model` config key, or does the operator pick it at invocation time?
- Does the driver session need to periodically re-fork/reset itself to avoid unbounded
  context growth across many batches? Webster's forks are per-batch and presumably
  short-lived, but the driver itself is long-lived across the whole task — does its own
  context bloat become a problem over a large plan?
- Exact shape of the fallback contract when a fork fails to report: reuse mill-go's
  existing JSON envelope / finalize-stage completeness-recount mechanism (richer than
  Webster's 3-field report), or something new?

## Related

- `plugins/mill/skills/mill-go/SKILL.md` — "Why not fork?" section (~line 399) is the
  baseline this proposal reopens, now with a narrower accepted scope.
- Loomyard repo: `/home/knatte/Code/loomyard/wts/loomyard` —
  `internal/websterengine/*.md`, `docs/reference/webster-contract.md`,
  `manifest/designs/webster-parallel-execution.md`.
