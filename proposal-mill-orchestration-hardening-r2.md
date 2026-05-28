# mill-go / mill-merge / plan-validator follow-up bugs (round 2)

## Why

#007 `mill-orchestration-loop-hardening` and #008 `mill-merge-teardown-recovery` cleared the first round of pipeline bugs but six more surfaced during subsequent runs. Each is small in isolation; grouped because they touch the same surfaces (`mill-go SKILL.md`, `millpy-fix.py`, `_plan_validate.py`, `_config.py`, `mill-merge SKILL.md`, `millpy-merge-in-subagent.py`) and serializing them avoids merge churn.

## What needs to happen

### mill-go step 2b cleanliness gate flags Builder's own `commit_sha` write (#397)

End of step 2 ("Parse implementer report") writes the implementer's `commit_sha` into the batch entry on status.md via `_status.set_batch_field`. Step 2b then computes `_cleanliness.compute_new_dirt` against the worktree and finds `_mill/status.md` modified -- the Builder's own bookkeeping write. Two paths:

1. (a) Move the `commit_sha` write to AFTER the cleanliness check (don't dirty the worktree before checking dirtiness). Cleaner, but the Builder then has to remember to write it later.
2. (b) Take the cleanliness snapshot AFTER the `commit_sha` write but BEFORE the next batch starts. Cleanliness then measures only implementer-introduced dirt.

Recommend (a): write `commit_sha` after the gate, before the commit. Minimal sequencing change.

### millpy-fix.py reports `stuck_type=logic` when commit landed but session ended without JSON (#398)

`millpy-fix.py --scope holistic` returns `{"status":"stuck","stuck_type":"logic","reason":"no structured report"}` when the fixer's claude session ends without emitting the final JSON envelope -- even though a valid fix commit landed on the branch. Forces the operator to manually verify and bypass. Detect "commit landed during session" via `git log session_start_sha..HEAD` and downgrade the stuck classification to `success` (or new `success-no-json`) with the trailing commit SHA reported.

Repro from wiki-v3-followups: holistic fix r1, session `f419d048-...`, commit `e4b7d390` landed before claude sub-spawned `/code-review --effort max` which exhausted the timeout window.

### plan-validator accepts full-suite verify invocations (#392)

`_plan_validate.py` currently checks the `PYTHONPATH=` prefix shape on batch `verify:` commands but does NOT enforce that `verify:` targets a small set of tests. Batches can ship `verify: PYTHONPATH= uv run --project plugins/mill python plugins/mill/unit_tests/run-all.py`, which runs all 77 test files and costs 5+ minutes per round. Add a validator check: warn (or hard-fail) when `verify:` invokes `run-all.py` without `-k <pattern>` or names individual test files. Batches must enumerate the tests their edits exercise.

### `_config.load_config` warns about in-use pipeline config keys (#401)

Every `load_config` call (`_review_common.load_config` / `_config.load_config`) prints:

```
[config] unknown key: pipeline.max_cards_per_batch (in mill-config.yaml)
[config] unknown key: pipeline.max_batch_context_tokens (in mill-config.yaml)
```

Both keys are in-use additions from #371 (batch-sizing) and are read by `_plan_validate.py`. The unknown-key validator either has a stale registry or compares against a wrong schema. Find the registry that lists valid `pipeline.*` keys and add the two new ones. Verify by piping `load_config` output through a stderr grep that asserts no `[config] unknown key:` lines.

### mill-merge step 6 archive-tag `ModuleNotFoundError: _archive_tag` (#402)

mill-merge SKILL.md step 6 invokes `_archive_tag` via the cached `${CLAUDE_PLUGIN_ROOT}/scripts/` install. When the cache install predates the task branch's `_archive_tag.py` addition (i.e., cache lag during the same session where mill-merge added the helper), the import raises `ModuleNotFoundError`. Two fixes:

1. Documented call should set `PYTHONPATH` to the worktree's plugin scripts dir (not the cache) when the worktree has a local plugin copy -- same self-modifying-repo logic mill-go already uses.
2. Detect the lag at the call site and surface a clearer error message that points at `uv sync --project plugins/mill` rather than failing on `ModuleNotFoundError`.

Same root cause also produced the `unknown key: pipeline.*` warnings throughout the run -- fixing #401 in this task covers both observed symptoms.

### mill-merge-in conflict-resolver kept modify side of modify/delete (#399)

`millpy-merge-in-subagent.py --mode conflicts` defaults to keeping the modified file on a modify/delete conflict, even when the deletion in main was a semantic replacement (the deleted file was consolidated into a different file with broader scope). Observed in wiki-v3-followups: `plugins/mill/unit_tests/test-no-direct-rmtree.py` was DELETED in main (replaced by `test-guards.py` with allowlist + broader gate) and MODIFIED in the task branch. Subagent kept the task-branch modified version; after commit, two files covered overlapping ground and the consolidated suite was no longer authoritative.

Fix: on modify/delete, the subagent must read the surrounding git log on main (`git log -- <deleted-path>` + `git show <deletion-commit>`) and detect "replacement" patterns (commit message references the new file, or the deletion commit also adds a file in the same dir with overlapping content). When detected, prefer the delete; otherwise prompt rather than silently keeping modify.

## Done when

- All 6 referenced GitHub issues closed.
- mill-go step 2b no longer flags its own commit_sha write.
- millpy-fix holistic recognises "commit landed without JSON" as success-equivalent.
- plan-validator rejects (or warns on) full-suite verify invocations.
- `load_config` is silent for `pipeline.max_cards_per_batch` and `pipeline.max_batch_context_tokens`.
- mill-merge step 6 either uses the worktree plugin path or surfaces the lag clearly.
- mill-merge-in detects modify/delete-as-replacement and does not silently keep the modify side.

## Sources

- #397, #398, #392, #401, #402, #399
