## Review subprocess execution — background

### Why

Multiple review runs have hit execution-infrastructure failures: timeouts, opaque errors, and no recovery path. Each was filed as a separate issue but shares a common root: the review execution layer was designed for the happy path only.

## Issues

### #80 — holistic review bulk_timeout separate from per-batch

Holistic review with cold cache timed out at 600s (`llm.bulk_timeout`). Holistic bundles much more context than per-batch and needs a longer budget. Proposed: `llm.holistic_timeout` key (default 1200s).

### #83 — 600s bulk_timeout too tight for per-batch reviews

Per-batch review timed out at 600s on a 485-line batch file with `effort max`. Bumping to 1200s in `.millhouse/config.local.yaml` cleared it. Default in `wiki/config.yaml` should be raised.

### #84 — No guidance for ERROR-only-aggregate verdict

When per-batch reviewer times out, aggregate verdict is `REQUEST_CHANGES` but no review file exists — nothing to read or fix. mill-plan SKILL.md should add a step 4.5: if all non-APPROVE entries have `verdict: ERROR`, skip the fix-pass and retry immediately. Halt on two consecutive ERROR rounds.

### #86 — subprocess timeout overshoots — claude CLI runs ~200s past deadline

`subprocess.run(timeout=600)` fires SIGTERM but Node-based `claude.CMD` on Windows continues for ~200s. Either add a SIGKILL after grace period, or use a wrapper.

### #87 — No mid-round resume path — partial failure forces full re-run

When the holistic subprocess hangs mid-round after per-batch reviews completed, there is no way to resume. Re-running re-runs everything. Fix: detect existing per-batch review files for the current round and skip them; only run holistic if missing.

### #93 — _llm_claude: CLI failures surface as empty stderr

Rate-limit rejections and other CLI-side failures exit 1 with empty stderr — caller cannot distinguish "rate-limited", "auth missing", "subprocess crashed". Fix: parse stdout for `rate_limit_event` and `result.is_error` on non-zero exit. Add `LLMRateLimitError(LLMError)` subclass with reset timestamp.

### #104 — millpy-review-code: ReviewError prints only a [bracket]-prefix line, no clear ERROR signal

**Labels:** bug
**Filed:** 2026-04-30T19:52:30Z

When `_review_common.resolve_ref_paths` raises `ReviewError` because a referenced path is missing, the CLI exits with code 1 but the only stderr output is a line like `[resolve_ref_paths] referenced path not found: '...'`. No `Error:` prefix, no traceback, no "review failed" summary — reads as a warning. Fix: catch `ReviewError` at the CLI top level (`millpy-review-code.py`) and print `ERROR: <message>` + a hint pointing at the originating plan file.

## Fix locations

- `plugins/mill/scripts/_llm_claude.py` — timeout knobs, error parsing, SIGKILL
- `plugins/mill/scripts/millpy-review-code.py` — catch ReviewError, print clear ERROR: prefix (#104)
- `wiki/config.yaml` — raise `llm.bulk_timeout` default, add `llm.holistic_timeout`
- `plugins/mill/skills/mill-plan/SKILL.md` — ERROR-only-aggregate retry step
- `plugins/mill/scripts/_review_plan.py` — mid-round resume via disk state check
