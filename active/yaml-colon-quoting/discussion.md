# Discussion: 1 — par-A — YAML-quoting i alle writers

```yaml
task: 1 — par-A — YAML-quoting i alle writers
slug: yaml-colon-quoting
status: discussing
parent: main
```

## Problem

Every helper in `plugins/mill/scripts/` that emits a fenced YAML block
builds it by f-string concatenation or by raw `<TOKEN>` substitution
through `_render.render`. Neither path quotes scalars, so any value
containing `:`, `#`, a leading `-`, a leading `?`, control chars, or
YAML-reserved words (`true`/`null`/numbers) becomes invalid YAML the
moment it lands in a file.

Concretely seen in #14 and #8:

- A task title `"mill v2 housekeeping: fix, cleanup, and convenience"`
  was written verbatim into `.millhouse/active.slug.md`,
  `wiki/active/<slug>/status.md`, and `plan/00-overview.md`. Every
  downstream `yaml.safe_load` crashed with
  `ScannerError: mapping values are not allowed here`.
- `_active.read_slug` re-raised as `ActiveError`. mill-go entry step 2
  halted before reaching the builder lock — the task was unrecoverable
  without hand-quoting the YAML files.
- `_status.read_status` (called by mill-go entry) hit the same crash on
  the broken `task:` line in `status.md`.

The bug is silent until something does a real `safe_load` of the whole
block — `mill-plan` only ever called `append_phase` (regex-based on the
`phase:` line), so broken titles latently survived in `status.md` files
until mill-go started reading the field.

Folded as part of the same task: **#40** — `_status.update_field`
raises `ValueError` when the key isn't already present in the YAML
block. The `mill-plan` SKILL instruction
`_status.update_field(status_path, "plan", f"active/{slug}/plan")`
crashes on the first plan-write because the initial `status.md`
template never declares `plan:`. Pre-seeding `plan: null` in the
template removes the strict-key crash without weakening
`update_field`'s typo-detection.

**Why now:** the bug actively blocks any task whose title contains a
colon (a normal punctuation usage in English and Norwegian). Until this
ships, every spawn either has to avoid colons in titles or hand-edit
two YAML files post-spawn.

## Scope

**In:**

- New helper `plugins/mill/scripts/_yaml_writer.py` exposing
  `quote_scalar(value: str) -> str` built on `yaml.safe_dump`.
- Patch `_active.write` to route every scalar through `quote_scalar`.
- Patch `_status.render_initial` to pre-quote every token before the
  `body.replace("<TOKEN>", value)` substitution loop.
- Patch `_status.update_field` so the value it writes is run through
  `quote_scalar`. Today's callers all pass safe values, but the
  docstring's "embed quotes if the value contains colons" caveat goes
  away — the helper owns it.
- Patch `_status._serialise_batches` so the `batches:` list emits each
  field through `quote_scalar`. The free-text `blocked_reason` field is
  the concrete colon-vulnerable case here.
- Patch the `mill-plan` SKILL prose so the rendering step pre-quotes
  every token (`<TASK_TITLE>`, `<SLUG>`, `<STARTED>`, `<PARENT_BRANCH>`,
  `<BATCH_NAME>`, `<BATCH_SLUG>`) via `quote_scalar` before passing to
  `_render.render`. This covers both `plan-overview.md` and
  `plan-batch.md` template renders.
- Defensive: route `_builder_lock.write_lock`'s f-string through
  `quote_scalar` so the same f-string anti-pattern doesn't outlive the
  rest of the fix.
- Pre-seed `plan: null` in `plugins/mill/templates/status-discussing.md`
  between `branch:` and `parent:` so `update_field(status_path, "plan", …)`
  finds an existing key.
- Round-trip unit tests for every patched writer using a shared
  parametrized list of risky scalars (`:`, `#`, leading `-`, leading
  `?`, leading `!`, `true`, `null`, `1.0`, `"`, `'`, embedded `\n`).
- Round-trip unit test for `_yaml_writer.quote_scalar` itself
  (`yaml.safe_load(f"k: {quote_scalar(s)}")["k"] == s` for every risky
  input, plus identity-on-output for already-safe inputs).

**Out:**

- Reformatting existing on-disk YAML blocks. Existing
  `active/<slug>/status.md` and `plan/00-overview.md` files written by
  prior runs stay as-is; only newly written files use the quoter.
