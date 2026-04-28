## Summary

Fem bugs i review-subsystemet: round-counter er slug-globalt i stedet for per-batch i både mill-review-plan.py og mill-review-code.py, `verify: null` tolkes som filsti `<hub>/none`, og bulk-reviewer hevder bulket fil er "not provided" (samme symptom i plan- og code-review). #20 lukkes som duplikat av #7 (per egen kommentar).

## Scope

Alle treffer review-subsystemet (`_review_*.py`, `mill-review-*.py`, `_reviewer_*.py`).

## Foreslåtte batches

1. **Per-batch round-counter** — fix `discover_round` (eller tilsvarende) til å scope per batch i både `mill-review-plan.py` og `mill-review-code.py` (#11, #21)
2. **Null-path warning** — `verify: null` skal ikke tolkes som filsti i `_review_code` resolver (#29)
3. **Reviewer-hallucination root-cause** — bulk-reviewer (sonnetmax) returnerer NEED_CONTEXT for filer som ER bulket. Krever undersøkelse av prompt-rendering eller reviewer-modul (#5, #7)

## Note: #20 er duplikat

#20 ble selv-rapportert som duplikat av #7 (se kommentar). Skal lukkes med peker til #7 i denne tasken.

## Original GitHub issues (verbatim)

### Issue #5 — plan-review NEED_CONTEXT verdict is broken — reviewer should never need more context than the bulker provides

**Labels:** bug

## Feedback

The plan-review subsystem (`mill-review-plan.py` → `_review_plan._review_one_batch`) emits `NEED_CONTEXT` verdicts for batches whose Reads/Modifies references are present, exist on disk, AND are successfully resolved by `resolve_ref_paths` AND bulked into the prompt by `bulk_files`.

Two examples from a real run today (mill-polish task, plan review round 4, sonnetmax bulk reviewer):

- **02-helper-modules r4:** Card 5 lists `plugins/mill/scripts/_active.py` in `Reads:`. File exists. `_review_plan._review_one_batch` line 136 calls `bulk_files([overview_path, batch_path, *reads])` — `_active.py` IS in `reads`. No "referenced path not found" warning for it in stderr. Yet reviewer outputs:
  > NEED_CONTEXT: `_active.py` is the sole dependency for Card 5's correctness and is not provided.

- **01-doc-polish r4:** Card 28 lists `plugins/mill/skills/mill-plan/SKILL.md` in `Reads:`. File exists, bulked. Reviewer outputs:
  > NEED_CONTEXT: Cannot verify Card 28's mill-plan SKILL.md edit target without the source file.

Either Sonnet bulk-mode hallucinates "missing files" in long prompts, or there is a silent skip in `bulk_files` not visible from the warning channel.

## Why this matters

`NEED_CONTEXT` blocks the plan-review fixer flow. The frontend cannot apply fixes (there are no findings to act on, only a "give me more files" demand) AND cannot push back via the receiving-review tree (the verdict is not "wrong" — the reviewer literally claims to have less context than it does). The flow stalls until the user manually intervenes.

The reviewer's job is to verify against bulked content. If the bulker promises files in the bulk, the reviewer should never claim those files are absent.

## Suggested fixes

1. **Auto-promote NEED_CONTEXT to tool-use re-run.** When a bulk verdict comes back NEED_CONTEXT, automatically re-invoke that batch's review with the tool-use reviewer (so it can `Read`/`Grep` directly). Treat the tool-use verdict as the authoritative one.
2. **Switch plan-review default to tool-use.** Change `review.plan.batch` and `review.plan.holistic` defaults from `sonnetmax` (bulk) to `sonnetmax_tool` (tool-use). Costs more LLM time but eliminates the failure mode.
3. **Reject NEED_CONTEXT verdicts entirely from the protocol.** If reviewer returns NEED_CONTEXT, raise `ReviewError("reviewer claimed missing context; bulk delivered: <list>")` and abort the round so the flow operator can investigate.

Recommend (1) — auto-promote keeps cost low when bulk works and recovers cleanly when bulk hits this Sonnet quirk.

## Reproduction

Run `/mill-plan` against any task whose plan has rich `Reads:` lists. Round-3 and round-4 of mill-polish reproduce both cases above. Files exist; reviewer claims they don't.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T10:15:00Z

#### Comment from Knatte18

**Cross-ref: same hallucination pattern observed in code-review on this run â€” see comment on #7.**

Same root cause (sonnetmax bulk reviewer claiming a bulked file is missing) reproduces in mill-review-code.py too, not just plan-review. Concrete example documented in #7's latest comment: doc-polish r1, \`mill-plan/SKILL.md\` was in \`Reads:\`, bulked, no warning, reviewer said NEED_CONTEXT; r2 with \`--extra-file\` of the same file APPROVE'd.

The original report's suggested fix (1) â€” *auto-promote NEED_CONTEXT to tool-use re-run* â€” has been validated empirically here, but with a cheaper variant: re-running the SAME bulk reviewer with the claimed-missing files explicitly re-attached as a marked section also works. Doesn't need to switch reviewer modes.

So a 4th fix option to consider:

**(4) Auto-promote NEED_CONTEXT to a same-reviewer re-run with explicit re-attachment.** When verdict is NEED_CONTEXT, parse the missing-file list from \`## Missing context\`, re-invoke the same bulk reviewer with those files prepended as \`## Re-attached files (you said these were missing): ...\`. If the second pass still says NEED_CONTEXT, escalate to the operator (or auto-promote to tool-use as a third fallback).

This is cheaper than (2) "switch default to tool-use" because most batches APPROVE on the first bulk call. The auto-re-run only fires when the hallucination triggers.

**Recommendation update:** combine (4) â†’ (1) â†’ escalate. Two cheap fallbacks before the operator gets involved.

The Builder is currently doing step (4) by hand each time â€” extracting the missing-file list, re-invoking with \`--extra-file\`. Moving that loop into the CLI itself would make the failure invisible to the operator (which is the right outcome for a model hallucination â€” silently retry, escalate only on persistent failure).

### Issue #7 — bulk-mode plan-reviewer hallucinates 'file is not provided' when the file IS in the bulked prompt

**Labels:** bug

## Feedback

Bulk-mode plan-reviewer (sonnetmax/claude-sonnet-4-6 with `--allowedTools ''`) sometimes returns `NEED_CONTEXT` claiming a referenced file is "not provided", even when the file IS demonstrably included in the bulked prompt by `_review_common.bulk_files`.

This is distinct from the related parser bug (issue #5 / parse_batch_refs not handling multi-line bullets — that was a real context-loss). Even after the parser is fixed, the bulk-mode reviewer can produce false-negative "I don't see this file" verdicts.

## Concrete example from this session

`mill-polish` plan, round 4, batch 01 (`01-doc-polish.md`). Card 28's `Reads:` listed `plugins/mill/skills/mill-plan/SKILL.md` as the FIRST sub-bullet under `Reads:` — meaning the multi-line-bullet parser bug did NOT silently drop it (only second-and-later sub-bullets were dropped). The file was successfully bulked into the prompt.

Reviewer verdict:
> NEED_CONTEXT — Cannot verify Card 28's mill-plan SKILL.md edit target without the source file.

The file `plugins/mill/skills/mill-plan/SKILL.md` was in the bulk. Sonnet pattern-matched against ~200k chars of prompt and concluded it was absent, despite delimiter `--- FILE: plugins/mill/skills/mill-plan/SKILL.md ---` being present.

## Why this matters

- Blocks plan-review convergence: NEED_CONTEXT verdicts force the frontend to either push back (which receives the same response next round) or treat them as real findings (which leaves the loop in unresolvable state).
- Wastes LLM rounds.
- Erodes trust: when the reviewer says "I don't see X", the operator has to choose whether to believe a hallucination.

## Suggested fixes

1. **Pre-prompt the reviewer to enumerate the bulk first.** Add to the review-plan template: "Before listing findings, output a `## Files seen in bulk` heading with the path of every file delimited by `--- FILE: ... ---`. This forces the reviewer to scan-and-list before reasoning, surfacing hallucinated absences." If the enumeration is incomplete, that's a reproducible signal — the script could re-prompt with "you missed X; please re-scan."

2. **Integrity-check field at top of bulk.** `bulk_files` prepends a manifest: `Files included (N=12, hash=abc): a, b, c, ...`. Reviewer is instructed to verify the manifest count matches what it sees. Discrepancy = retry.

3. **Auto-promote NEED_CONTEXT to a re-run with explicit re-attachment.** When verdict is NEED_CONTEXT, parse the missing-file list out of the response, and re-invoke the reviewer with those files prepended again as `## Re-attached files (you said these were missing):`. If the second pass still says NEED_CONTEXT, escalate to the operator.

4. **Switch to a model with better long-context recall for plan review.** Gemini Flash (the planned model per architecture) has a much larger context window and may be less prone to long-context-haystack hallucinations than Sonnet bulk. Validate empirically once Gemini Flash is wired in.

## Recommendation

Combine (1) and (3): the pre-prompt enumeration is cheap (adds ~50 tokens to the response, near-zero LLM cost overhead) and the auto-promote-on-NEED_CONTEXT covers the residual hallucinations. Both are model-agnostic; both work with Gemini Flash too.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:10:00Z
- **Related:** issue #5 (parse_batch_refs multi-line bullet bug)

#### Comment from Knatte18

**Confirmed across review subsystems â€” code review hits the same hallucination, not just plan review.**

This run (mill-polish, sonnetmax bulk code-reviewer, 2026-04-26) reproduces the same false-NEED_CONTEXT verdict:

### Concrete example: doc-polish batch, code-review r1

\`01-doc-polish.md\` Card 5:

\`\`\`
- **Reads:**
  - \`plugins/mill/templates/plan-batch.md\`
  - \`plugins/mill/skills/mill-plan/SKILL.md\`
- **Modifies:**
  - \`plugins/mill/templates/plan-batch.md\`
  - \`plugins/mill/skills/mill-plan/SKILL.md\`
\`\`\`

\`mill-plan/SKILL.md\` is in \`Reads:\` (\`01-doc-polish.md:73\`). File exists. Code-reviewer's bulker (\`_review_code\`) loaded the batch's refs into the prompt. No \`[resolve_ref_paths] warning: referenced path not found\` was emitted for it (only the always-emitted spurious warning for \`hub\\none\` from \`verify: null\`). Verdict from reviewer:

> NEED_CONTEXT â€” Card 5 appends to the "Cards \`Reads:\` must be comprehensive" bullet; cannot verify the change without the file.

Round 2 invoked with \`--extra-file plugins/mill/skills/mill-plan/SKILL.md\` (the same file that was already in the bulk) â†’ APPROVE in 96s. The \"extra\" file was already present; explicit re-attachment seems to be what shook the reviewer out of the false-absent state.

### Implications

1. The hallucination is not plan-review-specific â€” it's a sonnetmax-bulk failure mode. Any of the bulk reviewers (plan, code) is vulnerable.
2. Fix suggestion (3) from the original report â€” *auto-promote NEED_CONTEXT to a re-run with explicit re-attachment of the missing files* â€” is empirically validated here. Re-attaching the same file resolved it without operator intervention.
3. The Builder is currently doing this re-attachment manually (parsing \`## Missing context\` from the review file, looking up paths, re-invoking with \`--extra-file\`). That logic could and should move into \`mill-review-code.py\` itself: on NEED_CONTEXT, automatically re-run once with the claimed-missing files prepended as \`## Re-attached files (you said these were missing): ...\`, and only escalate if the second pass still complains.

### Cross-ref

I filed #20 framing this case as a plan-Reads: omission (i.e., file legitimately missing from the prompt). After more investigation today, that framing is wrong â€” the file WAS in the bulk and the reviewer hallucinated. #20 is a duplicate of this issue and should be closed. I'll comment on #20 to record the correction.

### Suggestion: cheap detection

Have \`bulk_files\` print a manifest line on stderr: \`[bulk_files] N files bulked: a, b, c, ...\`. When the reviewer returns NEED_CONTEXT, the operator (or the auto-promote logic) can grep the manifest to confirm whether the claimed-missing files were actually delivered. If they were, it's a hallucination by definition; if they weren't, it's a legitimate context bug worth a separate finding.

## Context

- mill-polish run, doc-polish batch, code-review r1 (2026-04-26)
- Cross-refs: #5 (same class, plan-review side), #20 (my misframed report â€” actually a duplicate of THIS), #21 (slug-global round counter â€” orthogonal but exacerbates the cost of the hallucination).

### Issue #11 — mill-review-plan per-batch round counter produces mixed-round filesets across re-invocations

**Labels:** bug

## Feedback

`mill-review-plan.py` derives the round number for each batch from disk via `discover_round(reviews_dir, "plan")`. This is invoked PER BATCH inside the parallel section. If `mill-review-plan` is invoked multiple times in succession (e.g. after killing a partial run, or running again with a config-bumped `review.plan.rounds`), batches that already wrote rN files get an rN+1 file on the next invocation while batches without prior reviews get r1. The same logical "review pass" ends up with inconsistent round numbers across batches.

## Concrete example from this session (mill-polish)

After three mill-review-plan invocations (one foreground crash, one killed by user, one completed), the reviews/ dir contained:

- `01-doc-polish-r1.md`, `01-doc-polish-r2.md`, `01-doc-polish-r3.md`
- `02-helper-modules-r3.md` (no r1, no r2 — only r3)
- `03-spawn-core-r2.md`, `03-spawn-core-r3.md`
- `06-repo-shortname-vscode-title-r1.md` (only r1)

Reading "what round are we on?" from this is ambiguous — different batches are at different rounds.

## Suggested fix

Track round number GLOBALLY at the run level, not per-batch. `_review_plan.run` decides ONE round number for the whole pass and passes it down to `_review_one_batch`. Discovery looks at `max(extract_round(f) for f in reviews_dir.glob('*plan-review*'))` instead of per-batch globs.

If a previous run produced a partial pass (some batches at rN, some without), either:
1. **Strict**: refuse to start the next round until all batches have rN files (force user to either re-run the missing batches at rN or delete the partial set and start fresh).
2. **Lenient**: skip batches that already have rN+1 (idempotency); only review batches whose latest is rN.

Recommend (1) for protocol clarity. The user can re-run `mill-review-plan --backfill` to fill in missing rN files before bumping to rN+1.

## Why this matters

- Confuses the convergence rule (issue #6): "0 BLOCKING in round N" is meaningless if different batches are at different N.
- Makes it impossible to read review history chronologically — file listings sort by timestamp but round labels are misleading.
- Wastes LLM time when the user expects "another round across all batches" but gets "round bump for the batches that happened to have files."

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:18:00Z
- **Related:** issue #6 (convergence rule), issue #5 (parser bug)

#### Comment from Knatte18

**Cross-ref: same problem now confirmed in code review subsystem â€” see #21.**

#21 documents the same per-batch-vs-global counter mismatch in \`mill-review-code.py\`. End-of-run on this task: global counter at r17, per-batch counters all r1â€“r4, review file naming uses the global counter (so the skill's crash-recovery glob â€” which expects per-batch numbering â€” would not find them on resume).

So the bug is symmetric across review subsystems. A fix to one would naturally apply to the other if the round-counting logic is in shared code (\`_review_common.py\`?), or it's two separate fixes if each subsystem rolls its own counter.

Quick sanity-check question for whoever picks this up: does \`_review_plan._review_one_batch\` and \`_review_code\` use the same round-counting path? If yes, one fix covers both. If no, they should be unified (and the fix written once).

### Issue #21 — mill-review-code.py uses slug-global round counter — review.code.rounds caps total reviews per task, not per batch

**Labels:** bug

## Feedback

Self-reported during mill-go run on 2026-04-26.

### What happened

After approving \`doc-polish\` (review rounds 1, 2) and \`helper-modules\` (review round "1" — but the CLI logged it as round 3), I tried to run \`mill-review-code.py --batch mill-setup-phases\` and got:

\`\`\`
Round 4 exceeds max 3 for code review
\`\`\`

The CLI is counting reviews **across all batches in the slug**. \`review.code.rounds: 3\` (from \`wiki/config.yaml\`) was being interpreted as "max 3 code reviews for the entire task," not "max 3 review rounds per batch."

### Why this is wrong

mill-go skill, "Code Review loop":

> For each round \`N\` from 1 to \`review.code.rounds\`:

The "round" is per-batch in the skill — a fresh round counter starts at 1 when each batch enters review. But the CLI ignores the batch boundary. With 9 batches, 3 total reviews is roughly enough for batch 1 alone if NEED_CONTEXT triggers (cf. #20 — which it does).

A second symptom: the review file naming uses the global counter. \`helper-modules\`' first review is named \`...-code-review-helper-modules-r3.md\`, not \`r1.md\`. The skill explicitly specifies \`*-code-review-{batch_name}-r{N}.md\` where N is the per-batch round; the CLI is producing the wrong filename, which also breaks the crash-recovery glob in mill-go ("scan reviews/ for a file matching \`*-code-review-{batch_name}-r{N}.md\`").

### Workaround

Set \`review.code.rounds: 50\` in \`.millhouse/config.local.yaml\` to unblock this run. That's clearly not the intent of the config knob.

### Suggested fix

In \`_review_code.py\` / \`mill-review-code.py\`:

1. Compute the round counter per-batch by scanning \`reviews/\` for existing \`*-code-review-{batch_name}-r*.md\` files and incrementing — not by counting all review files.
2. Use the per-batch counter for both the round-cap check and the output filename.
3. Holistic review (no \`--batch\`) can keep its own counter, namespaced as \`*-code-review-holistic-r*.md\` or similar.

Cross-refs: #19 (Builder review-loop is supposed to handle round semantics). With #19 fixed, the per-batch round counter is purely a CLI concern; with #19 unfixed, this bug forces the Builder to bump the global cap before each batch.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T12:01:00Z

#### Comment from Knatte18

**Concrete data from the mill-polish run (2026-04-26):**

The slug-global counter reached **r17** by end of run on a 9-batch task. Per-batch, the actual rounds were:

| Batch | Per-batch rounds | Global counter assigned |
|---|---:|---|
| doc-polish | 1, 2 | r1, r2 |
| helper-modules | 1 | r3 |
| mill-setup-phases | 1 | r4 |
| skill-redesigns | 1 | r5 |
| spawn-core | 1 | r6 |
| mill-claim-multiselect | 1 | r7 |
| merge-abandon-inplace | 1, 2, 3, 4 | r8, r9, r10, r11 |
| repo-shortname-vscode-title | 1 | r12 |
| v1-entrypoints | 1, 2, 3 | r13, r14, r15 |
| holistic | 1, 2, 3 | r16, r17, r18 (in progress) |

Two operational problems this caused:

1. **Default cap of 3 rounds was hit on \`mill-setup-phases\` round 1.** Had to set \`review.code.rounds: 50\` in \`.millhouse/config.local.yaml\` to unblock â€” that override is documented in the file as a workaround pointing back at this issue. With the default cap, the fourth batch in any nontrivial task would silently fail.

2. **Review-file naming uses the global counter.** Files like \`20260426-152407-code-review-merge-abandon-inplace-r8.md\` and \`20260426-153357-code-review-merge-abandon-inplace-r9.md\` exist where the skill expects \`-r1.md\`, \`-r2.md\`. Concretely, the mill-go skill's crash-recovery glob in the Code Review loop step 1 â€” *"scan reviews/ for a file matching \`*-code-review-{batch_name}-r{N}.md\`"* â€” would not find these files on a crash-resume because N is the per-batch round but the filename has the global counter.

So the bug has two surfaces (cap enforcement + filename), both in \`mill-review-code.py\` / \`_review_code.py\`. The suggested fix in the original report (compute round per-batch by scanning \`reviews/\` for existing \`*-code-review-{batch_name}-r*.md\`) covers both â€” the same per-batch counter feeds the cap check AND the filename.

**Additional consideration:** the global counter ALSO breaks when the user makes the same kind of override I had to make. Setting \`rounds: 50\` is a workaround that obscures real exhaustion conditions â€” if a single batch genuinely needs 4+ rounds, it's no longer detectable via the counter. Per-batch counter restores meaningful exhaustion detection.

### Issue #29 — mill-review-code: phantom 'referenced path not found, skipping: <hub>/none' warning on every review run

**Labels:** bug

## Feedback

Self-reported during mill-go run on 2026-04-26.

### What happened

Every single invocation of `mill-review-code.py` during this session (15+ runs across 9 batches + holistic + multiple fix-cycle reviews) emitted the same stderr warning:

```
[resolve_ref_paths] warning: referenced path not found, skipping: C:\Code\millhouse\hub\none
```

The warning fires regardless of which batch is being reviewed (or holistic, no `--batch`), and regardless of whether the batch's `verify:` is `null` or a real command. The path is literally `<hub-cwd>\none` — the string "none" is being treated as a referenced filesystem path.

### Likely cause

The batch frontmatter and overview both use `verify: null` (literal yaml `null`) for batches that don't have a verify command. Somewhere in `_review_code.py` / `_review_common.resolve_ref_paths` (or the parser feeding it), the yaml `null` is being stringified to the Python string `"none"` — possibly via `str(None).lower()`, possibly via `yaml.safe_load` returning `None` and then a downstream f-string converting it, possibly via a `verify or "none"` defaulting expression. The resulting string is then handed to `resolve_ref_paths` which treats it as a relative path, joins it against the hub root, finds nothing, and warns.

### Why this matters

Three reasons, in increasing order of severity:

1. **Cosmetic noise.** Every review log starts with this warning. Easy to dismiss but trains the operator to ignore the warning channel — which means real "referenced path not found" warnings (e.g. a typo in a `Reads:` path) get drowned out.
2. **Indicates a real null-handling bug somewhere upstream.** Either the parser shouldn't be emitting "none" for null fields, or `resolve_ref_paths` shouldn't be treating "none" as a path. One of those layers has a defaulting expression that's masking missing data.
3. **Asymmetry with `null`-treatment elsewhere.** `_plan_dag.iter_batch_verifies` and other helpers treat `verify: null` as "no verify" and skip the field. The bulker/resolver doesn't, suggesting the null-handling discipline hasn't been propagated everywhere.

### Repro

```bash
python plugins/mill/scripts/mill-review-code.py --batch <any-batch-with-verify-null> 2>&1 | grep "resolve_ref_paths"
```

Look at any batch in `mill-polish` with `verify: null` (e.g., `01-doc-polish.md`, `09-skill-redesigns.md`).

### Suggested fix

Easiest: in whatever helper builds the list of referenced paths for the bulker, filter out `None` and the string `"none"` before passing to `resolve_ref_paths`. One-line guard.

Cleaner: track down where "none" is being injected (likely a `str(verify) or "none"` expression somewhere) and fix the source — the rest of the codebase treats `verify: null` as a real null and skips it; this code path should too.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T17:30:00Z

---

### Issue #62 — mill-review-code: per-slug round counter mismatches mill-go's per-batch round; breaks crash-recovery scan

**Labels:** bug
**Filed:** 2026-04-28T10:05:07Z (third sighting; cf. #21 original, #50 second-sighting from bug-1 implementer-tråd)

#### Feedback

`mill-review-code.py` numbers output review files by counting all existing reviews for the slug, regardless of batch. mill-go's status tracks a per-batch `review_round` counter and its crash-recovery scan in SKILL.md uses pattern `*-code-review-{batch_name}-r{N}.md` with N from mill-go.

Observed in worktree-sibling-audit (mill-go run 2026-04-28):
- Batch walk-up-helpers r1 wrote `...-walk-up-helpers-r1.md` (status round=1, CLI round=1) ✓
- Batch integration-regression-test, first review: status round=1, but CLI emitted `round: 2` and wrote `...-integration-regression-test-r2.md`.

Crash-recovery scan with N=1 misses the file → mill-go would re-fire an already-completed review.

Fix options: (a) make the CLI count by `(slug, batch)` instead of slug-wide, or (b) change mill-go's scan glob to `*-code-review-{batch_name}-r*.md` and parse the largest N seen.

#### Why this is the third sighting

#21 was original. #50 was second sighting from bug-1 implementer-tråd. #62 is the third — same bug, different worktree. Underlines that this is fundamental to per-batch state tracking and not a one-off race.

#### Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** hanf/worktree-sibling-audit
- **Timestamp:** 2026-04-28T10:05:07Z

---

### Issue #60 — _review_plan: noisy 'referenced path not found' warnings for plan-internal Creates and cross-batch Reads

**Labels:** bug
**Filed:** 2026-04-28T09:19:04Z

#### Feedback

`mill-review-plan.py` scans every plan file, extracts every `Reads:`/`Modifies:`/`Creates:` path from cards, and tries to bundle the actual file content as context for the reviewer LLM. When a referenced path is missing on disk, it skips with a stderr warning:

```
[_review_plan] warning: referenced path not found, skipping: <abs-path>
```

The reviewer evaluates the plan against the *current on-disk state*, not the plan's expected end-state, and has no model of the batch DAG. So three structurally different cases all collapse into the same warning:

1. **Self-referential** — a card's `Creates:` lists a file that does not yet exist (by definition). Always trips the warning. Pure noise; every plan that creates new files trips it.
2. **Cross-batch** — Batch N's `Reads:` lists a file that Batch M (a depends-on ancestor) `Creates:`. From the DAG's perspective the file *will* exist when Batch N runs; from the reviewer's POV at review time it does not. Trips the warning misleadingly.
3. **Genuine planning error** — a card's `Reads:` lists a path that no batch ever creates and the file is missing on disk. This is what the warning *should* flag.

Reproducer: this 2026-04-28 mill-plan run on `yaml-colon-quoting`. Three batches; Batch 1 creates `plugins/mill/scripts/_yaml_writer.py` and `plugins/mill/unit_tests/test-yaml-writer.py`; Batch 2 cards 2–7 list `_yaml_writer.py` under `Reads:`. Both review rounds (r1 and r2) emitted the warnings. Final r2 verdict was APPROVE on every scope despite the reviewer never being able to open the helper file — it approved the contract on plan-prose alone.

Impact: not blocking, but weakens holistic review quality. The reviewer cannot verify that Batch 2's `Reads:`/`Requirements:` actually match the helper's public API, because the helper file does not exist yet. Cross-batch consistency checks become best-effort prose-vs-prose instead of prose-vs-code.

#### Suggested fix

Pre-compute `creates_union = ∪ all Creates: across all cards in all batches` and `disk_set = files actually on disk`. Suppress the warning when `path ∈ creates_union ∪ disk_set`. Keep emitting the warning when `path ∉ either set` — that is the real planning bug worth surfacing. If you want to be extra strict, also check the depends-on DAG to verify the cross-batch Read appears AFTER the creating batch in topological order; otherwise even a creates-union match is a planning error (Batch A Reads a file Batch Z creates, with no edge between them).

#### How #60 relates to #41 and #43

#41 was about silent skip on path-resolution failures (silent-skip → hard-fail). #43 was about `_review_common.resolve_ref_paths` dropping `wiki/...` references. #60 is about the OPPOSITE problem: too-loud warnings even when path-resolution is "correctly" reporting "not on disk". The fix for #60 makes the warning smarter (suppresses false positives via creates_union check), then #41's hard-fail kicks in cleanly on the remaining genuine cases.

Bundle all three: shared change-area (`_review_plan` / `_review_common` path-resolution).

#### Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** hanf/yaml-colon-quoting
- **Timestamp:** 2026-04-28T09:19:04Z

---

### Issue #63 — _review_common.discover_round uses global per-type counter, breaks per-scope round tracking

**Labels:** bug
**Filed:** 2026-04-28T10:42:49Z (fourth sighting of the round-counter bug class; cf. #21 original, #50 second-sighting, #62 third-sighting; new angle: rounds-cap overflow on holistic review)

#### Feedback

`_review_common.discover_round` returns a global per-type round number across both per-batch and holistic code reviews, which causes two problems:

1. **Holistic exceeds rounds cap.** With `review.code.rounds: 3` and 3 batches, each per-batch review consumes a global round number (r1/r2/r3). The holistic review then lands at r4, and `_review_code.run` (line 144) aborts with `Round 4 exceeds max 3 for code review`. The cap is intended to bound fix iterations per scope, not total reviews.

2. **Per-batch round numbers in status.md disagree with filenames on disk.** `status.md`'s `review_round` is per-batch (starts at 1), but the file is named with the global counter. A batch can have `review_round: 1` while its review file on disk is `-r2.md`. Any orchestrator that looks up "the review for batch X round N" by filename misses it.

Reproduced this run: 3 batches each approved on first review (per-batch r1), filenames on disk became `-r1.md`, `-r2.md`, `-r3.md`. Holistic attempt errored `Round 4 exceeds max 3`. Workaround: bumped `review.code.rounds: 5` in `.millhouse/config.local.yaml`.

Likely fix: scope the round counter by `(review_type, batch_name | "holistic")` rather than by `review_type` alone — both in `discover_round` and in the rounds-cap check.

#### Why this is the fourth sighting AND a new angle

The previous three sightings (#21, #50, #62) all hit the file-name/round mismatch (problem 2). #63 is the first to hit problem 1 — the rounds-cap overflow blocking holistic review entirely. Same root cause, but the cap-check needs the same per-scope fix as `discover_round`. Bundle both fixes — `(review_type, batch_name|"holistic")` is the right scope key for both functions.

#### Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** hanf/yaml-colon-quoting
- **Timestamp:** 2026-04-28T10:42:49Z
