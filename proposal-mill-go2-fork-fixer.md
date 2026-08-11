# mill-go2: fork-based fixer (NIT-fix) dispatch — background

## Why

This is one of two experiments layered on top of `mill-go2-scaffold` (a working
`/mill-go2` skill that clones mill-go's machinery but keeps cold, non-forked dispatch
for every role). This task swaps mill-go2's **fixer** dispatch (the NIT-fix pass) to
`Agent(subagent_type: "fork")`. The sibling task `mill-go2-fork-implementer` does the
same for the implementer role. The two are independent of each other — both depend only
on `mill-go2-scaffold` — but share the same underlying research and design decisions,
summarized below. See `mill-go2-fork-implementer`'s proposal for the full Webster
research writeup; this file states only what's specific to the fixer role.

## What Webster does (see `mill-go2-fork-implementer` for the full writeup)

Webster (Loomyard's implementer) uses Claude Code's own `Agent(subagent_type: "fork")`
per execution batch, strictly sequential (one fork in flight at a time), with a minimal
report contract back to the driver and a two-tier recovery (warm re-fork once, then a
cold context-less recovery-strand). mill-go's own "Why not fork?" section
(`plugins/mill/skills/mill-go/SKILL.md`, ~line 399) documents three disqualifiers: (1)
fork always runs on the parent's model; (2) fork inherits the parent's full tool grant;
(3) fork has no on-disk brief of its own for resume.

## What's specific to fixer

- Fixer's normal model tier is cheap (`roles.fixer.model: haiku` in the shipped
  `mill-config.yaml` template) specifically because NIT-fix passes are meant to be fast,
  narrow, low-cost corrections — not full implementation work. Forking the fixer means
  it inherits mill-go2's own driver model instead, losing that cost optimization. The
  user explicitly accepted this tradeoff for the experiment, on the condition that
  mill-go2's own driver session runs on "en grei modell øverst" (a solid model at the
  top) — see `mill-go2-fork-implementer`'s proposal for the full quote/context.
- Fixer's tool grant today is narrower than implementer's (NIT-fix edits are meant to
  be small, targeted corrections guided by a specific review's findings, not open-ended
  implementation) — forking inherits mill-go2's own (presumably implementer-equivalent)
  tool grant instead. Confirm this doesn't let a forked fixer do something a fixer
  shouldn't (e.g. touch files outside the NIT findings' scope) before shipping.
- Recovery: on a dead/stalled fixer fork, fall back to mill-go2's existing cold,
  non-forked fixer dispatch for that same fix round with the same on-disk brief —
  mirrors the implementer task's fallback and Webster's own cold recovery-strand.
- Reviewer is explicitly out of scope for forking in both fork tasks — it stays on
  mill-go2's inherited cold, tool-restricted `Agent()` dispatch, to preserve its
  read-only guarantee.

## What needs to happen

- Depends on `mill-go2-scaffold` landing first (a working, non-forked `/mill-go2`
  baseline to modify).
- Swap the fix-dispatch step(s) in `mill-go2/SKILL.md` to `Agent(fork)`, with the
  cold-fallback-on-failure behavior described above.
- Minimal proof-of-concept scope preferred for the first pass (per the user's stated
  preference on the original, unsplit task): don't reproduce mill-go's full
  stuck-escalation/liveness-probe machinery for the fork path beyond what's needed to
  detect "fork died without reporting" and fall back cleanly.

## Open questions

- Exact shape of the fallback contract when a fixer fork fails to report — reuse
  mill-go's existing JSON envelope / finalize-stage completeness-recount mechanism, or
  something new (see `mill-go2-fork-implementer` — same open question applies here).
- Does the fixer fork need its own distinct model/config key, or does it share whatever
  `mill-go2-fork-implementer` settles on for the driver model question?

## Related

- `mill-go2-scaffold` — dependency; the baseline this task modifies.
- `mill-go2-fork-implementer` — sibling task, same pattern applied to the implementer
  role; has the full Webster/Loomyard research writeup.
- `plugins/mill/skills/mill-go/SKILL.md` — "Why not fork?" section (~line 399).
