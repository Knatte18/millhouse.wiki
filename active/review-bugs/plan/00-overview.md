# Plan: 7 — par-B — Bug-rydding i review-subsystem

```yaml
task: 7 — par-B — Bug-rydding i review-subsystem
slug: review-bugs
approved: false
started: 20260428-115231
parent: main
root: ""
verify: null
```

## Batch Index

```yaml
batches:
  - name: discover-round-per-scope
    file: 01-discover-round-per-scope.md
    depends-on: []
    verify: python plugins/mill/unit_tests/run-all.py
  - name: resolve-ref-paths-refactor
    file: 02-resolve-ref-paths-refactor.md
    depends-on: [discover-round-per-scope]
    verify: python plugins/mill/unit_tests/run-all.py
  - name: reviewer-interface-session-id
    file: 03-reviewer-interface-session-id.md
    depends-on: [resolve-ref-paths-refactor]
    verify: python plugins/mill/unit_tests/run-all.py
  - name: manifest-and-bulk-expansion
    file: 04-manifest-and-bulk-expansion.md
    depends-on: [reviewer-interface-session-id]
    verify: python plugins/mill/unit_tests/run-all.py
  - name: need-context-resume-fallback
    file: 05-need-context-resume-fallback.md
    depends-on: [manifest-and-bulk-expansion]
    verify: python plugins/mill/unit_tests/run-all.py
  - name: stub-reviewer-and-flow-tests
    file: 06-stub-reviewer-and-flow-tests.md
    depends-on: [need-context-resume-fallback]
    verify: python plugins/mill/unit_tests/run-all.py
```

## Shared Decisions

### Decision: per-scope round counter is the architectural pivot

- **Decision:** `_review_common.discover_round` is changed to `discover_round(reviews_dir, review_type, scope)` where `scope` is `batch_name` (per-batch) or `"holistic"` (holistic). Both file-discovery and the rounds-cap check use the same scope key. Discussion always passes `"holistic"`.
- **Rationale:** Without per-scope counters, every other fix in this plan inherits the slug-global counter bug. Doing the counter change first means subsequent batches can rely on correct round numbering when they add session_id capture, manifest, and resume-fallback semantics.
- **Applies to:** all batches.

### Decision: signature changes land with their callers in one batch

- **Decision:** When a helper signature changes, every caller in the codebase is updated in the same batch. Test files are updated in the same batch as the helper they cover. No batch leaves the unit-test suite in a broken state.
- **Rationale:** Mill-go runs `verify` after every batch. Splitting a signature change across batches means the intermediate state has broken callers and broken tests; mill-go would block on the verify failure at the end of the splitting batch. Bundling the signature + callers + tests keeps each batch's verify green.
- **Applies to:** all batches that touch helper signatures (01, 02, 03).

### Decision: `caller_label` keyword for warnings/errors

- **Decision:** `_review_common.resolve_ref_paths` accepts an optional `caller_label: str = "resolve_ref_paths"` keyword-arg. Used as the prefix in stderr warnings and `ReviewError` messages. `_review_plan` passes `"_review_plan"`; `_review_code` uses the default. The shadow `_review_plan.resolve_ref_paths` is deleted.
- **Rationale:** The two existing copies are character-identical except for the prefix. Single source of truth, no behaviour drift.
- **Applies to:** batch 02.

### Decision: `creates_union` is plan-wide, not DAG-aware

- **Decision:** `creates_union` is the union of every `Creates:` path across every batch in the plan, ignoring depends-on order. Computed once per `run()` call. `_review_plan` and `_review_code` both compute it via the new `_review_common.compute_creates_union(plan_dir)` helper and pass it to `resolve_ref_paths`.
- **Rationale:** Matches the proposal's primary recommendation in #60. The reviewer-LLM still verifies plan-internal consistency in prose; a stricter DAG-aware resolver isn't load-bearing for v2.0.
- **Applies to:** batches 02, 04.

### Decision: wiki-path prefix resolution

- **Decision:** When a raw ref starts with literal `wiki/`, `resolve_ref_paths` resolves against `wiki_root` (passed as new keyword-arg) and strips the prefix: `wiki/active/<slug>/discussion.md` → `wiki_root / "active" / <slug> / "discussion.md"`. All other refs resolve against `project_root / root / raw` as before.
- **Rationale:** #43 documents `wiki/...` refs being dropped. Single prefix check is the minimum change supporting the existing planner pattern.
- **Applies to:** batch 02.

### Decision: hard-fail in `resolve_ref_paths`