- Migrating the literal-block `task_description: |` form. The block
  scalar handles colons natively (per the comment in `_status.py:13`)
  and stays as a `|`-style render.
- Any change to the `_render.render` token grammar. Quoting happens at
  the call site, not inside `_render`.
- Any cross-cutting refactor of how skills invoke Python helpers
  (mill-plan still drives renders directly; we only pre-quote the
  values it passes).
- The other YAML-handling tasks in the backlog (#52
  worktree-sibling-audit, #43 review path-resolution, etc.) — those
  have their own task slots.
- `mill-add` heading writes (Home.md). They emit Markdown headings and
  body text, not fenced YAML, so the bug doesn't apply.

## Decisions

### quoting-helper-shape

- **Decision:** Add `_yaml_writer.quote_scalar(value: str) -> str` whose
  body is essentially `yaml.safe_dump({"_": value}, default_flow_style=False).split(": ", 1)[1].rstrip("\n")`
  — i.e. delegate to PyYAML so every YAML edge case is handled by the
  same library that reads the file back.
- **Rationale:** PyYAML already encodes the rules (`:` triggers single
  quotes, leading `-` triggers single quotes, `null`/`true`/`false`/
  numerics get quoted, control chars get double-quoted with escapes).
  Hand-rolling them invites partial-coverage bugs identical to the
  current ones. Output for safe inputs is the bare scalar — no churn.
- **Rejected:** (a) Hand-rolled quoter that checks for `:` and `#`
  only — leaks YAML edge cases. (b) Full `yaml.safe_dump` of the whole
  mapping — collapses `task_description: |` into a quoted scalar and
  reflows every key.

### per-call-site-quoting

- **Decision:** Quote at the call site (right before token substitution
  or f-string composition). The helper takes a `str`, returns a `str`,
  and is invoked from `_active.write`, `_status.render_initial`,
  `_status.update_field`, `_status._serialise_batches`,
  `_builder_lock.write_lock`, and the `mill-plan` SKILL.
- **Rationale:** Each writer already owns its own composition logic.
  Pushing quoting one layer up keeps the helpers thin and avoids a
  cross-cutting "render YAML mapping" abstraction. Tests stay narrow
  (one writer per test).
- **Rejected:** New `_render.render_yaml(template, values)` variant
  that auto-quotes — couples `_render` to YAML semantics; `_render` is
  used for non-YAML templates too. Also rejected: `<TASK_TITLE_YAML>`
  token-name convention — magic, easily missed in new templates.

### plan-pre-seed

- **Decision:** Add `plan: null` to `templates/status-discussing.md`,
  between `branch:` and `parent:` (matching the field-order convention
  in the existing template).
- **Rationale:** The mill-plan SKILL line 46 instruction
  `_status.update_field(status_path, "plan", f"active/{slug}/plan")`
  presumes the key exists. Pre-seeding documents the schema; preserves
  `update_field`'s strict-key behaviour (which catches typos like
  `update_field(..., "palan", …)` that would otherwise silently insert
  a junk key).
- **Rejected:** Loosening `update_field` to insert on missing key — the
  strictness has caught real bugs and is worth keeping.

### test-shape

- **Decision:** One unit test file per patched helper (extending the
  existing `test-active.py`, `test-status.py`, `test-builder-lock.py`,
  plus a new `test-yaml-writer.py`). Each test parametrizes over a
  shared list of risky scalars and asserts
  `yaml.safe_load(<written-file>)["<key>"] == original_value` for every
  field that the writer fills.
- **Rationale:** The bug recurred because no writer had a round-trip
  test. Locking it in per-writer means future writers added to the same
  family can copy the test pattern. Avoiding integration tests keeps
  the suite fast.
- **Rejected:** Single integration test that drives mill-spawn end-to-end
  with a colon title — slow, and the unit failure mode is identical.

### output-stability

- **Decision:** Output for safe inputs (no `:`/`#`/leading dash/etc.)
  must be byte-identical to today's output. Verified by a unit test that
  asserts `quote_scalar("plain")` returns `"plain"` (not `"'plain'"`).
- **Rationale:** Every active task branch on every developer's machine
  has on-disk `status.md`/`active.slug.md` files. Reformatting them at
  next-write would dirty the worktree and create pointless commit churn.
  PyYAML's default-style quoter already does the right thing.
- **Rejected:** Always-quote for simplicity — would reformat every
  existing file.

