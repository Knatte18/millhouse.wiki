## Summary

Tre forbedringer i plan-review-flyten: `--max-rounds N` flag i de tre review-script (#4), dokument 0-BLOCKING konvergensregel i mill-plan SKILL.md (#6), og statisk pre-review validator som fanger mekaniske NITs før LLM-reviewer kalles (#10).

## Scope

Alle handler om plan-review-flyt og terminering.

## Foreslåtte batches

1. **CLI-flag + konvergensregel** — legg `--max-rounds N` i `mill-review-discussion.py`, `mill-review-plan.py`, `mill-review-code.py`. Dokument 0-BLOCKING-regelen i mill-plan SKILL.md (#4, #6)
2. **Pre-validator-modul** — ny `_plan_validate.py` som sjekker mekaniske ting før LLM-kall: filer eksisterer, batches sekvensielle, DAG-refs gyldige, ingen Modifies-konflikt mellom parallelle batches (#10)

## Original GitHub issues (verbatim)

### Issue #4 — mill-review-discussion: no CLI flag to override round cap

**Labels:** enhancement

## Feedback

mill-review-discussion: no CLI flag to override round cap

The script enforces `review.discussion.rounds` from config only. Once the cap is hit it errors out with `Round N exceeds max M for discussion review`. To run an additional round I had to edit `.millhouse/config.local.yaml` to bump the value, then revert.

Suggested fix: accept a CLI override (e.g. `--max-rounds N` or `--force-round N`) so a user can do a one-shot extra round without config edits. Same applies to mill-review-plan and mill-review-code if they have analogous caps.

Repro:
1. Configure rounds=2.
2. Run mill-review-discussion until round 2.
3. Run again — script refuses round 3.

Expected: a CLI override path. Observed: hard error with no flag in `--help`.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T05:23:30Z

### Issue #6 — mill-plan review-loop missing convergence rule: 0-BLOCKING round = ship, regardless of NIT count

**Labels:** enhancement

## Feedback

The mill-plan review-loop spec lacks an explicit convergence rule. The expected behavior (per user expectation, "slik har det alltid vært"):

- **Every round: fix ALL findings (BLOCKING + NIT).**
- **If the round produced 1+ BLOCKING → run the next round** (because a BLOCKING fix may itself introduce new gaps).
- **If the round produced 0 BLOCKING (only NITs) → fix the NITs, done. NO further round.**

Today's `plugins/mill/skills/mill-plan/SKILL.md` documents:
- A round cap (`max_review_rounds` = `review.plan.rounds`)
- A non-progress halt (identical pushed-back set across rounds)
- A max-rounds escape (user picks A/B/C)

But it does NOT document the 0-BLOCKING termination rule. As a result, a frontend that fixes everything per round still keeps looping until the cap is hit, accumulating cosmetic noise (NITs that re-emerge as the reviewer encounters new prose introduced by the fix passes). The current behavior makes plan-review feel circular even when the plan is converging.

This was just experienced concretely on the `mill-polish` task: rounds 1-6 ran, each finding 4-19 items, with NITs sometimes escalating to BLOCKING in later rounds because the frontend pushed back instead of fixing them. With the convergence rule formalized, the loop would have terminated cleanly at the first 0-BLOCKING round.

## Suggested fix

1. Add to `mill-plan/SKILL.md` Phase: Plan Review under the loop description: "After applying fixes for round N: if NO `[BLOCKING]` findings appeared in round N, treat the loop as converged. Apply NIT fixes in a final pass, write the fixer report, set `approved: true`, and proceed to Handoff. Do NOT run round N+1."
2. Update `_review_plan.run` (or a wrapper in the calling skill) to surface the BLOCKING-count to the frontend so the convergence check is unambiguous.
3. Update `mill-receiving-review` to clarify that NITs MUST be fixed (no push-back on cosmetic preference). Currently the spec says "default: fix everything" but the forbidden-dismissals list could call out "this is just a NIT" explicitly to reinforce.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:00:00Z

#### Comment from Knatte18

**Concrete oscillation example from this run â€” \`merge-abandon-inplace\`:**

| Round | Verdict | Findings |
|---|---|---|
| r1 | RC | 4 findings (BLOCKING + 3 NIT) |
| r2 | RC | 4 different findings (re-classified after r1 fix) |
| r3 | RC | 2 findings (1 BLOCKING, 1 NIT) â€” reviewer kept shifting on the stale-worktree test |
| r4 | APPROVE | (after implementer pushed back on r3 BLOCKING with documented rationale) |

Across r1â†’r2â†’r3, the reviewer's "stale-worktree test" critique mutated three times:
- r1: "junction/marker assertions missing"
- r2: "exercise real detection, don't patch _resolve_inplace_mode"
- r3: "patch resolve_worktrees_dir or assertion will fail"

Each round closed the previous critique and produced a new one. Total cost: 4 reviews + 3 fix cycles = ~1,939s on a single batch. Per a "0-BLOCKING = ship" rule, the run could have terminated after r1 (when only NITs remained â€” but reviewer kept escalating new BLOCKINGs from prior fixes).

**Operationally, what would have saved time here:**

1. **Confidence-monotonic gate.** If round N has fewer BLOCKINGs than round N-1, accept. If round N introduces a NEW BLOCKING category not present in round N-1, treat it as a regression introduced by the fix, not a fresh finding â€” and have the implementer revert the offending change rather than apply yet another fix.

2. **Push-back-friendly default.** The r3 BLOCKING was wrong (the implementer pushed back successfully on r4) â€” meaning the reviewer was hallucinating not just files (#7) but factual claims about test paths. If a reviewer keeps shifting goalposts within a batch, lower the bar for accepting push-backs.

3. **The 0-BLOCKING-rule could be combined with NIT-budgeting:** \"approve if (BLOCKINGs == 0) OR (no new BLOCKINGs vs prior round AND total findings â‰¤ N).\" Avoids the failure mode where a new NIT each round prolongs the loop indefinitely.

For the v1-entrypoints batch, the pattern was different but same family:
- r1: 1 BLOCKING + 2 NIT â€” implementer fixed BLOCKING but only added a TODO for one NIT
- r2: TWO new BLOCKINGs, including the one r1 had downgraded with a TODO

In retrospect, r2's escalation was correct â€” the implementer's r1 TODO was insufficient. But the rule \"0-BLOCKING = ship\" would have approved r1 and lost a structural fix (\`_config.py\` extraction). So the rule needs nuance: \"0-BLOCKING that wasn't downgraded from prior round\" or similar.

Suggestion for refinement: the convergence rule should encode "no NEW BLOCKINGs introduced by the fix step" rather than "0 BLOCKINGs absolute." That way r1's RC â†’ fix â†’ r2's RC-with-different-findings is treated as legit progress, but r1's RC â†’ fix â†’ r2's RC-with-the-SAME-finding-rephrased is detected as oscillation and forces operator escalation.

### Issue #10 — mill-plan: add pre-review validator to catch obvious NITs before invoking the reviewer

**Labels:** enhancement

## Feedback

Plan reviews currently rely entirely on the LLM reviewer (sonnetmax bulk → eventually Gemini Flash bulk) to find every issue. Many findings are mechanical:

- Backtick path in `Reads:` / `Modifies:` / `Creates:` doesn't exist on disk AND isn't a `Creates:` target in the same/earlier batch.
- Card missing one of: `Reads:`, `Modifies:`, `Creates:`, `Requirements:`, `Commit:`.
- Card numbering not sequential / unique.
- DAG references a non-existent batch name in `depends-on`.
- Same file in `Modifies:` of two parallel-eligible batches (concurrency hazard).
- `Reads:` references contain inline prose / line-range suffixes / non-backtick paths — violating the bullet-list invariant from A14 (mill-polish).
- New file is in `Creates:` but no test coverage on `Creates:`.

Each LLM round costs ~5-10 minutes and has a non-determinism cost (NITs come and go between rounds). A pre-review validator could catch the mechanical findings in seconds.

## Suggested fix

Add `plugins/mill/scripts/mill-validate-plan.py`. Run automatically by `mill-review-plan.py` BEFORE invoking the LLM:

1. Parse 00-overview's batch index DAG.
2. For each batch file:
   - Confirm header yaml exists with `task`, `batch`, `cards`, `verify`, `depends-on`.
   - For each `### Card N` section: confirm Reads/Modifies/Creates/Requirements/Commit fields all present.
   - Confirm Reads/Modifies/Creates contain only backtick-wrapped paths in bullet form (per A14).
   - Resolve each backtick path: if it doesn't exist AND isn't listed in any earlier card's `Creates:`, flag.
3. Across all batches: check global card-number uniqueness (and optionally sequentiality, by config flag).
4. Cross-check All Files Touched in 00-overview matches the union of every card's Modifies+Creates.

If the validator finds any issue, print a structured report and EXIT NON-ZERO before calling the reviewer. Frontend reads the report, fixes mechanically, re-runs — no LLM tokens spent.

Pairs naturally with the convergence rule (issue #6): pre-review catches NITs deterministically; LLM review focuses on BLOCKING-class semantic gaps; convergence rule terminates cleanly.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:15:00Z

---

### 2026-04-28 finding — _review_plan.run() reviews EVERY batch every round, ignoring prior APPROVE verdicts

**Labels:** bug

#### What happens

`_review_plan.run()` has no per-batch state across rounds. At each round it globs `plan_dir / "??-*.md"` and submits a review job for every batch file, regardless of whether the batch already received APPROVE in an earlier round. Plus a holistic review on top.

Code reference (`_review_plan.py:211–258`):

```python
batch_files = sorted(
    p for p in plan_dir.glob("??-*.md") if p.name != "00-overview.md"
)
...
for batch_path in batch_files:
    future = ex.submit(_review_one_batch, ...)
```

#### Why this matters

Plan reviews can run multiple rounds. With N batches and R rounds, the system fires N×R reviews. If batch K converged on round 1 and only batch K+1 still has REQUEST_CHANGES on round 2, K still gets re-reviewed in round 2 — pure waste. Reviewer LLM cost scales linearly with this.

A typical 5-batch plan that converges in 3 rounds today fires 15 batch-reviews + 3 holistic-reviews = 18 LLM calls. With per-batch state and skip-approved logic, the same plan would fire ~7-8 (batches drop out as they approve). Roughly 2× cost reduction on plan-review.

Same wastefulness pattern likely exists in `_review_code.run()` — worth checking during the fix; if it's there too, fold into the same change.

#### Suggested fix

Track per-batch verdicts in `_review_plan.run` (or read from the existing per-batch `status.md` if available). Each round, only submit reviews for batches with state `not in {APPROVE}`. Holistic continues every round (it's by definition cross-batch and a single APPROVE doesn't cap the view).

If `status.md` is the source of truth: `_review_plan.run` reads each batch's `review_state`, skips the ones already APPROVE'd, queues the rest. If status.md isn't reliable (per the round-counter bug folded into bug 7), the function may need its own scratch state file in `plan_dir/.review-state.json`.

Edge case: a batch that was APPROVE'd in round 1 but where another batch's REQUEST_CHANGES forces a fix that ALSO touches the approved batch's surface. Today this would be re-caught by the next round's blanket re-review. With skip-approved, it would slip through. Mitigation: if any batch's content (mtime or checksum) changes between rounds, force-re-review. Cheap to detect.

#### Why this fits review-flow-control (bug 9)

Bug 9 already handles related review-flow optimizations: `--max-rounds` cap (#4), convergence rule documenting 0-BLOCKING termination (#6), pre-validator to short-circuit mechanical NITs (#10). Skip-approved-across-rounds is the same shape: don't run reviews you don't need to. All four optimizations target `_review_plan.run` and `_review_code.run` — bundling them keeps the change-area cohesive and avoids serial round-trips through the same code.

Bug 7 (review-bugs) is the more natural home, but bug 7 is currently in flight (active worktree); folding into bug 9 lets this proceed without blocking on bug 7's merge.

#### Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Reported:** 2026-04-28
- **Code reference:** `plugins/mill/scripts/_review_plan.py:211-258`

---

### Issue #59 — mill-start SKILL.md prescribes --slug/--round flags that mill-review-discussion.py CLI rejects

**Labels:** enhancement
**Filed:** 2026-04-28T09:08:47Z (third sighting; cf. #39 original, #48 second-sighting from bug-1 implementer-tråd)

#### Feedback

mill-start SKILL.md prescribes --slug/--round flags that mill-review-discussion.py CLI rejects.

The mill-start SKILL.md "Phase: Discussion Review" block prescribes:

```
python plugins/mill/scripts/mill-review-discussion.py --slug <slug> --round <N>
```

But the CLI's argparse only accepts --help — passing --slug or --round exits 2 with `unrecognized arguments`. The CLI auto-discovers slug from `.millhouse/active.slug.md` and round from `reviews_dir`. A literal copy-paste of the SKILL.md command fails.

Same shape may apply to mill-review-plan.py / mill-review-code.py — worth confirming.

Fix: drop the flags from the SKILL.md prose, or add the flags to the CLIs (and have them validate against auto-discovered values).

#### Why this is the third sighting

#39 was the original report. #48 was the second sighting from bug-1 implementer-tråd. #59 is the third sighting from worktree-sibling-audit-run (2026-04-28). Three independent runs, same friction at mill-start's discussion-review phase. Fix priority is high — it costs every operator a wasted run-attempt on the first usage.

#### Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** hanf/worktree-sibling-audit
- **Timestamp:** 2026-04-28T09:08:47Z

---

### Issue #64 — mill-start SKILL.md instructs --slug/--round flags but mill-review-discussion.py accepts none

**Labels:** enhancement
**Filed:** 2026-04-28 (fourth sighting; cf. #39, #48, #59)

#### Feedback

Fourth independent sighting. Fix priority: high — costs every operator a wasted run-attempt on first use. Fix: drop flags from SKILL.md prose OR add accept-and-ignore in argparse. Same fix as Batch 1 of this task.

---

### Issue #66 — mill-plan non-progress check ambiguous when both rounds have empty Pushed Back

**Labels:** enhancement
**Filed:** 2026-04-28

#### Feedback

Non-progress halt rule fires incorrectly when both rounds have empty Pushed Back (two empty sets are technically identical but signal "addressed everything cleanly", not "stuck loop"). Fix: skip the non-progress check when the latest round's Pushed Back is empty. Add clarification to mill-plan SKILL.md next to the 0-BLOCKING convergence rule (same section, issue #6).

---

### Issue #68 — mill-review-plan.py: no flag to skip per-batch reviews and run holistic-only

**Labels:** enhancement
**Filed:** 2026-04-28

#### Feedback

No CLI flag to run holistic-only plan review. Suggested fix: add `--holistic-only` (skip per-batch, run only holistic) and `--no-holistic` (run per-batch only). Bundle into Batch 1 alongside `--max-rounds N`.
