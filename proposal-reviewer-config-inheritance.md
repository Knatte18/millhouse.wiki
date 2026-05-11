# Reviewer config inheritance — background

## Why

`wiki/reviewers.yaml` lists every reviewer as a flat entry with `provider`/`model`/`effort`/`tooluse` fully duplicated. Today's entries already differ from each other by 1–2 fields:

- `sonnetmax`, `sonnetmedium` — same provider+model, different effort
- `sonnetmax_tool` — same as `sonnetmax` + `tooluse: true`
- `opusmax`, `opusmedium` — same provider+model, different effort

Adding `sonnet` (the cost-saving baseline), `sonnet_tool`, `opusmedium_tool`, `g25pro`, etc. compounds the duplication — each new variant copy-pastes the provider+model rows. The registry becomes a wall of near-identical YAML, and changing the default Sonnet model id means touching N rows instead of 1.

## What needs to happen

Add `extends:` to the reviewer-entry schema. A child entry inherits all fields from the named base and overrides only the fields it specifies.

Example after refactor:

```yaml
sonnet:
  type: single
  provider: claude
  model: claude-sonnet-4-6
  effort: medium

sonnetmax:
  extends: sonnet
  effort: max

sonnetmax_tool:
  extends: sonnetmax
  tooluse: true

opus:
  type: single
  provider: claude
  model: claude-opus-4-7
  effort: medium

opusmax:
  extends: opus
  effort: max
```

Resolution rule: shallow merge, child fields win, unspecified fields inherited from the chain. Multi-level chains allowed (`sonnetmax_tool → sonnetmax → sonnet`).

## Touch points

- `plugins/mill/scripts/_reviewers.py` — parser resolves the extends-chain at load time; cycle detection raises `ReviewerConfigError`.
- `wiki/reviewers.yaml` — refactor existing entries to use base + override pattern.
- `plugins/mill/templates/reviewers.yaml` (if present — verify) — mirror the refactor so new hubs ship with the inheritance form.
- `plugins/mill/unit_tests/test-reviewers.py` — add tests for: single-level extends, multi-level chain, cycle detection, missing-base error, override semantics.
- `CLAUDE.md` review-terminology section — note the schema change.
- `wiki/reviewers.yaml` header comment — document `extends:` syntax inline so operators editing the file see the rule.

## Open questions

- **Cycle detection**: hard error at load time. No silent fallback — a cycle is a config bug, not a runtime condition.
- **Multiple inheritance**: not supported. `extends:` accepts a single string. Keeps resolution trivial; we have no use case requiring multiple parents.
- **Rollout**: ship the parser changes first (parser handles both flat and extends forms), deploy, then flip `wiki/reviewers.yaml` to the inheritance form in a second commit. Matches the existing backwards-compat rollout pattern.
- **Required fields after resolution**: validate that the resolved entry has `type`, `provider`, `model` set. Missing-after-merge is an error.

## Why not do this now

The current 5 entries duplicate maybe 15 lines total. Inheritance adds a parser, cycle detection, tests, and doc churn. Break-even is around 10+ entries. Defer until the variant count grows — opus and gemini variants are realistic candidates that would push past the threshold.
