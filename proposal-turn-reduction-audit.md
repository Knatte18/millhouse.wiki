# Audit mill-start/mill-plan/mill-go for turn reduction — background

## Why

Mill orchestration is slow mainly from LLM round-trip latency — the number of separate tool-call turns a run takes — not from raw script CPU time.
`mill-merge` alone runs 8-9 numbered steps as separate turns; the same shape repeats across `mill-start`, `mill-plan`, and `mill-go-base`.
This is worse on a Win11 machine running the Cortex EDR, which scans per-process-spawn and per-file-import — Python's interpreter-spawn-plus-many-file-import pattern per script invocation is close to worst case for that, independent of whether Python is "fast enough" on Linux.

Bundling genuinely *transactional* (non-interruptible, no judgment call) step sequences into one script call already matches this repo's own documented anti-pattern rule in `plugins/mill/skills/workflow/SKILL.md` (#2: a script wrapping one transactional operation is fine; a script wrapping a *loop* the orchestrator must show round-by-round is not).
A full Python-to-Go/Cobra rewrite of `plugins/mill/scripts/` was discussed as a later possibility (motivated by the Windows/Cortex AV overhead specifically, not Linux speed) but is explicitly out of scope here — mechanizing turns is the first, language-agnostic step.

## What needs to happen

This task's deliverable is a **detailed mapping/audit document only** — no implementation.
For each of `mill-start`, `mill-plan`, `mill-go-base` (and `mill-go`/`mill-go2` if they add anything of their own beyond loading the base), walk every numbered step and classify it as:

- **Mechanical/collapsible** — deterministic, no judgment call, no Agent dispatch, no operator-facing halt/prompt in between. Candidate for a single script call.
- **Borderline** — mechanical on paper but entangled with a halt message, an operator-visible phase name, or brackets an Agent dispatch. Needs explicit design treatment, not a blind collapse.
- **Excluded** — genuine LLM reasoning, judgment, Agent dispatch, or a round-by-round loop the orchestrator must keep visible per this repo's own anti-pattern rule.

For each mechanical/collapsible candidate, record: the step range, what each step currently does, whether the mechanical work is already scripted per-step (so the only win is collapsing N script-invoking turns into 1) or involves un-scripted logic, and a rough per-run turn-count saving.

Implementation of any candidate (new helper functions, new `millpy-*.py` scripts, SKILL.md edits) is explicitly **out of scope** for this task — each accepted candidate becomes its own follow-up backlog task once the audit is reviewed.

## Findings so far (from a first-pass fork audit, to be verified/deepened by this task)

**Candidates:**
1. **append_phase + git commit/push pattern** — repeated ~40 times across all three skills (mill-start 6, mill-plan 14, mill-go-base 22). Every phase transition does `_status.append_phase(...)` then a separate `git add && commit && push`, with zero judgment between the two. Proposed fix: a new helper `_status.append_phase_and_commit(status_path, phase, timestamp, paths, message, push=True)`. Largest single win — up to ~40 round-trips/run.
2. **Entry path/config/slug resolution** — same 3-step shape in `mill-start` and `mill-plan` Entry (`_paths.resolve_git_root`/`resolve_wiki_path`, `_config.load_config` + key reads, `_marker.slug_from_branch` with a halt-on-error branch). Could become one script call returning a JSON blob. Modest saving (~2 round-trips/run per skill) but low risk.
3. **`mill-go-base`'s `## Prepare` section** — `_status.init_batches()` → `_status.append_phase("implementing")` → git commit. Same shape as #1, but a clean, self-contained, one-time (not per-batch) sequence — a good first target to prove the pattern before tackling the higher-volume per-batch instances.

**Borderline:**
- `mill-plan` Entry step 4's phase-table branch (~60 lines): deterministic read+branch, but several branches terminate in an operator-facing halt message or a phase transition that should stay named explicitly in the SKILL — collapsing the whole thing risks hiding a decision point behind a script's exit code.
- The fork-scope guardrail's pre/post `git status --porcelain` snapshot (mill-start, mill-plan): mechanical, but must bracket the actual Agent dispatch in between — can't be one script call without also owning the dispatch.

**Excluded (genuine LLM work):**
Phase: Explore/Select (mill-start) — comprehension work; Discussion Review/Plan Review round loops (both files) — Agent dispatch + operator prompts + convergence judgment, also a "loop" per the anti-pattern rule; `## Agent-mode dispatch` (mill-go-base) — dispatches and classifies Agent results; Code Review loop, Stuck escalation, Cleanliness gate (mill-go-base) — classification/judgment on implementer/reviewer output.

`mill-go` and `mill-go2` were checked and add no mechanical sequences of their own — both load `mill-go-base` directly; `mill-go2`'s dispatch overrides are fork/cold-fallback branching logic, not mechanical.

## Dependencies / open questions

- Whether `_status.append_phase_and_commit` (or equivalent) should live in `_status.py` itself or a new shared helper, given it crosses into git-commit territory currently handled ad hoc per SKILL.md.
- Whether the borderline cases are worth a scoped partial collapse (e.g. script does the read+classify, SKILL.md still owns the halt-message text) rather than all-or-nothing.
- No blocking dependency — can start immediately as a read-only investigation task.

## Related

- Conversation this task was logged from: turn-count reduction discussion, 2026-09-17, following the prose-skill migration (issue #1027) and chat-verbosity fix (issue #1043).
- `plugins/mill/skills/workflow/SKILL.md` anti-pattern #2 (script-per-transactional-op vs script-per-loop).
