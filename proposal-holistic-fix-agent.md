## Summary

Holistic review-funn er per definisjon cross-batch — ingen enkelt batch-implementer eier dem (e.g. "tre filer i tre batches dupliserer samme helper"). I dag: mill-go surface-er funn til bruker manuelt på REQUEST_CHANGES — nullifiserer automasjonsgevinsten. Forslag: ny holistic-fix-agent som kan fikse på tvers. Runtime-analysen i #26 viser at fix-sykler er 35% av total kjøretid og er dominerende kostnad.

## Scope

Stor, arkitekturell task. Designes som plan-task med flere batches.

## Bakgrunn

#31 spesifiserer den nye agent-typen. #26 (runtime-analyse fra mill-polish-kjøringen) gir motivasjon: orkestrering er ikke flaskehalsen, fix-sykler er. Holistic-fix-agenten er et av få tiltak som kan redusere fix-tiden uten å miste batch-dekomponering.

## Avhengigheter

Bør ikke startes før `dispatch-cli-and-resume` er ferdig (Agent-resume må fungere) og `mill-go-fixes` har ryddet i mill-go SKILL.md.

## Original GitHub issues (verbatim)

### Issue #26 — mill-go end-to-end runtime is dominated by review/fix cycles, not orchestration overhead — single-thread would lose decomposition without a clear win

**Labels:** enhancement

## Feedback

User question after the mill-polish run completed (2026-04-26):

> Denne implementeringen tok ENORMT lang tid. Mye mer tid enn jeg hadde trodd. Hva kan være årsaken til dette? Kunne vi speeda opp mye med å la en tråd kjøre helt lineært? Det blir jo VELDIG mye context å holde styr på for en tråd: ALLE plan-filer, alle kildefiler, alle reviews, fix-rapporter etc. Det blir fort for mye og for dyrt for en tråd.

This issue captures the runtime breakdown, the analysis of where time actually went, and an evaluation of the single-thread alternative.

### Runtime breakdown (mill-polish, 9 batches, sequential)

From `.scratch/timings.md`:

| Phase | Time | % of total |
|---|---:|---:|
| Implementer (9 batches) | ~5,334s | 47% |
| Code review (initial rounds) | ~2,041s | 18% |
| Fix cycles (RC rounds) | ~2,733s | 24% |
| Holistic review + fix | ~1,226s | 11% |
| **Total LLM-time** | **~11,334s** | **100%** |

Total wall-clock including Builder overhead and user back-and-forth: ~4-5 hours.

### Where the time actually went

1. **Two batches drove ~37% of total time alone:**
   - `merge-abandon-inplace`: 1939s (3 RC rounds — implementer+reviewer oscillated until one finding was pushed back).
   - `v1-entrypoints`: 2285s (2 RC rounds — first fix added a TODO that the reviewer correctly rejected, forcing extraction to `_config.py`).

2. **Code review itself is expensive.** Each review call is 150–430s (sonnetmax with `--effort max`, bulk mode). 9 batches × ~2.5 review-rounds avg ≈ 22 review calls. 22 × 250s = 5,500s of pure review time — close to half the total.

3. **Implementer time scales with scope.** `mill-claim-multiselect` (1,450s) and `v1-entrypoints` (822s) are large-scope batches. Implementer time is mostly LLM thinking + file editing; not orchestration overhead.

4. **Per-spawn startup is small relative to body time.** CLI subprocess (`claude.EXE`) has ~few-second startup. Agent tool (in-process) has near-zero. On total wall-clock both are noise compared to 200–800s implementer bodies.

### Where the time DID NOT go

- **Builder orchestration (this conversation).** Tens of seconds across the whole run. Negligible.
- **Wiki commit/push.** Each is ~1.5s; multiplied across hundreds of state transitions, still single-digit minutes.
- **Builder lock contention.** Zero observed.

So the dominant cost is **review+fix loops**, not orchestration.

### Could single-thread linear help?

**The user's instinct is right that the orchestration model has costs**, but the costs are not where they look:

