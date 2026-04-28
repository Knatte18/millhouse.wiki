# Review: 7 — par-B — Bug-rydding i review-subsystem — 06-stub-reviewer-and-flow-tests

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 06-stub-reviewer-and-flow-tests
date: 2026-04-28
```

## Findings

### [NIT] NEED_CONTEXT stub response format unspecified
**Step:** Cards 25 and 26, NEED_CONTEXT resume tests
**Issue:** Tests seed a "NEED_CONTEXT response with one missing-path bullet" but neither card specifies the exact string format the stub must contain for batch 05's missing-path parser to fire correctly (placement of `## Missing context` section relative to the yaml fence, bullet format, etc.). Implementer must infer from batch 05 internals.
**Fix:** Add one concrete example string for the seeded NEED_CONTEXT response (e.g. `` "# Review...\n\n## Missing context\n\n- `path/to/file.py`\n\n```yaml\nverdict: NEED_CONTEXT\n```\n" ``) so the test is self-contained without cross-batch archaeology.

### [NIT] `_make_fixture` return value not described
**Step:** Cards 25 and 26, helper definition
**Issue:** The helper is described as returning "a config dict", but `run(cfg, slug, mill_dir, wiki_root, project_root, …)` requires four path values the test must source somewhere. All are derivable from `tmp_path` but the helper's actual return contract (tuple, named dict, or documented side-effect derivation) is left to the implementer.
**Fix:** Specify the helper's return type explicitly — e.g. `-> tuple[dict, Path, Path, Path]` yielding `(cfg, mill_dir, wiki_root, project_root)` — so both test files implement it consistently.

### [NIT] Card 25 Test 1 seeding narrative is internally inconsistent
**Step:** Card 25, Test 1 — per-scope round counter
**Issue:** "Build fixture. Seed three approve responses on the stub." then "Call again … (after seeding one more approve)." Since `seed()` clears the queue before extending, "seeding one more" replaces the remaining two responses from the initial seed of three, not adds to them. The opening "seed three" is therefore misleading — only one response is ever live at a time.
**Fix:** Replace "Seed three approve responses" with "Seed one approve response" (matching the per-call pattern that follows) or explicitly note that each re-seed clears the queue.

### [NIT] Card 26 Test 2 pre-created file needs real timestamp format
**Step:** Card 26, Test 2 — partial re-invocation
**Issue:** "Pre-create `<reviews_dir>/<ts>-plan-review-alpha-r1.md`" uses a placeholder `<ts>`. `discover_round` (after batch 01) matches files against `RE_BATCH = r"^\d{8}-\d{6}-plan-review-…"`, so `<ts>` must be a real `YYYYMMDD-HHMMSS` string for the file to be counted. If an implementer writes `<ts>` literally the round counter sees no prior file and returns r1 instead of r2.
**Fix:** Specify the required format: "use any real `YYYYMMDD-HHMMSS` timestamp string (e.g. `20260101-000000`)".

## Verdict

APPROVE
Plan is coherent and tests correctly exercise all regression targets; four NITs are clarity issues, none affect correctness.