### mill-plan-skill-quoting

- **Decision:** Update `plugins/mill/skills/mill-plan/SKILL.md` so the
  Plan-phase rendering step instructs Claude to call `quote_scalar` on
  every token value before passing the dict to `_render.render`. Both
  the `plan-overview.md` and `plan-batch.md` renders are wrapped.
- **Rationale:** The renders happen inside the SKILL's
  Claude-driven Python flow, not inside a script. The SKILL prose is
  the only place we can describe the new convention.
- **Rejected:** Quoting tokens inside `_render.render` — over-couples
  the renderer to YAML. Also rejected: building a wrapper function in
  `_render.py` — same coupling concern.

### file-headers-and-conventions

- **Decision:** New `_yaml_writer.py` matches the existing helper-module
  conventions in `plugins/mill/scripts/` — flat module, no submodules,
  no `if __name__ == "__main__":` smoke block, public API surface
  documented in the module docstring.
- **Rationale:** Matches `_active.py`, `_status.py`, `_render.py`,
  `_paths.py` shape exactly. Anyone reading the directory should see a
  consistent file layout.
- **Rejected:** Putting `quote_scalar` inside `_status.py` — would imply
  the helper is status-specific, but mill-plan SKILL and
  `_active.write` need it equally.

## Technical context

**Affected files (file-level inventory mill-plan can use as a starting
point for `Reads:`/`Modifies:`/`Creates:`):**

- `plugins/mill/scripts/_yaml_writer.py` — **NEW**. Exposes
  `quote_scalar(value: str) -> str`. Implementation delegates to
  `yaml.safe_dump`.
