# Non-interactive pipeline after mill-start's interview — background

## Why

Only mill-start's initial interview (Phase: Discuss Q&A) should require the
operator to be at the keyboard. Everything downstream today still stops and
waits far too often for things that are not actually decisions worth
interrupting for — mill:conversation's "numbered options" rule
(`plugins/mill/skills/conversation/SKILL.md`) bans the `AskUserQuestion`
*tool*, but it does not ban *stopping and waiting for a text reply*; it just
changes the prompt's shape. Every named escape hatch across
mill-start/mill-plan/mill-go/mill-merge (max-rounds-exhausted prompts,
fold-target ambiguity, non-progress halts, discussion-review GAPS_FOUND
handling, etc.) still blocks. The point of an autonomous pipeline is that
the operator can start it and walk away; today they can't, because trivial
prompts keep interrupting the flow.

## What already exists (confirmed by reading the actual code, not assumed)

- `plugins/mill/scripts/_autonomous.py` — a flag-file API
  (`is_autonomous(hub_dir)` / `set_autonomous` / `clear_autonomous`,
  backed by `<hub>/.millhouse/autonomous.flag`). Its docstring says it
  "replaces the removed `pipeline.autonomous_mode` config key."
- This flag is read by mill-go and mill-plan, but **only** for a narrow
  "stuck-handling" purpose: raw API errors, infrastructure crashes, and a
  few named `stuck_type` classifications during batch/holistic review
  loops (see mill-go/SKILL.md's "Stuck escalation" and mill-plan's
  equivalent). It is set by `mill-autofix`. It does **not** cover the much
  larger set of ordinary numbered-option prompts this task is about.
- **Inconsistency found in passing, not part of this task's scope:**
  `plugins/mill/templates/mill-config.yaml` still has a
  `pipeline.autonomous_mode: false` key with the comment "Set true by
  mill-autofix; read by mill-go and mill-plan" — even though
  `_autonomous.py`'s own docstring says that config key was *removed* in
  favor of the flag file. Worth a one-line cleanup (drop the stale key,
  or update its comment) whenever this task is planned, but it's a
  separate, much smaller fix than the flag/prompt work below.

## What needs to happen

1. Enumerate every named operator-facing prompt across
   mill-start (post-interview only — the discussion-review round, not the
   interview itself), mill-plan, mill-go, and mill-merge. Classify each one
   as either:
   - **Auto-continue** — pick the numbered `(Recommended)` option and
     proceed, logging the auto-decision somewhere durable (e.g. a
     status.md timeline row) so the operator can review it after the fact.
   - **Still halts** — genuinely blocking/serious conditions where auto-
     picking would be unsafe: a `BLOCKED` verdict, a failed done-gate, a
     stuck-escalation that has already exhausted its retries. These keep
     surfacing to the operator exactly as today.
2. Decide the trigger mechanism: extend `_autonomous.flag` /
   `is_autonomous()` into this broader walk-away posture (operator opts in
   explicitly before leaving the machine), or make "auto-continue on
   non-serious prompts" the default posture everywhere outside mill-start's
   interview, with no flag needed. Needs a decision during planning — this
   proposal takes no position.
3. Decide whether mill-start's own discussion-review round (holistic
   GAPS_FOUND handling, fixer loop) becomes fully auto-resolved too, even
   though the interview immediately before it stays interactive, or whether
   a GAPS_FOUND verdict is itself serious enough to warrant a halt.
4. Implement the audit trail: every auto-decision needs to be visible to
   the operator on return, not just silently taken. Reuse
   `_status.append_phase`-style timeline rows, or a new dedicated field —
   needs a decision during planning.

## Dependencies / open questions

- Full inventory of existing prompts (step 1) has not been done yet — this
  proposal identifies the pattern and a few known instances
  (`mill-plan/SKILL.md`'s max-rounds-escape prompt, mill-go's per-batch
  fold-target/non-progress halts) but not an exhaustive list. That
  inventory is itself planning work.
- Interacts with, but does not replace, the existing `_autonomous.py`
  stuck-handling mechanism — needs a decision on whether to extend it or
  add a second, orthogonal flag.
- The `pipeline.autonomous_mode` stale-config-key inconsistency noted
  above should be swept up in the same pass if this task takes the
  "extend `_autonomous.flag`" direction, since that's exactly the area of
  code it touches.

## Related

Self-discovered during a live session, direct feature request from the
operator (no GitHub issue). Distinct from two other "collapse the
pipeline" ideas already logged: `phase-wait-gate` (already implemented)
collapses *waiting* between stages; `mill-quick` (already implemented)
collapses the *stages themselves* for simple/mechanical tasks. This task
collapses *decision points* within the full pipeline's remaining stages —
orthogonal to both, and the only one of the three where a serious error
must still interrupt the operator.
