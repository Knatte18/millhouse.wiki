# Review: mill v2 housekeeping: fix, cleanup, and convenience — 06-repo-shortname-vscode-title

```yaml
verdict: NEED_CONTEXT
reviewer_model: sonnetmax
reviewed_file: 06-repo-shortname-vscode-title
date: 2026-04-26
```

## Findings

### [NIT] `repo: null` YAML value crashes `resolve_short_name`
**Step:** Card 16, Req 2 and 3
**Issue:** `cfg.get("repo", {})` returns `{}` only when the key is *absent*; a bare `repo:` in YAML parses as `None`, so `None.get("short_name")` raises `AttributeError`. The listed test cases don't cover this.
**Fix:** Guard with `(cfg.get("repo") or {}).get("short_name", "")`, and add a `repo: null` case to the test suite alongside the existing edge cases.

## Missing context

- `plugins/mill/scripts/mill-claim.py` — Card 17 Req 2 modifies it (hub color-detection, title flip, `resolve_short_name` call); cannot verify whether `cfg` is already loaded in this script, which imports exist, or where the new logic fits.

## Verdict

NEED_CONTEXT
`mill-claim.py` source required to verify Card 17 hub-detection and config-loading feasibility.