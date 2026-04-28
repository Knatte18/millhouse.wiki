# Batch: yaml-writer-helper

```yaml
task: 1 — par-A — YAML-quoting i alle writers
batch: yaml-writer-helper
cards: 1
verify: python plugins/mill/unit_tests/test-yaml-writer.py
depends-on: []
```

## Batch Scope

Add the foundational `_yaml_writer.quote_scalar` helper and its
dedicated round-trip unit test in one TDD-shaped commit. Pure addition
— no existing files modified, no callers updated yet. The helper and
the test land together so the test is the contract for every writer
that adopts the helper in Batch 2 (adopt-helper-in-writers) and Batch
3 (mill-plan-skill-prequote). External interface: `from _yaml_writer
import quote_scalar` returns the YAML-safe scalar form of a string,
suitable for direct interpolation into a `key: <value>` line.

The batch does not modify any existing source file. The verify command
runs only the new test, so a failure points at exactly one card.

## Cards

### Card 1: implement `_yaml_writer.quote_scalar` with TDD round-trip test

- **Reads:**
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/scripts/_render.py`
  - `plugins/mill/unit_tests/test-active.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/_yaml_writer.py`
  - `plugins/mill/unit_tests/test-yaml-writer.py`
- **Requirements:**
  Write `test-yaml-writer.py` first as a failing test (import will
  fail until the helper module exists); then write
  `_yaml_writer.py` to make the test pass. Land both files in the
  same commit.
  `_yaml_writer.py` follows the existing `plugins/mill/scripts/_*.py`
  conventions: module-level docstring with a Public API list,
  `from __future__ import annotations`, no smoke-test `__main__`
  block. The public function is `quote_scalar(value: str) -> str`.
  Implementation: import `yaml`; call
  `yaml.safe_dump({"_": value}, default_flow_style=False, allow_unicode=True)`;
  the result is `"_: <scalar>\n"`. Slice via `dumped.split(": ", 1)[1]`
  (maxsplit=1 is required because the value itself may contain `": "`),
  then `.rstrip("\n")`. Validate input shape: raise `TypeError` if
  `value` is not a `str`; raise `ValueError` if `value` contains a
  `"\n"` (multi-line scalars are not supported by this helper because
  every caller writes single-line `key: <value>` rows; multi-line
  values must use the literal-block `|` form, which is the caller's
  responsibility).
  `test-yaml-writer.py` follows the style of the existing test files
  in `plugins/mill/unit_tests/`: a `main()` function returning 0 on
  success and 1 on AssertionError, with explicit `print("PASS: …")`
  lines per assertion. The test parametrizes over a list of risky
  scalars defined inside the test module:
  - `"foo: bar"` (colon)
  - `"# heading"` (leading hash)
  - `"-leading-dash"` (leading dash)
  - `"? leading-question"` (leading question mark)
  - `"! leading-bang"` (leading bang)
  - `"true"` (YAML-reserved word)
  - `"false"` (YAML-reserved word)
  - `"null"` (YAML-reserved word)
  - `"yes"` (YAML 1.1 boolean alias)
  - `"no"` (YAML 1.1 boolean alias)
  - `"1.0"` (numeric-looking string)
  - `"42"` (integer-looking string)
  - `"contains 'single' quotes"`
  - `"contains \"double\" quotes"`
  - `""` (empty string)
  - `" leading space"`
  - `"trailing space "`
  - `"2026-04-28T08:35:28Z"` (ISO-8601 timestamp — PyYAML's `SafeDumper` recognises this as a YAML 1.1 timestamp and emits it single-quoted; the round-trip assertion still holds because `safe_load` of the quoted form returns the original string)
  For each value `v` in that list, assert
  `yaml.safe_load(f"k: {quote_scalar(v)}")["k"] == v`. Then assert
  identity-on-output for safe inputs:
  `assert quote_scalar("plain") == "plain"`,
  `assert quote_scalar("kebab-case-123") == "kebab-case-123"`,
  `assert quote_scalar("path/to/file") == "path/to/file"`,
  `assert quote_scalar("1 — par-A — YAML-quoting") == "1 — par-A — YAML-quoting"`
  (em-dash + Norwegian text must round-trip and NOT be quoted; this
  pins the `allow_unicode=True` choice). Do NOT add ISO timestamps to
  the identity-on-output set: PyYAML quotes them by design (see the
  round-trip list above and `Decision: output-stability-for-safe-inputs`
  in `00-overview.md`). Also test the rejection paths: assert
  `TypeError` raised by `quote_scalar(42)`; assert `ValueError`
  raised by `quote_scalar("a\nb")`.
  No registration step is needed in `plugins/mill/unit_tests/run-all.py`
  — the runner glob-discovers every `test-*.py` in its own directory,
  so dropping the new test file in `plugins/mill/unit_tests/` is
  sufficient to wire it into the suite.
- **Commit:** `task: yaml-colon-quoting — add _yaml_writer.quote_scalar with round-trip test`

## Batch Tests

The batch's `verify:` runs `test-yaml-writer.py` standalone:
`python plugins/mill/unit_tests/test-yaml-writer.py`. Exit 0 means
every parametrized round-trip and every identity-on-output assertion
passed. The test covers the full scalar-quoting surface area; later
batches do not need to retest these edge cases (they cover only their
own writer's integration with the helper).
