# Discussion: 7 — par-B — Bug-rydding i review-subsystem

```yaml
task: 7 — par-B — Bug-rydding i review-subsystem
slug: review-bugs
status: discussing
parent: main
```

## Problem

Five bugs in the review subsystem have surfaced over multiple mill-go and mill-plan runs (issues #5, #7, #11, #21, #29, #41, #43, #50, #60, #62, #63 — folded). They cluster into five fix-areas, all touching `_review_common.py` / `_review_plan.py` / `_review_code.py`:

1. **Round-counter is slug-global, not per-batch.** `_review_common.discover_round` returns `max(found_rounds) + 1` across every review file in the slug, regardless of batch. Concrete consequences: per-batch review filenames carry the global counter (so mill-go's crash-recovery glob `*-code-review-{batch_name}-r{N}.md` misses them on resume), the rounds-cap check rejects batch B's first review when other batches have used up the cap, and holistic review at end-of-task hits "Round 4 exceeds max 3" because the global counter has already been bumped to 4 by per-batch passes. Sighted four times across four worktrees (#21, #50, #62, #63).
2. **`verify: null` is interpreted as path `<hub>/none`.** `resolve_ref_paths` emits a phantom warning every code-review run. Reporter's diagnosis (`str(verify) or "none"` somewhere upstream) is speculative; we couldn't reproduce the leak with the current `parse_batch_refs` filter, which suggests it was already partially fixed during mill-polish but lacks regression coverage. The user-visible noise drowns out real `referenced path not found` warnings — see fix 4.
3. **NEED_CONTEXT hallucination.** The bulk-mode reviewer (sonnetmax) sometimes returns `NEED_CONTEXT` claiming a referenced file is "not provided", even when the file IS in the bulk with delimiter `--- FILE: <path> ---`. Reproduced in both plan and code review on `mill-polish`. Manual workaround used by the operator: re-fire with `--extra-file <missing>` (the file that was already bulked) — re-attachment shakes the reviewer out of the false-absent state. The user views recurring NEED_CONTEXT as a design smell, not as a normal state to recover from.
4. **`resolve_ref_paths` silently swallows real planning errors.** Missing refs print a stderr warning and continue. Real planning bugs (typo'd path, dropped wiki ref) get drowned in `verify: null`-style noise (#29). `wiki/...` references are dropped because the helper only tries `project_root / raw` (#43). The proposal calls for hard-fail on genuine misses + correct wiki-path resolution.
5. **`_review_plan` warns on plan-internal Creates and cross-batch Reads.** A card's `Creates:` lists files that don't exist yet — by definition. A later batch's `Reads:` may reference an ancestor batch's `Creates:`. Both trip "referenced path not found" today even though the plan is correct (#60). The warning loses signal and the reviewer never gets to verify cross-batch contracts against the actual code (because the helper file doesn't exist yet at review time).

These bugs interact: weak counter scoping (1) inflates review rounds, hallucinated NEED_CONTEXT (3) burns more rounds, noisy warnings (2, 4, 5) hide real misses. Fixing them in isolation churns the same modules three times against parallel branches; bundling them keeps the change-set coherent.

## Scope

**In:**

- Per-scope round counter in `_review_common.discover_round` keyed by `(review_type, scope)` where `scope ∈ {batch_name, "holistic"}`. Same scope-key drives the rounds-cap check in `_review_code.run` and `_review_plan.run` and the per-batch holistic-review cap separately.
- Defensive filter for `None` and case-insensitive `"none"` in `parse_batch_refs` and `resolve_ref_paths`. Add a regression unit test asserting no `<hub>/none` warning fires for a batch with `verify: null` and Reads/Modifies/Creates carrying the literal `none` token (any case).
- Tighten reviewer prompts to make NEED_CONTEXT the rare-edge it should be: emit a `## Files included` manifest at the top of the bulked artefact section listing every bulked file by absolute path; expand bulking to include cross-batch creates_union files that exist on disk so the reviewer can see ancestor outputs; make the template's source-grounding rule explicitly direct the reviewer to consult the manifest before claiming absence.
- Resume-based NEED_CONTEXT fallback in every reviewer call site that produces findings — `_review_code.run`, `_review_plan._review_one_batch`, and the holistic block inside `_review_plan.run`. On first NEED_CONTEXT, re-fire the same reviewer once with `resume=True, session_id=<prior>` and the missing files prepended as `## Re-attached files (you said these were missing): ...`. On second NEED_CONTEXT, return verdict to the caller. Two attempts max; the second uses the same warm session. `_review_discussion.run` is exempt because discussion has no refs and no NEED_CONTEXT path in practice.
- Hard-fail in `resolve_ref_paths`: raise `ReviewError("referenced path not found: <path>; not in plan creates_union; not on disk")` after suppressing legitimate cases (creates_union, disk_set, wiki path resolved against `wiki_root`). Apply uniformly to discussion / plan / code (discussion has no refs in practice, but the helper is shared).
- Wiki-path resolution: when a raw ref starts with `wiki/`, resolve against `wiki_root` instead of `project_root` (#43).
- `creates_union` pre-computation: collect every `Creates:` path across every batch in the plan, take the union with the on-disk file set, and suppress the warning for refs that fall in either set. Hard-fail only on refs that are in neither.
- Collapse `_review_plan.resolve_ref_paths` (currently shadowing the import from `_review_common`) into the canonical `_review_common.resolve_ref_paths`. The shared helper accepts an optional `caller_label` for the warning prefix; both call-sites pass theirs.
- Reviewer-module interface change: extend `_reviewer_<name>.run` to support session continuation (`run(prompt_text, *, session_id=None, resume=False) -> tuple[str, str]` returning `(text, session_id)`). Required for the NEED_CONTEXT resume fallback. Update both `_reviewer_sonnetmax.py` and `_reviewer_sonnetmax_tool.py` and every call site (`_review_discussion.run`, `_review_plan._review_one_batch`, `_review_plan.run` holistic, `_review_code.run`).

**Out:**

- mill-go SKILL.md changes. Per-scope filename + rounds-cap behaviour aligns the CLI with the skill's existing `*-code-review-{batch_name}-r{N}.md` glob without skill edits. The skill's existing NEED_CONTEXT branch (read `## Missing context`, append to extra_files for next round) stays as the third line of defence after the in-CLI resume fallback.
- Switching `review.plan.batch` / `review.plan.holistic` defaults from `sonnetmax` (bulk) to `sonnetmax_tool` (tool-use). The user's framing — "tighten instructions until NEED_CONTEXT stops happening" — keeps bulk-mode as the default.
- Adding a Gemini Flash provider (the reporter's fix-suggestion 4 from #7).
- Closing #20 as duplicate (manual GH action; can be done after the fix lands).
- Modifying `_plan_dag.iter_batch_verifies` or any `verify:` handling outside the review subsystem.
- Changing `parse_verdict` to reject `NEED_CONTEXT` at the protocol level. The verdict stays valid for true edge cases; the goal is to make it rare, not impossible.

## Decisions

### Round-counter scope key

- **Decision:** `discover_round` and the rounds-cap check both key on `(review_type, scope)` where `scope = batch_name` for per-batch reviews and `scope = "holistic"` for holistic reviews. `discussion` has no batch dimension; its scope is always `"holistic"`. The function takes scope as an explicit parameter; callers compute it from their own context.
- **Rationale:** Matches the proposal's #63 fix exactly and makes per-batch and holistic counters independent. The cap-overflow on holistic ("Round 4 exceeds max 3" after 3 per-batch rounds) goes away because holistic gets its own round-1 bucket. Re-invocations of the same per-batch review still increment correctly because the file regex (`RE_BATCH`) preserves batch identity in filenames. The current schema for review filenames already encodes scope in the name (`<ts>-code-review-<batch>-r<N>.md` for per-batch, `<ts>-code-review-r<N>.md` for holistic), so `discover_round` only has to filter the existing filename glob by scope.
- **Rejected:** "Have callers compute their own filtered file list and discover_round just returns max+1" — this works mechanically but pushes the regex/scope logic to every call site, repeating the existing `RE_SIMPLE` / `RE_BATCH` filtering in each backend. Centralising scope keeps one source of truth.

### `discover_round` signature change

- **Decision:** `discover_round(reviews_dir: Path, review_type: str, scope: str) -> int`. `scope` is required, no default. `_review_discussion.run` passes `"holistic"`; `_review_code.run` passes `batch_name or "holistic"`; `_review_plan` calls `discover_round` once per worker thread inside `_review_one_batch` (scope=batch name) and once at the top of the holistic block in `run()` (scope=`"holistic"`). The per-batch placement (inside the worker, not in `run()` before spawn) is intentional: it lets each batch resolve its own `round_n` from the actual filesystem state for that batch, so a re-invocation that touched only some batches gets correct per-batch numbering naturally without the caller threading round numbers through. The matcher logic:
  - If `scope == "holistic"`: only count files matching `RE_SIMPLE` whose `type` group equals `review_type`.
  - Else: only count files matching `RE_BATCH` whose `type` group equals `review_type` AND `batch` group equals `scope`.
- **Rationale:** Required by the per-scope decision above; spelled out separately because it's a behaviour change to a public helper signature with downstream impact (every call site updates). No default value because every caller has a meaningful scope to pass — defaulting to `"holistic"` would mask call-site mistakes.
- **Rejected:** Optional scope with `"holistic"` default. Hides scope-omission bugs. Reviewed and discarded.

### NEED_CONTEXT prevention is the primary fix; recovery is a fallback

- **Decision:** Treat recurring NEED_CONTEXT as a symptom of weak bulking/instructions, not a state to be recovered from. Primary mitigation:
  1. Add a `## Files included` manifest at the top of every bulked artefact section, listing every bulked file by absolute path (count + flat list). The reviewer is instructed in the template's source-grounding rule to consult the manifest before emitting NEED_CONTEXT.
  2. Expand bulking to include cross-batch dependency files that already exist on disk (creates_union ∩ disk_set) so the reviewer can verify cross-batch contracts even before downstream batches have implemented anything new.
  3. Strengthen the template language: NEED_CONTEXT must name a path that is NOT in the manifest, and explain why the reviewer believes that path is needed.

  Recovery fallback (only fires if prevention fails): on first `NEED_CONTEXT`, the backend re-fires the same reviewer with `resume=True, session_id=<id>` and the claimed-missing files re-attached as `## Re-attached files (you said these were missing): ...`. Reuses the warm session so the reviewer doesn't reload the bulk. On second `NEED_CONTEXT`, return verdict to the caller — mill-go's existing skill-side NEED_CONTEXT branch then handles the third pass by re-firing fresh with `--extra-file`. The retry applies symmetrically to plan-batch, plan-holistic, and code-batch reviews; discussion review is exempt (no refs path, no NEED_CONTEXT semantics in practice).

- **Rationale:** The user's stance: NEED_CONTEXT appearing is a design smell, so the change-set should aim at prevention. The manifest is ~50 tokens per prompt and removes the haystack effect Sonnet hits in 200k-char prompts; expanded bulking removes the cross-batch invisibility (#60's underlying problem). The fallback exists because empirical evidence (mill-polish run) shows that even a perfect bulk occasionally trips Sonnet's long-context recall — the fallback is the safety net, not the primary fix. Resume reuses the warm session (no re-load of the bulk on retry, ~3× faster than a fresh call).
- **Rejected:**
  - Auto-promote to tool-use reviewer: heavier (LLM with file-tool overhead per round) and defers the underlying bug rather than fixing the bulk.
  - Reject NEED_CONTEXT at the protocol level (parse-time error): we still want NEED_CONTEXT for the rare legitimate case where a planner forgot a Reads: entry; a parse-time error would mask that as a verdict-error.
  - Manifest only, no fallback: leaves a known intermittent failure mode unrecovered.
  - Three+ resume attempts: marginal value over two; harder to reason about cost.

### Reviewer-module interface change for session resume

- **Decision:** Reviewer modules expose `run(prompt_text: str, *, session_id: str | None = None, resume: bool = False) -> tuple[str, str]`. Returns `(text, session_id)` so callers can resume. Both `_reviewer_sonnetmax.py` and `_reviewer_sonnetmax_tool.py` adopt this. Every call site (`_review_discussion.run`, `_review_plan._review_one_batch`, `_review_plan.run` holistic, `_review_code.run`) captures the session_id on the first call and passes it on the resume call.
- **Rationale:** `_llm_claude.run_bulk` and `run_tool_use` already return `(text, session_id)`; reviewer modules currently throw away the session id. The interface change is small, mechanical, and covers all current and future reviewer modules without per-module branching.
- **Rejected:** A separate `run_resume()` function on each reviewer module. More surface area, two entry points to keep in sync per reviewer; for no benefit since every existing caller will need session capture anyway.

### Hard-fail on unresolved refs in `resolve_ref_paths`

- **Decision:** `resolve_ref_paths` raises `ReviewError(f"referenced path not found: {raw}; not in plan creates_union, not on disk; resolved candidate: {candidate}")` when:
  - `candidate` does not exist on disk
  - AND `raw` is not in `creates_union` (passed in by caller)
  - AND `raw` (after applying wiki-path resolution) is not in `disk_set`

  The function takes new keyword-args: `creates_union: set[str] | None = None`, `wiki_root: Path | None = None`. Callers (`_review_plan` and `_review_code`) compute creates_union from `parse_batch_refs` over all batch files and pass it in. Discussion review still uses the helper but never has refs to resolve (overview / batch concept doesn't apply); discussion review's call path remains a no-op.
- **Rationale:** Replaces silent-skip + warning with hard-fail on real planning errors (#41). The creates_union + disk_set suppression means legitimate plan-internal Creates and ancestor cross-batch Reads no longer trip the warning (#60). Planners get an actionable error instead of a noisy log line that buries real misses. The error message names the path AND the resolution policy so the planner can immediately tell whether the issue is a typo, a missing depends-on edge, or a wiki path that should have been prefixed with `wiki/`.
- **Rejected:**
  - Continue with warning (current behaviour): fails the proposal's primary requirement (#41).
  - Fail-fast immediately without creates_union check: would break every plan with a Creates: list (the warning is endemic by design today; #60 documents this).
  - Configurable via a flag: adds a switch operators have to remember to set; one fewer knob is better.

### Wiki-path prefix resolution

- **Decision:** When a raw ref starts with the literal prefix `wiki/`, `resolve_ref_paths` resolves it against `wiki_root` (passed as new keyword-arg). The prefix is stripped: `wiki/active/<slug>/discussion.md` resolves to `wiki_root / "active" / <slug> / "discussion.md"`. All other refs resolve against `project_root / root / raw` as before.
- **Rationale:** #43 documents `wiki/...` refs being dropped because the helper only tries `project_root / raw`. Adding a single prefix check is the minimum change that supports the existing planner pattern (cards reference task-state files in the wiki — discussion.md, plan/ files, status.md). Wiki paths are an explicit subsystem; treating the `wiki/` prefix specially matches how `_paths.resolve_wiki_path` already routes wiki state in scripts (see CLAUDE.md Path invariants).
- **Rejected:**
  - Resolve against project_root only: breaks the existing wiki-ref pattern.
  - Config-level alias map: overkill for this single use case.
  - Make the planner write absolute wiki paths: the planner doesn't know `wiki_root`; the resolver does.

### `creates_union` scope

- **Decision:** `creates_union` is the union of every `Creates:` path across every batch in the plan, ignoring DAG order. Computed once per `run()` call by iterating every batch file under `plan_dir` and collecting `parse_batch_refs(bp)`-equivalent extraction restricted to the `Creates:` field. `_review_plan` and `_review_code` both compute it the same way and pass it to `resolve_ref_paths`.
- **Rationale:** Matches the proposal's primary recommendation in #60. Simple to compute (one extra pass over the same files we already parse). Catches both self-referential Creates and cross-batch Reads that depend on ancestor Creates. Genuine planning errors — a `Reads:` path that no batch creates and isn't on disk — still hard-fail.
- **Rejected:**
  - DAG-aware creates_union (only ancestors of the current batch in the depends-on closure): more correct but requires loading and validating the Batch Index DAG inside `resolve_ref_paths`. The reviewer-LLM still verifies plan-internal consistency in prose; a stricter resolver isn't load-bearing for v2.0. Lift to DAG-aware only if we observe ordering bugs in practice.
  - Same as primary, but emit an INFO-level diagnostic when a cross-batch ref crosses a missing depends-on edge: adds a third log channel. Not warranted for a problem we don't have evidence of.

### Collapse `_review_plan.resolve_ref_paths` shadow

- **Decision:** Delete the local `resolve_ref_paths` definition in `_review_plan.py:82`. The canonical version in `_review_common.resolve_ref_paths` accepts an optional `caller_label: str = "resolve_ref_paths"` keyword-arg used as the warning/error prefix. `_review_plan` passes `caller_label="_review_plan"`; `_review_code` passes the default. All other behaviour identical.
- **Rationale:** The two implementations are character-identical except for the warning prefix. Both need the same per-scope/hard-fail/wiki-path/creates-union changes. Two copies will drift again under future maintenance pressure.
- **Rejected:** Keep both, fix both. Minimum delta but increases drift risk.

### Defensive `none` filter in `parse_batch_refs` and `resolve_ref_paths`

- **Decision:** `parse_batch_refs` filters tokens whose `.lower() == "none"` (case-insensitive). `resolve_ref_paths` defensively filters None and tokens whose `.lower() == "none"` before resolving. Add a regression unit test in `test-review-common.py` asserting no warning / error fires for a batch with `verify: null` plus Reads/Modifies/Creates carrying `none` / `None` / `NONE` tokens (any case).
- **Rationale:** I could not reproduce the `<hub>/none` warning with the current code. The existing inline filter (`if t != "none"`) covers the lowercase-inline case. The defensive guard catches case variants and any future regression where `None` leaks through (e.g. a future caller that passes `verify` as a ref string). Belt-and-braces; the lines added are cheap.
- **Rejected:**
  - Test only, no runtime guard: the test pins behaviour at the boundary, but a future refactor could re-introduce the leak; the runtime guard makes leakage impossible.
  - Runtime guard only, no test: leaves the regression bait open for the next refactor.

## Technical context

**Affected files (write surface):**

- [_review_common.py](plugins/mill/scripts/_review_common.py) — `discover_round` (signature), `parse_batch_refs` (filter), `resolve_ref_paths` (signature, hard-fail, wiki-path, creates_union, caller_label).
- [_review_plan.py](plugins/mill/scripts/_review_plan.py) — delete shadow `resolve_ref_paths`, call `discover_round` inside `_review_one_batch` (once per worker thread, scoped to that batch's name) and once at the top of the holistic block (scoped `"holistic"`); compute `creates_union`; pass `wiki_root` and `caller_label` to the canonical resolver; capture session_id from reviewer call (per-batch + holistic); build manifest section in `_review_one_batch` and the holistic block; apply the NEED_CONTEXT resume retry in both `_review_one_batch` and the holistic block.
- [_review_code.py](plugins/mill/scripts/_review_code.py) — pass scope to `discover_round`, compute `creates_union`, pass `wiki_root` to resolver, capture session_id, build manifest in `_build_artefact_section`, NEED_CONTEXT resume fallback (max 1 retry) inside `run`.
- [_review_discussion.py](plugins/mill/scripts/_review_discussion.py) — pass scope `"holistic"` to `discover_round`, capture session_id (no resume fallback needed — no refs, no NEED_CONTEXT path).
- [_reviewer_sonnetmax.py](plugins/mill/scripts/_reviewer_sonnetmax.py) — adopt new interface returning `(text, session_id)`.
- [_reviewer_sonnetmax_tool.py](plugins/mill/scripts/_reviewer_sonnetmax_tool.py) — adopt new interface returning `(text, session_id)`.
- [review-code-batch.md](plugins/mill/templates/review-code-batch.md) — strengthen source-grounding rule to direct the reviewer to consult the manifest before NEED_CONTEXT.
- [review-code-holistic.md](plugins/mill/templates/review-code-holistic.md) — same template strengthening.
- [review-plan-batch.md](plugins/mill/templates/review-plan-batch.md) — same.
- [review-plan-holistic.md](plugins/mill/templates/review-plan-holistic.md) — same.
- [test-review-common.py](plugins/mill/unit_tests/test-review-common.py) — new tests: `discover_round` per-scope (plan-batch, code-batch, discussion-holistic, plan-holistic, code-holistic isolation); `parse_batch_refs` case-insensitive `none` filter; `resolve_ref_paths` hard-fail / creates_union suppression / wiki-path resolution / defensive None+none filter; `caller_label` plumbing.
- [test-review-code.py](plugins/mill/integration_tests/test-review-code.py) — multi-batch fixture asserting per-batch round-counter behaviour across re-invocations; NEED_CONTEXT resume fallback via stub reviewer that returns NEED_CONTEXT once then APPROVE.
- [test-review-plan.py](plugins/mill/integration_tests/test-review-plan.py) — same multi-batch round-counter behaviour; manifest presence in bulked prompt; creates_union suppression assertion.
- [test-review-discussion.py](plugins/mill/integration_tests/test-review-discussion.py) — confirm discussion still uses `"holistic"` scope correctly under the new signature.

**Read-only context (no edits):**

- [mill-go/SKILL.md](plugins/mill/skills/mill-go/SKILL.md) — confirms the skill expects per-batch round numbering in `*-code-review-{batch_name}-r{N}.md` and uses crash-recovery glob with `N` from per-batch state. Per-scope counter aligns the CLI with this expectation; no skill edit needed.
- [mill-receiving-review/SKILL.md](plugins/mill/skills/mill-receiving-review/SKILL.md) — informs the reviewer-side decision tree but is loaded by callers, not by the review backend.
- [_llm_claude.py](plugins/mill/scripts/_llm_claude.py) — `run_bulk`/`run_tool_use` already return `(text, session_id)` and accept `session_id=` and `resume=` kwargs. The reviewer-interface change just stops discarding what's already there.
- [_plan_dag.py](plugins/mill/scripts/_plan_dag.py) — `extract_batch_index` is reused for code-batch lookup. No changes needed (the DAG-aware creates_union variant is rejected in Decisions).
- [plan-batch.md](plugins/mill/templates/plan-batch.md) — defines the `- **Creates:** none` literal-token convention. The `none` filter in `parse_batch_refs` is keyed to this template; the case-insensitive guard catches planner mistakes (`None`, `NONE`).

**Gotchas surfaced during exploration:**

- `_review_plan.py:82` shadows the imported `resolve_ref_paths` from `_review_common`. The local copy's warning prefix is `[_review_plan]`; the common copy's prefix is `[resolve_ref_paths]`. Issue #29's reported prefix `[resolve_ref_paths]` confirms the leak is on the `_review_code` call path, not `_review_plan`. The collapse decision unifies the warning prefix via `caller_label`.
- `RE_BATCH` matches batch names of the shape `[a-z0-9-]+`. The current scope key relies on this; batch names with underscores or uppercase break filename discovery silently. Out of scope for this task — file an issue if observed in practice.
- `parse_batch_refs` returns the raw token strings without resolving. The current "none" filter is `t != "none"` (case-sensitive, lowercase only). The proposed case-insensitive guard expands this to `t.lower() != "none"`. Existing test fixtures use lowercase; new tests must cover `None` / `NONE`.
- `_load_root_from_overview` returns `data.get("root") or None`. An empty string, `null`, missing key, or literal `"none"` all yield `None` because of the `or None` short-circuit. The `<hub>/none` warning therefore cannot originate from `root` — it must come from `raw_paths`. Confirmed by inspection.
- `bulk_files` skips missing files with a stderr warning. Hard-fail in `resolve_ref_paths` runs BEFORE `bulk_files`, so the bulker's warning becomes redundant for the resolved-path case. Keep the bulker's warning for `extra_files` paths that the orchestrator passes in directly (not through the resolver).
- The current `_reviewer_sonnetmax.py` interface (`run(prompt_text) -> str`) is a contract between the backend and reviewer modules. The interface change to return `(text, session_id)` is breaking for any third-party reviewer module — but only the two in-tree modules exist today, so the cost is real but contained. CLAUDE.md is intentionally NOT in the write surface for this task: it is project-local but mill is a plugin used by external repos, so plugin-internal contract changes shouldn't be anchored in the consuming repo's CLAUDE.md. The right propagation pattern (mill-setup writing into the consuming repo's CLAUDE.md, or removing the review-terminology section from CLAUDE.md altogether) is a separate concern handled in another task.

## Constraints

From CLAUDE.md (project-level):

- Plugin scripts must reference `${CLAUDE_PLUGIN_ROOT}` not the source repo. The review subsystem already follows this; no new path-resolution code goes near plugin paths.
- Generated markdown uses fenced ```yaml metadata blocks. New unit-test or fixture files (if any) follow this; review-output schema files already do.
- All path resolution goes through `_paths.py`. The wiki-path prefix logic in `resolve_ref_paths` must use `_paths.resolve_wiki_path` semantics (or the already-resolved `wiki_root` passed by callers). Do not introduce a new `_resolve_wiki` private helper.
- `mill-receiving-review` skill must be loaded before reading review output. Out of scope here; the skill is for callers, not the backend.

From the codebase:

- Python 3.13 (CI). All type hints use the modern `X | None` syntax — no `Optional[X]`.
- No `if __name__ == "__main__":` blocks in `_*.py` helpers.
- Stderr logging via `print(..., file=sys.stderr)` — no logging module yet.
- Unit tests are in-memory (`tempfile.TemporaryDirectory`); no real LLM / git in unit tests.
- Integration tests may invoke real `claude` and real `git`; gated by `.scratch/`.

From the v1 review style (CLAUDE.md):

- Reviews stay tight: per-finding = severity-label + 3–4 short bullets, ~few-hundred tokens total. The manifest section adds ≤ ~50 tokens — within budget.

## Testing

**Unit tests (`test-review-common.py`):**

- `discover_round` per-scope:
  - `(plan, holistic)` ignores `*-plan-review-<batch>-r*.md` files; only `*-plan-review-r*.md` count.
  - `(plan, "<batch>")` ignores `*-plan-review-r*.md` files and other batches' files.
  - Same matrix for `(code, holistic)` and `(code, "<batch>")`.
  - `(discussion, "holistic")` ignores all per-batch files.
  - Cross-type isolation preserved (plan-batch r1 file does not satisfy `discover_round(reviews_dir, "code", "<same-name>")`).
- `parse_batch_refs` case-insensitive `none`:
  - `- **Creates:** None` returns `[]`.
  - `- **Modifies:** NONE` returns `[]`.
  - `- **Reads:**\n  - \`None\`` returns `[]`.
  - `- **Reads:** \`a\`, none` returns `["a"]` (mixed token + none).
- `resolve_ref_paths`:
  - Path on disk → returned.
  - Path NOT on disk + in `creates_union` → returned (suppression).
  - Path NOT on disk + NOT in `creates_union` → raises `ReviewError`.
  - Path with `wiki/` prefix → resolved against `wiki_root`.
  - Path with `wiki/` prefix NOT on disk and NOT in creates_union → raises `ReviewError`.
  - `caller_label="_review_plan"` appears in error message; `caller_label` default appears as `[resolve_ref_paths]`.
  - `None` and case-variant `"none"` tokens silently dropped before any path computation (defensive guard).

**Integration tests (`test-review-code.py`):**

- TDD candidate. Fixture: a multi-batch plan dir (3 batches), a stub reviewer that returns `APPROVE` immediately (ignores prompt). Run mill-review-code per-batch sequentially. Assert each batch gets `r1` filename, NOT `r2`/`r3`. Re-invoke per-batch on batch 1; assert it gets `r2`. Holistic invocation → `r1`.
- NEED_CONTEXT resume fallback: stub reviewer that returns `NEED_CONTEXT` on the first call (with one `## Missing context` entry) and `APPROVE` on the resume call. Assert: backend captures session_id from first call, re-fires with `resume=True, session_id=<captured>`, prompt contains `## Re-attached files`, second NEED_CONTEXT (still in stub) produces NEED_CONTEXT verdict at the JSON boundary (no infinite retry).
- Manifest presence: with a bulk reviewer stub, capture the prompt text; assert `## Files included` section appears at top of `<ARTEFACT_SECTION>` with the count and at least one expected path.

**Integration tests (`test-review-plan.py`):**

- Same multi-batch round-counter assertion as `test-review-code.py`, plus parallel-batch behaviour: every batch gets the same `round_n` on a fresh run (since the call is one invocation across batches), but a re-invocation that touched batch 1 only produces `01-...-r2.md` and leaves the others untouched.
- `creates_union` suppression: fixture where Batch 2 reads a file Batch 1 creates (file does not exist on disk yet). Assert no warning, no error.
- Hard-fail: fixture where Batch 2 reads `nonexistent/path.py` not in any creates and not on disk. Assert `ReviewError` raised.

**Integration tests (`test-review-discussion.py`):**

- Smoke: ensure `discover_round(..., "discussion", "holistic")` behaves correctly across discussion-only fixtures (no false matches against plan-batch files in the same reviews/ dir).

**Test approach principles:**

- Unit tests use `tempfile.TemporaryDirectory()` and write fixture files inline; no real `claude`, no real `git`.
- Integration tests gate the stub reviewer behind a env-var or `--reviewer test-stub` flag; no real LLM cost.
- Existing tests must continue to pass after the signature changes; update them in the same batch as the signature changes (avoid temporary skipped tests).
- Run the full unit-test suite (`python plugins/mill/unit_tests/run-all.py`) before each batch lands.

## Q&A log

- **Q:** Bundle all five fix-areas in one task or split per cluster? **A:** Bundle all five — shared change-area, conflict-resolution cost too high to split.
- **Q:** Round-counter scope key shape? **A:** `(review_type, batch_name | "holistic")`. Discussion always uses `"holistic"`.
- **Q:** `discover_round` signature change? **A:** Yes, explicit `scope` parameter (no default). Centralise filter logic in the helper.
- **Q:** Auto-promote NEED_CONTEXT to a re-fire? **A:** No, prevention is the primary fix — tighten the prompt template + expand bulking + manifest at top of bulk. Recurring NEED_CONTEXT is a design smell, not a state to recover.
- **Q:** Recovery fallback at all? **A:** Yes, but only as a safety net — max two attempts per review call, with `resume=True, session_id=<prior>` on the second so the warm session is reused. Beyond that, return verdict to the caller and let the orchestrator handle a third pass.
- **Q:** Where does the auto-promote logic live? **A:** In the backend (`_review_code.run` and `_review_plan._review_one_batch`), not in the CLI scripts or skill. Keeps the CLI/skill contract simple.
- **Q:** Hard-fail vs warn on unresolved refs? **A:** Hard-fail by raising `ReviewError`, applied uniformly across discussion / plan / code, AFTER suppressing creates_union ∪ disk_set ∪ wiki-path-resolved.
- **Q:** Wiki-path handling? **A:** Refs starting with `wiki/` resolve against `wiki_root` (passed as new keyword-arg).
- **Q:** `<hub>/none` warning depth? **A:** Defensive filter in both `parse_batch_refs` (case-insensitive) and `resolve_ref_paths` (None + case-insensitive `"none"`), plus regression unit test.
- **Q:** `creates_union` scope? **A:** All batches in the plan, regardless of DAG order. Lift to DAG-aware only if ordering bugs surface in practice.
- **Q:** Collapse the shadow `resolve_ref_paths` in `_review_plan`? **A:** Yes — single canonical helper in `_review_common` with optional `caller_label` for warning prefix.
- **Q:** Reviewer-module interface change for session resume? **A:** Yes — `run(prompt_text, *, session_id=None, resume=False) -> tuple[str, str]`. Both in-tree reviewers + every call site update in the same batch.
- **Q:** Out-of-scope items? **A:** mill-go SKILL.md edits (no edit needed once CLI emits per-scope filenames), default reviewer change to tool-use, Gemini Flash provider, closing #20 as duplicate (manual GH action), `_plan_dag` changes, `parse_verdict` rejection of NEED_CONTEXT, CLAUDE.md updates (project-local CLAUDE.md should not document plugin-internal contracts; that propagation pattern is a separate task).
- **Q:** Plan-holistic NEED_CONTEXT retry? **A:** Yes — symmetric with per-batch reviews. Plan-batch, plan-holistic, and code-batch all retry once via `resume=True`; discussion is the only call path exempt.
- **Q:** Where is `discover_round` called for per-batch plan reviews? **A:** Inside `_review_one_batch` (once per worker thread). Each batch resolves its own `round_n`; no caller-side round-number threading.