- **Decision:** `resolve_ref_paths` raises `ReviewError` when a candidate path is not on disk AND not in `creates_union`. Error message names the path AND the resolution policy (`f"referenced path not found: {raw}; not in plan creates_union, not on disk; resolved candidate: {candidate}"`).
- **Rationale:** Replaces silent-skip + warning with hard-fail on real planning errors (#41). Suppression via creates_union+disk_set+wiki-path covers the legitimate cases (#60).
- **Applies to:** batch 02.

### Decision: defensive `none`/None filter at two layers

- **Decision:** `parse_batch_refs` filters tokens whose `.lower() == "none"` (case-insensitive). `resolve_ref_paths` defensively filters Python `None` and tokens whose `.lower() == "none"` BEFORE any path computation. Regression unit test added.
- **Rationale:** Belt-and-braces — current code partially filters, but case variants and future refactors could leak. Two-line guard at each layer makes leakage impossible.
- **Applies to:** batch 02.

### Decision: reviewer-module interface returns `(text, session_id)`

- **Decision:** `_reviewer_<name>.run(prompt_text, *, session_id=None, resume=False) -> tuple[str, str]`. Returns `(text, session_id)`. Both in-tree reviewers + every call site update in batch 03. The `_implementer_<name>.run` interface is NOT changed (it already returns session_id; no rename needed).
- **Rationale:** `_llm_claude.run_bulk` already returns the tuple; reviewer modules currently discard it. The interface change is a prerequisite for the NEED_CONTEXT resume fallback (batch 05) and is small and mechanical.
- **Applies to:** batch 03 (and subsequent batches that consume session_id).

### Decision: NEED_CONTEXT prevention is the primary fix; resume retry is the fallback

- **Decision:** Primary mitigation:
  1. `## Files included` manifest at the top of every bulked artefact section, listing every bulked file by absolute path (count + flat list).
  2. Expand bulking to include cross-batch dependency files that already exist on disk (`creates_union ∩ disk_set`).
  3. Strengthen the template language: NEED_CONTEXT must name a path NOT in the manifest.

  Recovery fallback (only fires if prevention fails): on first `NEED_CONTEXT`, the backend re-fires the same reviewer with `resume=True, session_id=<id>` and the claimed-missing files re-attached as `## Re-attached files (you said these were missing): ...`. On second `NEED_CONTEXT`, return verdict to the caller. The retry applies symmetrically to plan-batch, plan-holistic, and code-batch reviews; discussion review is exempt.
- **Rationale:** User stance: NEED_CONTEXT appearing is a design smell. Manifest + expanded bulking + strengthened prompts prevent most cases; resume retry is the safety net. Resume reuses warm session — no bulk reload on retry, ~3× faster than fresh.
- **Applies to:** batches 04, 05.

### Decision: Python style + test conventions

- **Decision:** Python 3.13 syntax. Type hints use `X | None` (no `Optional[X]`). Modern walrus, dict-merge, structural-pattern-match are fine where they help readability. Unit tests use `tempfile.TemporaryDirectory()` and write fixtures inline; no real LLM, no real git. Stderr logging via `print(..., file=sys.stderr)`. No `if __name__ == "__main__":` blocks in `_*.py` helpers (CLI scripts and test files are exempt).
- **Rationale:** Codebase convention; CLAUDE.md and existing tests confirm.
- **Applies to:** all batches.

### Decision: stub reviewer for end-to-end flow tests

- **Decision:** Batch 06 introduces `plugins/mill/scripts/_reviewer_test_stub.py`. The module exposes the same `MODE = "bulk"` and the same `run(prompt_text, *, session_id=None, resume=False) -> tuple[str, str]` interface as the live reviewers, but reads its scripted response from a thread-local queue seeded by the test before invoking the backend. New stub-driven end-to-end tests live under `plugins/mill/unit_tests/` (test-review-code-flow.py, test-review-plan-flow.py) so `run-all.py` picks them up and they run with no real claude / no LLM cost.
- **Rationale:** Lets us exercise the round-counter, manifest, creates_union suppression, hard-fail, and NEED_CONTEXT resume paths deterministically inside the unit-test suite. Existing integration_tests/test-review-*.py files (which call real claude) remain untouched.
- **Applies to:** batch 06.

## All Files Touched

- `plugins/mill/scripts/_review_common.py`
- `plugins/mill/scripts/_review_code.py`
- `plugins/mill/scripts/_review_plan.py`
- `plugins/mill/scripts/_review_discussion.py`
- `plugins/mill/scripts/_reviewer_sonnetmax.py`
- `plugins/mill/scripts/_reviewer_sonnetmax_tool.py`
- `plugins/mill/scripts/_reviewer_test_stub.py` (new)
- `plugins/mill/templates/review-plan-batch.md`
- `plugins/mill/templates/review-plan-holistic.md`
- `plugins/mill/templates/review-code-batch.md`
- `plugins/mill/templates/review-code-holistic.md`
- `plugins/mill/unit_tests/test-review-common.py`
- `plugins/mill/unit_tests/test-reviewer-modules.py`
- `plugins/mill/unit_tests/test-review-code-flow.py` (new)
- `plugins/mill/unit_tests/test-review-plan-flow.py` (new)
