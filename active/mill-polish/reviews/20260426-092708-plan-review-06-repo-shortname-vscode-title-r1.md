# Review: mill v2 housekeeping: fix, cleanup, and convenience — 06-repo-shortname-vscode-title

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 06-repo-shortname-vscode-title
date: 2026-04-26
```

## Findings

### [BLOCKING] Missing mill-claim-multiselect dependency
**Step:** Batch header `depends-on` / Card 17
**Issue:** Card 17's `Reads` explicitly annotates `mill-claim.py (Card 11 / 12)` — meaning it requires the post-batch-04 state of that file. The batch declares only `depends-on: [helper-modules]`, so mill-go may execute batch 06 before batch 04 (mill-claim-multiselect) has created/updated `mill-claim.py` with Cards 11/12.
**Fix:** Change `depends-on: [helper-modules]` to `depends-on: [helper-modules, mill-claim-multiselect]`.

### [NIT] `__all__` in `_paths.py` not updated
**Step:** Card 16, Requirement 2
**Issue:** `_paths.py` declares `__all__ = ["resolve_path", "resolve_git_root", "resolve_wiki_path"]`; adding `resolve_short_name` without updating `__all__` leaves the public API declaration stale.
**Fix:** Card 16 requirements should include updating `__all__` to add `"resolve_short_name"`.

### [NIT] Broken `cfg` reference in SKILL.md one-liner example
**Step:** Card 17, Requirement 3 (SKILL.md Phase 7 example call)
**Issue:** The example inline Python snippet references `cfg` as a bare variable (`resolve_short_name(cfg, '<short-name>')`) but never loads it — running the one-liner verbatim raises `NameError: name 'cfg' is not defined`.
**Fix:** Replace `cfg` in the example with an explicit `yaml.safe_load(Path('<wiki-dir>/config.yaml').read_text())` call, or note that `cfg` must be loaded first in a preceding line.

## Verdict

REQUEST_CHANGES — one BLOCKING: missing `mill-claim-multiselect` in `depends-on`.