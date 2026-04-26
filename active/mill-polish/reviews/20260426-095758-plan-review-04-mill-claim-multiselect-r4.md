# Review: mill v2 housekeeping: fix, cleanup, and convenience — 04-mill-claim-multiselect

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 04-mill-claim-multiselect
date: 2026-04-26
```

## Findings

### [BLOCKING] Integration test not covered by verify
**Step:** Card 13
**Issue:** Card 13 creates `plugins/mill/integration_tests/test-mill-claim.py` but the batch `verify:` is `python plugins/mill/unit_tests/run-all.py`, which never touches `integration_tests/`. Per review criteria, adding an integration test file that `verify:` cannot reach is BLOCKING — even when the plan explicitly marks it "on demand."
**Fix:** Either add a second `verify:` entry that runs the integration test (e.g. `python plugins/mill/integration_tests/test-mill-claim.py`) or move Card 13's integration test entirely out of scope (e.g. into a follow-on card or batch note) so no integration test file is created by this batch.

### [NIT] `_subprocess_util.py` absent from Card 10 Reads
**Step:** Card 10, Requirement 4 (`detect_inplace`)
**Issue:** `detect_inplace` explicitly calls `_subprocess_util.run(...)` but `plugins/mill/scripts/_subprocess_util.py` is not listed in Card 10's Reads field.
**Fix:** Add `plugins/mill/scripts/_subprocess_util.py` to Card 10's Reads list.

## Verdict

REQUEST_CHANGES
One BLOCKING: integration test created but not reachable via `verify:`.