# Review: 7 — par-B — Bug-rydding i review-subsystem — 02-resolve-ref-paths-refactor

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: 02-resolve-ref-paths-refactor
date: 2026-04-28
```

## Findings

### [NIT] "Hit on disk" test spec uses absolute path, not relative
**Step:** Card 9, Part B — `resolve_ref_paths` test
**Issue:** The spec calls `resolve_ref_paths([str(temp_file.name)], temp_dir, root=None)` where `NamedTemporaryFile.name` is an absolute path; `Path(project_root) / absolute` collapses to the absolute value (Python path semantics), so the test passes but exercises absolute-path shortcutting rather than the relative-token production path.
**Fix:** Create the file as `Path(tmpdir) / "test_file.py"`, call with `["test_file.py"]` and `project_root=Path(tmpdir)`.

### [NIT] CLI junction path accepted without follow-up note
**Step:** Card 8, requirement 4
**Issue:** Req. 4 explicitly accepts `wiki_root = (mill_dir / "wiki").resolve()` in `mill-review-plan.py` without flagging it. CLAUDE.md path invariants require `_paths.resolve_wiki_path(git_toplevel)`. Functionally harmless because `.resolve()` follows junctions on Windows, but it lives as a silent exception to the invariant.
**Fix:** Out-of-scope for this batch; a follow-up card or comment in the requirement noting the known deviation would prevent it being re-introduced or silently accepted as the pattern.

## Verdict

APPROVE
Card sequence is correct, all callers updated in-batch, hard-fail contract is clear.