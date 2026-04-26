# Review: mill v2 housekeeping: fix, cleanup, and convenience — repo-shortname-vscode-title

```yaml
verdict: APPROVE
reviewer_model: sonnetmax
reviewed_file: repo-shortname-vscode-title
date: 2026-04-26
```

## Findings

### [NIT] `_make_stub_map` `is_dirty` param is dead code
**Location:** `plugins/mill/unit_tests/test-mill-claim.py` (`_make_stub_map` definition)
**Issue:** `is_dirty: bool = False` is declared as a parameter but never read or used inside the function body — callers that pass it get no effect.
**Fix:** Remove the parameter, or wire it to configure `_subprocess_util.run` return for status calls.

### [NIT] Duplicate entry in smoke-test stubs list
**Location:** `plugins/mill/unit_tests/test-mill-claim.py:test_smoke_import`
**Issue:** `"_subprocess_util"` appears twice in the `stubs` list — the second iteration is a no-op but signals copy-paste sloppiness.
**Fix:** Remove the duplicate entry.

## Verdict

APPROVE — no BLOCKINGs; all Card 17/18 requirements are fully and correctly implemented.