- `plugins/mill/scripts/_active.py` — `_active.write` (lines 50–82).
  Currently:

  ```python
  body = (
      "# Active task\n\n"
      "```yaml\n"
      f"slug: {slug}\n"
      f"task_title: {task_title}\n"
      f"branch: {branch}\n"
      f"spawned_at: {spawned_at}\n"
      "```\n"
  )
  ```

  After: every interpolated value goes through `quote_scalar`.
- `plugins/mill/scripts/_status.py`:
  - `render_initial` (lines 69–122). The `tokens` dict's values must be
    pre-quoted via `quote_scalar` before the `body.replace` loop. The
    `TASK_DESCRIPTION` token is special: it lives inside a literal-block
    scalar (`task_description: |`), so it must NOT be quote-scalar'd —
    block scalars handle colons natively, and quoting would break the
    `|` form. Skip it explicitly.
  - `update_field` (lines 148–181). Replace
    `lines[i] = f"{key}: {value}{eol}"` with
    `lines[i] = f"{key}: {quote_scalar(value)}{eol}"`. Update the
    docstring to drop the "embed quotes" caveat.
  - `_serialise_batches` (lines 314–344). Replace
    `parts.append(f"{prefix}{key}: {value}")` with
    `parts.append(f"{prefix}{key}: {quote_scalar(str(value))}")` —
    `str(value)` because `review_round` is `int`. Validate behaviour
    for int values: `quote_scalar("3")` returns `"'3'"` (quoted because
    YAML would parse `3` as int). That changes round-trip type for
    `review_round`. **Mitigation:** branch on type — pass numeric
    `int`/`bool`/`None` through unchanged, only run `quote_scalar` on
    strings. The `_BATCH_ALLOWED_KEYS` set tells us which keys are
    string-typed (everything except `review_round`).
- `plugins/mill/scripts/_builder_lock.py` line 141:
  ```python
  body = f"```yaml\nslug: {new.slug}\ntimestamp: {new.timestamp}\n```\n"
  ```
  Route both `slug` and `timestamp` through `quote_scalar`. Inputs are
  safe today (slug regex, ISO timestamp), but the f-string is the same
  anti-pattern.
- `plugins/mill/templates/status-discussing.md` — add `plan: null` line
  between `branch:` and `parent:`. Update the leading HTML comment's
  token-list if needed (no new token; `plan: null` is literal).
- `plugins/mill/skills/mill-plan/SKILL.md` Phase: Plan section
  (lines 34–38). Insert a sentence: "Before calling `_render.render`,
  pre-quote every token value via `_yaml_writer.quote_scalar(value)` so
  YAML-special characters in `<TASK_TITLE>` survive the substitution."
  Mention this for both the overview and batch renders.

**Helpers to reuse:**

- `_render.render` stays as-is — it's the substitution engine. Nothing
  changes about it; only the values passed in get pre-quoted.
- `_status._strip_leading_comment` and the existing `_TOKEN_RE` regex
  both stay.
- The existing `_status._split_fences` lookup machinery is untouched.

**Gotchas:**

- `quote_scalar` must accept `str` only. `_serialise_batches` passes
  ints (`review_round`); the call site branches on type so the helper
  doesn't get a non-string.
- `task_description: |` is a literal-block scalar, not an inline
  scalar. Don't run its content through `quote_scalar` — that would
  emit `task_description: |\n  'foo: bar'` (quoting the body), which is
  syntactically valid but semantically wrong (the parsed value would
  contain the literal quotes). The fix is: in `render_initial`, exclude
  `TASK_DESCRIPTION` from the pre-quote loop.
- PyYAML's `safe_dump` may emit `'…'` (single-quoted) for some inputs
  and `"…"` (double-quoted) for others (e.g. strings with embedded
  newlines or control chars). Both are valid YAML; the round-trip test
  asserts on the parsed value, not the wire form.
- `yaml.safe_dump({"_": "1.0"}, default_flow_style=False)` emits
  `"_: '1.0'\n"` — quotes a stringy "1.0" so the load doesn't return
  a float. That's the desired behaviour for slugs/titles that are
  numeric-looking. Verify in the round-trip test.
- The `default_flow_style=False` argument matters: with the default
  PyYAML can choose flow style for short scalars and emit a trailing
  newline differently. Locking it down keeps `quote_scalar` output
  deterministic.

**Existing tests this fix touches:**

- `plugins/mill/unit_tests/test-active.py` — extend with round-trip
  cases for risky `task_title` values.
- `plugins/mill/unit_tests/test-status.py` — extend the
  `render_initial`, `update_field`, `init_batches`/`set_batch_field`
  tests with risky inputs.
- `plugins/mill/unit_tests/test-builder-lock.py` — extend the lock-write
  test to cover a slug containing `:` (defensive — the slug regex bars
  this in production but the test pins the contract).
- `plugins/mill/unit_tests/test-yaml-writer.py` — **NEW**. Round-trip
  every risky scalar; assert identity on safe inputs.

**Existing tests this fix does NOT touch:**

- The `mill-plan` SKILL's render flow has no Python unit test today
  (the SKILL is prose, not code). The round-trip is covered by
  `test-status.py` and `test-active.py` — same `_yaml_writer` underneath.
- Integration tests (`integration_tests/test-spawn.py` etc.) need no
  changes; they already drive real spawn flows and will pick up the
  fix automatically.

**Module-style invariants:**

- `_yaml_writer.py` follows the same conventions as
  `plugins/mill/scripts/_*.py` peers: module docstring with Public API
  list, `from __future__ import annotations`, no smoke-test `__main__`
  block.

## Constraints

- New module must follow `plugins/mill/scripts/_*.py` flat-module
  convention (no submodules; no `if __name__ == "__main__":` smoke
  blocks per CLAUDE.md "Repo layout pointers").
- Generated YAML must remain parseable by every existing
  `yaml.safe_load` consumer (`_active.read_all`, `_status.read_full`,
  `_status.read_status`, `_status.read_batches`, `_plan_dag.extract_batch_index`,
  `_plan_dag._read_batch_frontmatter`, `_review_plan._load_root_from_overview`).
- `_status.render_initial`'s output for safe inputs (no YAML-special
  chars in any token) must be byte-identical to today's output. Locked
  by a unit test.
- All Python helpers reference `${CLAUDE_PLUGIN_ROOT}` paths only via
  the existing path-resolver helpers (this fix doesn't add any new path
  resolution).
- No changes to the wiki schema beyond adding `plan: null` to the
  status-discussing template — every existing reader of `status.md`
  already handles missing keys gracefully via `.get(...)`.

## Testing

**TDD candidates** (write the failing test first, then the fix):

1. **`_yaml_writer.quote_scalar`** — round-trip test parametrized over
   the risky-scalar list; assert
   `yaml.safe_load(f"k: {quote_scalar(s)}")["k"] == s`. Then write the
   helper.
2. **`_active.write` with colon title** — write a marker with
   `task_title="mill v2 housekeeping: fix"`, read via `read_all`,
   assert the title round-trips. The current implementation must FAIL
   this test (regression guard); patching `write` makes it pass.
3. **`_status.render_initial` with colon title** — same shape, asserts
   `yaml.safe_load` of the written top block has the colon-bearing
   `task:` value intact.
4. **`_status._serialise_batches` with colon `blocked_reason`** —
   `set_batch_field(sp, "x", "blocked_reason", "missing key: foo")`;
   read via `read_batches`; assert the round-trip preserves the colon.
5. **`_status.update_field` with colon value** — update `task` to a
   colon-bearing string; assert `read_full` round-trips. (The mill-plan
   SKILL passes safe values, but the docstring's "embed quotes" caveat
   means the helper has been burdening callers; the test pins the new
   contract.)
6. **`status-discussing.md` template seed** — render the template via
   `_status.render_initial`; assert the resulting top YAML block
   contains a `plan:` key with value `None`. Then call
   `update_field(sp, "plan", "active/foo/plan")` and assert no
   `ValueError`. The current template fails the second assertion.
7. **`_builder_lock.write_lock` with risky slug** — defensive: write a
   lock with a slug containing `:` (bypasses the regex by construction
   in the test); assert it parses back. Pins the contract even though
   real callers only pass regex-safe slugs.

**Risky-scalar list (shared across all round-trip tests):**

- `"foo: bar"` (colon)
- `"# heading"` (leading hash)
- `"-leading-dash"` (leading dash)
- `"? leading-question"` (leading `?`)
- `"! leading-bang"` (leading `!`)
- `"true"` (reserved word)
- `"null"` (reserved word)
- `"1.0"` (numeric string)
- `"contains 'single' quotes"`
- `"contains \"double\" quotes"`
- `"contains\nnewline"` (control char)
- `"plain"` (control: must NOT be quoted in output — byte-identity
  assertion)

**Scenarios mill-plan should map to specific batches/cards:** the planner
is free to bundle these as one batch or split; the test list above is
the contract, not the batch shape. A reasonable split is one batch for
`_yaml_writer` + its tests (TDD seed), one batch for the helper
patches (`_active`, `_status`, `_builder_lock` + their tests + the
template pre-seed), and one batch for the `mill-plan` SKILL prose
update — but mill-plan is the authority on batch sizing.

## Q&A log

- **Q:** Quoting strategy — helper, full `safe_dump`, or hand-rolled?
  **A:** Helper module `_yaml_writer.quote_scalar` wrapping
  `yaml.safe_dump`. Avoids the literal-block-scalar churn and the
  hand-rolled edge-case bug surface.
- **Q:** Where does the quoting happen for the mill-plan SKILL's
  template renders? **A:** At the SKILL's call site — Claude pre-quotes
  each token value before passing to `_render.render`. Keeps `_render`
  format-agnostic.
- **Q:** Scope — three writers (the proposal-named ones) or all
  YAML-emitting helpers? **A:** All six (active, status-render,
  update_field, _serialise_batches, plan-overview/batch via SKILL,
  builder-lock) — same root cause and same fix shape across all of
  them. Splitting leaves known footguns for a later "we'll get to it"
  bug filing.
- **Q:** `plan: null` pre-seed — template change, `update_field`
  loosening, or both? **A:** Template only. Keeps `update_field`'s
  strict-key check, which catches typo'd keys.
- **Q:** Test shape — per-writer unit, integration, or both? **A:**
  Per-writer unit only. Round-trip a shared list of risky scalars
  through each writer; assert identity-on-output for safe inputs.
- **Q:** Output stability for safe inputs — must-have or
  nice-to-have? **A:** Must-have. Reformatting every active task
  branch's on-disk YAML files is unacceptable churn. PyYAML's default
  emitter already produces bare scalars for safe inputs.
- **Q:** What happens to `task_description: |` literal-block? **A:**
  Stays as-is. Block scalars handle colons natively; running their
  content through `quote_scalar` would corrupt the parsed value
  (the load would see literal quote marks). Exclude `TASK_DESCRIPTION`
  from the pre-quote loop in `render_initial`.
- **Q:** Does `_serialise_batches` need type-aware handling? **A:**
  Yes. `review_round` is `int` (per `set_batch_field` validation);
  passing it through `quote_scalar` would emit `'3'` (a string). Branch
  on type at the call site: only run `quote_scalar` on `str` values;
  pass `int`/`bool`/`None` through unchanged.