- **Spawn overhead is small.** Eliminating it saves seconds-to-minutes, not hours.
- **Review LLM time is what dominates.** A single-thread monolith would still need to invoke the reviewer LLM. Unless the reviewer step is also collapsed (i.e., implementer self-reviews), the time stays.
- **Single-thread context blowout is real.** As the user noted: ALL plan files + ALL source files + ALL reviews + ALL fix reports = many hundreds of KB. By batch 9 the thread would be reading ~50+ files into one context. Sonnet's 200K context window holds it, but token cost is per-call, and prompt-caching only helps if the prefix is stable. Each new batch would re-pay the prefix cost OR be at the haystack-recall edge of model performance — exactly the failure mode that bulk-mode reviewers already hit (cf. #7).

**Verdict: single-thread monolith would NOT speed up the dominant cost (review+fix loops) and WOULD reintroduce the long-context fragility the orchestrator decomposition was designed to avoid.**

### What WOULD speed it up

In rough order of impact:

1. **Fewer fix cycles per batch.** Two batches with multi-round RC drove 37% of the run. Causes: (a) reviewer hallucinations forcing back-and-forth (#7), (b) implementer fixes too narrow (TODO comments instead of real extraction), (c) plan gaps the planner should have caught (e.g., `_config.py` only landed in fix-r2 of v1-entrypoints because it wasn't in the original plan).

2. **Cheaper reviewer.** Drop from sonnetmax + `--effort max` to sonnet default for routine batch reviews. Keep sonnetmax for holistic only. Estimated: cut review time 30–50%.

3. **Parallelize independent batches.** Per the DAG, L0 has 4 independent batches (`doc-polish`, `helper-modules`, `mill-setup-phases`, `skill-redesigns`). L3 has 2 (`merge-abandon-inplace`, `repo-shortname-vscode-title`). Worktree-per-batch parallelization could cut wall-clock ~40% but is a substantial architectural change (separate `.git` working trees, separate builder locks per worktree, merge-back gating). Current mill-go is sequential by design; #23 already touches the parallelism question indirectly.

4. **Warm-resume implementer for fix cycles.** #23 — Agent dispatch loses session continuity. Cold-start fix cycles re-read everything. Fix this and fix cycles get cheaper.

5. **Tool-use reviewer.** A reviewer with tool-use could handle large/missing context dynamically without NEED_CONTEXT round-trips. Comes with its own cost (more tool-call latency) but eliminates a class of waste.

### Suggested experiment

For the next mill-go run, try parallel L0 (4 worktrees, 4 batches simultaneously) AND switch to sonnet (not sonnetmax) for batch-level code reviews. Time both halves of the run separately. If wall-clock drops meaningfully, that's a clear win without the single-thread context risk.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T17:20:00Z
- **Cross-refs:** #7, #21, #23, #25; raw timings in `.scratch/timings.md`.

### Issue #31 — mill-go holistic review: dispatch cross-batch findings to a dedicated holistic-fix agent

**Labels:** enhancement

## Problem

Holistic code review findings are by nature cross-batch — they surface issues that span multiple files owned by different batch implementers (e.g. "three files in three batches duplicate the same helper", "missing test for a helper created in batch 08"). No single batch implementer_session owns the fix.

Current mill-go v2.0 behavior: on holistic REQUEST_CHANGES, surface to user with a manual-fix prompt. This nullifies the automation benefit.

## Proposed design

Introduce a **holistic-fix agent** — a fourth agent type distinct from Builder, batch implementer, and reviewer:

- Receives: holistic review file path + `00-overview.md` (All Files Touched) + list of all `implementer_session_id`s from status.md
- Scope: reads all relevant source files, applies all findings (BLOCKING + NIT), runs `verify:` from affected batch frontmatter
- Does NOT resume any existing implementer session — it is a cold-start agent with cross-batch scope
- Reports the same JSON shape as a batch implementer: `{"status":"success|stuck","commit_sha":"..."}`

Builder then re-runs the holistic review. If APPROVE: handoff proceeds. If REQUEST_CHANGES again: escalate to user (max 1 holistic-fix dispatch to avoid loops).

## Why not resume batch implementer sessions?

Splitting holistic findings per batch and resuming individual implementer sessions only works when each finding cleanly maps to one batch. Cross-batch findings (extract shared helper, rename across files) require a single agent with full cross-batch context. Routing them to multiple sessions risks inconsistent fixes and merge conflicts.

## Session_id note

All `implementer_session_id`s are already persisted in status.md per batch entry. The holistic-fix agent receives them as context but does not use `--resume` — it starts fresh with full cross-batch scope.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T17:51:26Z
