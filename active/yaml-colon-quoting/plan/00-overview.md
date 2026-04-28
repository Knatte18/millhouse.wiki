# Plan: 1 — par-A — YAML-quoting i alle writers

```yaml
task: 1 — par-A — YAML-quoting i alle writers
slug: yaml-colon-quoting
approved: false
started: 20260428-085017
parent: main
root: ""
verify: null
```

## Batch Index

_The fenced yaml block below is the authoritative DAG mill-go reads to
schedule batches. Every batch lives at `NN-<batch-slug>.md` in this
directory and is mirrored as one entry here._

```yaml
batches:
  - name: yaml-writer-helper
    file: 01-yaml-writer-helper.md
    depends-on: []
    verify: python plugins/mill/unit_tests/test-yaml-writer.py
  - name: adopt-helper-in-writers
    file: 02-adopt-helper-in-writers.md
    depends-on: [yaml-writer-helper]
    verify: python plugins/mill/unit_tests/run-all.py
  - name: mill-plan-skill-prequote
    file: 03-mill-plan-skill-prequote.md
    depends-on: [yaml-writer-helper]
    verify: null
```

## Shared Decisions

### Decision: helper-shape

- **Decision:** A new module `plugins/mill/scripts/_yaml_writer.py` exposes one public function `quote_scalar(value: str) -> str`. Implementation delegates to `yaml.safe_dump({"_": value}, default_flow_style=False, allow_unicode=True)` and slices off the `_: ` prefix and trailing newline. Raises `TypeError` on non-str input and `ValueError` on multi-line input.
- **Rationale:** PyYAML already encodes every YAML quoting edge case (`:` → single-quote, leading `-` → single-quote, `null`/`true`/`false`/numerics → quoted, control chars → double-quote with escape). Hand-rolling those rules invites partial-coverage bugs. `default_flow_style=False` and `allow_unicode=True` pin the output format so safe inputs return as bare scalars (no diff churn for em-dashes, accented chars, etc.).
- **Applies to:** all batches.

### Decision: per-call-site-quoting

