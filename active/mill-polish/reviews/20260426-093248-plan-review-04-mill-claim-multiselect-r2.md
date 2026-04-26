# Review: mill v2 housekeeping: fix, cleanup, and convenience — 04-mill-claim-multiselect

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 04-mill-claim-multiselect
date: 2026-04-26
```

## Findings

### [BLOCKING] Card 12 Modifies field omits `_spawn_core.py`
**Step:** Card 12, Requirements 2 + 4
**Issue:** Requirements explicitly place `prompt_merged_entry` in `_spawn_core.py` and extend `multi_select_groom_then_claim`'s signature (also in `_spawn_core.py`), yet the Modifies field lists only `mill-claim.py` and `mill-spawn.py`. An implementer following the card's file list will put `prompt_merged_entry` in the wrong file.
**Fix:** Add `plugins/mill/scripts/_spawn_core.py` to Card 12's Modifies list.

### [NIT] Card 10 Reads annotation understates `_tasks_md.py` dependency
**Step:** Card 10, Reads field
**Issue:** Annotation says "(slug regex)" but `multi_select_groom_then_claim` calls `_tasks_md.remove_entry` and `_tasks_md.append_entry`, which don't exist in the provided source and must arrive from batch 02. An implementer may not realise these functions are a prerequisite.
**Fix:** Update annotation to "(slug regex; `remove_entry`/`append_entry` added by batch 02 helper-modules)".

### [NIT] Card 11 `_spawn_core.py` annotation skips Card 9
**Step:** Card 11, Reads field
**Issue:** Reads lists `_spawn_core.py` as "(Cards 8 + 10)" but step 6 calls `_spawn_core.capture_parent_branch(git_root)`, which is expected from Card 9 (batch 03). Omitting Card 9 leaves an implementer uncertain whether the function exists.
**Fix:** Update to "(Cards 8–10; Card 9 adds `capture_parent_branch`)".

## Verdict

REQUEST_CHANGES — one BLOCKING: Card 12 Modifies field must include `_spawn_core.py`.