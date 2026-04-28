# Batch: adopt-helper-in-writers

```yaml
task: 1 — par-A — YAML-quoting i alle writers
batch: adopt-helper-in-writers
cards: 7
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [yaml-writer-helper]
```

## Batch Scope

Route every existing YAML-emitting writer through the helper added in
Batch 1. Seven cards cover: `_active.write` (1 writer, simple), the
four writers in `_status.py` (`render_initial`, `update_field`,
`append_phase`, `_serialise_batches` — different shapes per call site),
`_builder_lock.acquire` (defensive), and the
`templates/status-discussing.md` pre-seed (#40 fold). Each card pairs a
source-file patch with the matching unit-test extension that asserts
round-trip with at least one risky scalar. After this batch ships,
every fenced-yaml writer in the mill plugin owns YAML-safe quoting at
its boundary.

The batch's verify is the project-wide unit-test runner because the
patches span multiple source files plus their test counterparts and a
template; running the entire suite is the cleanest way to catch any
regression. The full suite already runs in well under a minute on
fixed fixtures so the cost is negligible.

## Cards

### Card 2: `_active.write` adopts `quote_scalar`

- **Reads:**
  - `plugins/mill/scripts/_yaml_writer.py`
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/unit_tests/test-active.py`
- **Modifies:**
  - `plugins/mill/scripts/_active.py`
  - `plugins/mill/unit_tests/test-active.py`
- **Creates:** none
- **Requirements:**
  In `_active.write`, replace each interpolated value in the `body`
  f-string with `quote_scalar(<value>)`. The four fields are `slug`,
  `task_title`, `branch`, `spawned_at`. Add `from _yaml_writer import
  quote_scalar` at the top of the module. Module docstring's
  format-block example stays as-is — the example shows the literal
  rendered shape (which is unchanged for safe inputs), not the source
  code.
  In `test-active.py`, extend the existing `main()` body with a new
  block that writes a marker via `_active.write` with
  `task_title="mill v2 housekeeping: fix, cleanup, and convenience"`
  (a colon-bearing title). Then call `read_all` and assert
  `data["task_title"] == "mill v2 housekeeping: fix, cleanup, and convenience"`.
  Add a `print("PASS: write/read_all round-trip preserves colon in task_title")`
  line. Do not remove or change any existing assertion — extend, don't
  replace.
- **Commit:** `task: yaml-colon-quoting — _active.write quotes task_title via _yaml_writer`

### Card 3: `_status.render_initial` adopts `quote_scalar` with TASK_DESCRIPTION exclusion

- **Reads:**
  - `plugins/mill/scripts/_yaml_writer.py`
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/scripts/_render.py`
  - `plugins/mill/templates/status-discussing.md`
  - `plugins/mill/unit_tests/test-status.py`
- **Modifies:**
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Creates:** none
- **Requirements:**
  In `_status.render_initial`, modify the `tokens` dict construction
  so every entry EXCEPT `TASK_DESCRIPTION` is run through
  `quote_scalar` before assignment. Concretely, the existing dict
  becomes:
  ```python
  tokens = {
      "TASK_TITLE": quote_scalar(task_title),
      "TASK_DESCRIPTION": task_description,  # literal-block scalar; NOT quoted
      "TIMESTAMP": quote_scalar(timestamp),
      "PARENT_BRANCH": quote_scalar(parent_branch),
      "SLUG": quote_scalar(slug),
      "BRANCH": quote_scalar(branch),
  }
  ```
  Add `from _yaml_writer import quote_scalar` at the top of the
  module. Add a one-line comment next to the `TASK_DESCRIPTION` entry
  explaining why it is excluded:
  `# TASK_DESCRIPTION renders inside `task_description: |` (literal block);
  block scalars handle colons natively and quoting would be parsed as data.`
  In `test-status.py`, extend the existing `render_initial` test
  block with three additional assertions:
  1. Render with `task_title="contains: colon"` and assert the YAML
     block parses cleanly: `parsed = yaml.safe_load(<top yaml block>)`,
     `assert parsed["task"] == "contains: colon"`.
  2. Render with `task_description="single line with: colon"` (single
     line — multi-line literal-block re-indentation is a pre-existing
     template limitation outside this batch's scope) and assert
     `parsed["task_description"] == "single line with: colon"`. This
     pins the `block-scalar-exclusion` decision: the value goes into
     a literal block scalar without being quoted, and the colon
     survives because block scalars treat their body as opaque data.
  3. Render with `task_title="plain title"` and assert the rendered
     `task: plain title` line appears verbatim (no extra quotes — pins
     the output-stability-for-safe-inputs decision).
  Add a corresponding `print("PASS: …")` per assertion.
- **Commit:** `task: yaml-colon-quoting — _status.render_initial pre-quotes scalar tokens, exempts task_description`

### Card 4: `_status.update_field` routes value through `quote_scalar`

- **Reads:**
  - `plugins/mill/scripts/_yaml_writer.py`
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Modifies:**
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Creates:** none
- **Requirements:**
  In `_status.update_field`, change
  `lines[i] = f"{key}: {value}{eol}"` to
  `lines[i] = f"{key}: {quote_scalar(value)}{eol}"`. (The `quote_scalar`
  import added in Card 3 covers this card; if Card 3 lands first the
  import is already present, otherwise add it here.)
  Update the docstring: drop the sentence "Written verbatim after
  `key: `; embed quotes if the value contains colons or hash
  characters." Replace with: "Written via `_yaml_writer.quote_scalar`
  so values containing YAML-special characters (`:`, `#`, leading
  `-`, etc.) are quoted automatically. Strict-key behaviour is
  preserved — `key` must already exist in the YAML block; absent
  keys raise `ValueError`."
  In `test-status.py`, extend the existing `update_field` test block
  with one additional assertion: call
  `update_field(sp, "task", "Updated: with colon")`, then read the
  file and assert
  `yaml.safe_load(<top yaml block>)["task"] == "Updated: with colon"`.
  Add a `print("PASS: update_field quotes a value with colon")` line.
  Existing assertion (`assert "task: Updated title" in sp.read_text(...)`)
  stays — the safe-input case still produces the bare scalar.
- **Commit:** `task: yaml-colon-quoting — _status.update_field quotes value via _yaml_writer`

### Card 5: `_status.append_phase` routes phase through `quote_scalar`

- **Reads:**
  - `plugins/mill/scripts/_yaml_writer.py`
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Modifies:**
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Creates:** none
- **Requirements:**
  In `_status.append_phase`, change the YAML-block phase-rewrite line
  `lines[i] = f"phase: {phase}{eol}"` to
  `lines[i] = f"phase: {quote_scalar(phase)}{eol}"`. Use the
  `quote_scalar` import added in Card 3 (or add here if Card 3 has
  not landed yet — implementer should de-duplicate imports if
  re-running on a partially patched file).
  Do NOT change the timeline-row write
  (`new_row = f"{phase}  {timestamp}\n"`). The timeline block is a
  ```text``` fence, not a YAML block — its content is opaque and
  already handles every Python string verbatim. Touching it would
  reformat the existing column-aligned timeline rows for no semantic
  gain.
  Update the function's docstring `phase` parameter description so
  the contract is explicit: "Written via `_yaml_writer.quote_scalar`
  inside the YAML block. Phase names from the closed v2 set
  (`discussing`, `planning`, `coding`, `done`, plus per-round
  variants like `plan-review-r1`) are YAML-safe and pass through
  unquoted; the helper guards against future phase names that might
  contain YAML-special characters."
  In `test-status.py`, extend the existing `append_phase` test block
  with one additional assertion: call
  `append_phase(sp, "weird: phase", "2026-04-22T16:00:00Z")`, then
  call `read_full(sp)` and assert
  `data["yaml"]["phase"] == "weird: phase"`. Add a corresponding
  `print("PASS: append_phase quotes phase with colon")` line. The
  existing assertion (`assert "phase: discussed" in contents`) stays
  unchanged — safe-input round-trip still produces a bare scalar.
- **Commit:** `task: yaml-colon-quoting — _status.append_phase quotes phase via _yaml_writer`

### Card 6: `_status._serialise_batches` adopts type-aware quoting

- **Reads:**
  - `plugins/mill/scripts/_yaml_writer.py`
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Modifies:**
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Creates:** none
- **Requirements:**
  In `_status._serialise_batches`, replace
  `parts.append(f"{prefix}{key}: {value}")` with a type-aware emit:
  ```python
  if isinstance(value, str):
      parts.append(f"{prefix}{key}: {quote_scalar(value)}")
  else:
      parts.append(f"{prefix}{key}: {value}")
  ```
  The else-branch handles `int` (`review_round`), `bool`, and any
  other non-str scalar that round-trips to itself via plain YAML
  emission. (PyYAML's default representer matches Python's `str(int)`
  / `str(bool)` for bool/int values, so the f-string is correct.)
  Add a one-line comment above the type check: `# str values may
  contain YAML-special chars (e.g. blocked_reason); ints/bools
  round-trip via str() and stay unquoted to preserve scalar type.`
  Use the `quote_scalar` import from Card 3 if already added,
  otherwise add it here.
  In `test-status.py`, extend the existing batches test block with
  these new assertions:
  1. Call `set_batch_field(sp, "foundation", "blocked_reason", "missing key: foo")`,
     then read via `read_batches(sp)`, find the `foundation` entry,
     and assert `entry["blocked_reason"] == "missing key: foo"`.
  2. Call `set_batch_field(sp, "foundation", "review_round", 3)`,
     then `read_batches(sp)` and assert
     `entry["review_round"] == 3` (int, not the string `"3"`).
  Add `print("PASS: …")` lines for each assertion.
- **Commit:** `task: yaml-colon-quoting — _status._serialise_batches type-aware quoting`

### Card 7: `_builder_lock.acquire` adopts `quote_scalar`

- **Reads:**
  - `plugins/mill/scripts/_yaml_writer.py`
  - `plugins/mill/scripts/_builder_lock.py`
  - `plugins/mill/unit_tests/test-builder-lock.py`
- **Modifies:**
  - `plugins/mill/scripts/_builder_lock.py`
  - `plugins/mill/unit_tests/test-builder-lock.py`
- **Creates:** none
- **Requirements:**
  In `_builder_lock.py`, in the `body = f"…"` f-string inside
  `acquire` that constructs the lockfile yaml block, change
  `body = f"```yaml\nslug: {new.slug}\ntimestamp: {new.timestamp}\n```\n"`
  to
  `body = f"```yaml\nslug: {quote_scalar(new.slug)}\ntimestamp: {quote_scalar(new.timestamp)}\n```\n"`.
  Add `from _yaml_writer import quote_scalar` at the top of the
  module.
  In `test-builder-lock.py`, extend the existing main() body with a
  block that writes a lock with `slug="injected: colon"` (bypassing
  the regex by direct construction in the test — pass it to
  `acquire` after constructing a synthetic `LockInfo` or call
  `acquire(mill_dir, "injected: colon")` if the public surface
  permits), then reads the lock back via `read(mill_dir)` and asserts
  the slug round-trips. Add the matching `print("PASS: …")` line.
  Existing tests stay intact.
- **Commit:** `task: yaml-colon-quoting — _builder_lock.acquire quotes slug+timestamp`

### Card 8: `templates/status-discussing.md` pre-seed `plan: null`

- **Reads:**
  - `plugins/mill/templates/status-discussing.md`
  - `plugins/mill/scripts/_status.py`
  - `plugins/mill/unit_tests/test-status.py`
- **Modifies:**
  - `plugins/mill/templates/status-discussing.md`
  - `plugins/mill/unit_tests/test-status.py`
- **Creates:** none
- **Requirements:**
  In `plugins/mill/templates/status-discussing.md`, insert a new line
  `plan: null` between the existing `branch: <BRANCH>` line and
  `parent: <PARENT_BRANCH>` line. The result:
  ```yaml
  phase: discussing
  slug: <SLUG>
  branch: <BRANCH>
  plan: null
  parent: <PARENT_BRANCH>
  task: <TASK_TITLE>
  task_description: |
    <TASK_DESCRIPTION>
  ```
  No new token (the literal `null` is YAML's null value). The leading
  HTML comment's token list does not need updating — it lists tokens,
  not literal lines.
  In `test-status.py`, extend the `render_initial` test block with
  one assertion: after rendering, write the file, then call
  `update_field(sp, "plan", "active/yaml-colon-quoting/plan")` and
  assert no `ValueError` is raised. Read back via `read_full(sp)` and
  assert `data["yaml"]["plan"] == "active/yaml-colon-quoting/plan"`.
  Add a `print("PASS: status-discussing template seeds plan: null; update_field('plan', …) does not raise")`
  line. This pins both the template change and the strict-key
  contract: if the seed regresses, this test fails.
- **Commit:** `task: yaml-colon-quoting — pre-seed plan: null in status-discussing template`

## Batch Tests

The batch's `verify:` runs the project-wide unit-test runner:
`python plugins/mill/unit_tests/run-all.py`. This re-runs every
existing test plus the new round-trip assertions added to
`test-active.py`, `test-status.py`, and `test-builder-lock.py` plus
the new `test-yaml-writer.py` from Batch 1. Exit 0 means: (a) the
helper still works, (b) every patched writer round-trips its risky
scalar, (c) the template pre-seed lets `update_field("plan", …)`
succeed, (d) `append_phase` round-trips a colon-bearing phase, (e)
no existing assertion regressed (in particular, the
output-stability assertions for safe inputs in
`test-active.py`/`test-status.py` still pass).