- **Decision:** Quote at the call site immediately before token substitution or f-string composition. The helper takes `str` → returns `str`. Callers: `_active.write`, `_status.render_initial`, `_status.update_field`, `_status.append_phase`, `_status._serialise_batches`, `_builder_lock.acquire`, and the `mill-plan` SKILL prose (which the SKILL author updates so the SKILL's runtime caller pre-quotes every token before invoking `_render.render`).
- **Rationale:** Each writer already owns its composition logic. Pushing quoting one layer up keeps `_render.render` format-agnostic (it renders Markdown, prompt templates, and YAML blocks alike — coupling it to YAML semantics would over-reach). Tests stay narrow: one writer per test.
- **Applies to:** adopt-helper-in-writers, mill-plan-skill-prequote.

### Decision: block-scalar-exclusion

- **Decision:** Values destined for a literal-block scalar (`task_description: |`) MUST NOT pass through `quote_scalar`. The block-scalar form handles colons natively, and quoting the body would emit `task_description: |\n  'foo: bar'` which a `safe_load` returns as the literal string `"'foo: bar'"` (with quotes preserved as data). In `_status.render_initial`'s token loop, the `TASK_DESCRIPTION` token is substituted raw; every other token is pre-quoted via `quote_scalar`.
- **Rationale:** Literal-block scalars are documented in the existing `_status.py:13` comment as the reason `## Batches` lives in its own fenced block — preserving them is a hard constraint. The `task_description: |` form must continue to render as today.
- **Applies to:** adopt-helper-in-writers (Card 3 specifically).

### Decision: type-aware-quoting-in-batches

- **Decision:** `_status._serialise_batches` already accepts mixed-type values (e.g. `review_round: int`). Only `str` values go through `quote_scalar`; `int`, `bool`, and `None` pass through unchanged via `str(value)` (or stringification appropriate to the YAML scalar form).
- **Rationale:** `quote_scalar("3")` returns `"'3'"` (PyYAML quotes numeric-looking strings to disambiguate from int). If `review_round=3` (an int) were stringified to `"3"` then quoted, the on-disk YAML would store a string instead of an int and `read_batches` would round-trip back as `"3"`, not `3`. The branch on type before quoting preserves the existing on-disk schema.
- **Applies to:** adopt-helper-in-writers (Card 5 specifically).

### Decision: output-stability-for-safe-inputs

- **Decision:** `quote_scalar` output for any value containing only YAML-safe characters MUST be byte-identical to the bare value (no quotes added). Locked by explicit unit tests: `assert quote_scalar("plain") == "plain"`, `assert quote_scalar("kebab-case-123") == "kebab-case-123"`, etc. **NOT included in the safe-input set:** ISO-8601 timestamp strings (`"2026-04-28T08:35:28Z"`). PyYAML's `SafeDumper` recognises `YYYY-MM-DDTHH:MM:SSZ` strings as YAML 1.1 timestamps and emits them single-quoted to disambiguate from a parsed `datetime`. ISO timestamps therefore belong in the round-trip parametrized list, where the assertion is `yaml.safe_load(f"k: {quote_scalar(v)}")["k"] == v` (which holds for the quoted form), not the byte-identity assertion. Applies to existing on-disk YAML files: `status.md` and `active.slug.md` written by prior task runs that contain only non-timestamp safe inputs must not be reformatted at next-write; files that historically emitted bare ISO timestamps will pick up single quotes on the next write — that is a one-time, semantically equivalent reformat.
- **Rationale:** Every active task branch on every developer's machine has on-disk YAML files. Reformatting plain-scalar values would dirty the worktree without changing meaning. PyYAML's default emitter produces bare scalars for non-special inputs; the timestamp exception is intrinsic to YAML 1.1 and not negotiable at the helper layer.
- **Applies to:** all batches.

### Decision: test-shape-and-risky-scalar-list

- **Decision:** Every test that exercises a writer round-trips at least three risky scalars: a colon-bearing string, a YAML-reserved word, and a leading-special character. The exhaustive list lives in `test-yaml-writer.py` (parametrized over the helper directly); per-writer tests duplicate a small subset inline rather than importing across test files (consistent with existing test-module style — each test file is self-contained).
- **Rationale:** The bug recurred because no writer had a round-trip test. Locking it in per-writer means future writers added to the same family can copy the test pattern. Cross-test imports would require sys.path manipulation for each test module — bigger churn for marginal benefit.
- **Applies to:** all batches.

### Decision: status-md-template-pre-seed-and-update_field-strictness

- **Decision:** Folded #40: pre-seed `plan: null` in `templates/status-discussing.md` (between `branch:` and `parent:`). `_status.update_field` keeps its strict-key behaviour — raising on absent keys catches typos like `update_field(..., "palan", …)` that would otherwise silently insert a junk key. The pre-seed approach documents the schema and is forward-compatible with any future field that consumers want guaranteed-present.
- **Rationale:** Loosening `update_field` to insert-on-missing trades typo-detection for ergonomics. The pre-seed is one line in one file and survives every future template render.
- **Applies to:** adopt-helper-in-writers (Card 7).

### Decision: status-md-update_field-quoting-vs-existing-callers

- **Decision:** `_status.update_field` runs the value through `quote_scalar` internally and the docstring's "embed quotes if the value contains colons or hash characters" caveat is removed. Existing callers all pass safe values today (slugs, fixed strings, ISO timestamps); their behaviour is unchanged because `quote_scalar` returns safe inputs verbatim.
- **Rationale:** Pushing the quoting responsibility into the helper removes a footgun without changing any caller's behaviour. The docstring update reflects the new contract.
- **Applies to:** adopt-helper-in-writers (Card 4).

### Decision: builder-lock-defensive-quoting

- **Decision:** `_builder_lock.acquire` adopts `quote_scalar` for both `slug` and `timestamp` even though both inputs are regex-validated / ISO-formatted today. Defensive — kills the f-string anti-pattern in this last writer so the bug class doesn't survive in any active YAML emitter.
- **Rationale:** A future caller could accidentally pass a non-validated slug. The cost of routing through `quote_scalar` is a single function call per lock write; the benefit is the f-string anti-pattern leaves the codebase entirely.
- **Applies to:** adopt-helper-in-writers (Card 7).

### Decision: mill-plan-skill-prose-shape

- **Decision:** `plugins/mill/skills/mill-plan/SKILL.md` Phase: Plan section gets a new line after the existing rendering instructions: "Before calling `_render.render`, pre-quote every YAML-bound token value (`<TASK_TITLE>`, `<SLUG>`, `<STARTED>`, `<PARENT_BRANCH>`, `<BATCH_NAME>`, `<BATCH_SLUG>`) via `_yaml_writer.quote_scalar`. The token's substituted value is what lands in a `key: <value>` line, so it must be YAML-safe before substitution." Same instruction covers both `plan-overview.md` and `plan-batch.md` renders.
- **Rationale:** The renders happen inside the SKILL's Claude-driven Python flow, not inside a script. The SKILL prose is the only place where the convention can be described to the next mill-plan run.
- **Applies to:** mill-plan-skill-prequote.

## All Files Touched

- `plugins/mill/scripts/_active.py`
- `plugins/mill/scripts/_builder_lock.py`
- `plugins/mill/scripts/_status.py`
- `plugins/mill/scripts/_yaml_writer.py`
- `plugins/mill/skills/mill-plan/SKILL.md`
- `plugins/mill/templates/status-discussing.md`
- `plugins/mill/unit_tests/test-active.py`
- `plugins/mill/unit_tests/test-builder-lock.py`
- `plugins/mill/unit_tests/test-status.py`
- `plugins/mill/unit_tests/test-yaml-writer.py`
