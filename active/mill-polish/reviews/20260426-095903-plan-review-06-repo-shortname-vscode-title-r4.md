# Review: mill v2 housekeeping: fix, cleanup, and convenience — 06-repo-shortname-vscode-title

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 06-repo-shortname-vscode-title
date: 2026-04-26
```

## Findings

### [BLOCKING] Overview DAG missing `mill-claim-multiselect` dependency
**Step:** Batch header vs `00-overview.md`
**Issue:** `00-overview.md` lists batch 06 as `depends-on: [helper-modules]`; the batch file lists `depends-on: [helper-modules, mill-claim-multiselect]`. Both batch 04 and batch 06 modify `mill-claim.py`. A mill-go executor reading the overview DAG would see no ordering constraint between them and could run them concurrently or sequence 06 before 04, producing a git conflict.
**Fix:** Update `00-overview.md` batch index entry for `repo-shortname-vscode-title` to `depends-on: [helper-modules, mill-claim-multiselect]`.

### [NIT] Card 17 SKILL.md example is not runnable — missing `Path` import
**Step:** Card 17, requirement 3
**Issue:** The prescribed `python -c` snippet uses `Path(...)` without `from pathlib import Path`, so the example errors immediately.
**Fix:** Prepend `from pathlib import Path; ` to the import list in the one-liner, e.g. `python -c "from pathlib import Path; import yaml; cfg = yaml.safe_load(Path('<wiki-dir>/config.yaml').read_text(encoding='utf-8')); ..."`.

## Verdict

REQUEST_CHANGES — one blocking DAG inconsistency; fix the overview dependency before execution.