# Config schema cleanup + reviewer registry

```yaml
slug: config-schema-refactor
layer: A
blocks: [31 (gemini-reviewer)]
```

## Problem

Current `wiki/config.yaml` has accumulated rot:

- `review.code.holistic_effort: max` is redundant with the `sonnetmax` reviewer name (both encode "max" effort).
- `review.code.self_fix_rounds` lives under `review:` but is an **implementer** parameter, not a reviewer parameter (used by `millpy-implement.py` and `millpy-implement-holistic.py`, never by any review backend).
- `review.code` is asymmetric to `review.plan`: code uses `holistic: true/false` + `per_batch: false` flags + separate `holistic_rounds`/`holistic_effort`; plan uses `batch:`/`holistic:` reviewer slots. No way to set holistic reviewer separately for code.
- `review.discussion.holistic: sonnetmax` (bulk) is wrong — discussion review needs tool-use access to verify claims against the codebase. Bulk-mode discussion reviews are "totalt ubrukelig" because the bulk only contains `discussion.md` content, no source. Already partial-fixed (commit a337579 switched to `sonnetmax_tool`); schema cleanup should formalise the requirement.
- Reviewer module names couple model + effort + mode (`sonnetmax`, `sonnetmax_tool`). Adding a new effort variant means a new file (`sonnetmedium.py`, etc.). Adding a provider means more files. Combinatorial explosion is starting.

## Design

### Two clean layers

**LLM-provider** (one file per provider, multi-model):

- `_llm_claude.py` — calls all Claude models (sonnet/opus/haiku) via `model=` arg; exposes `run_bulk(...)` and `run_tool_use(...)`.
- `_llm_gemini.py` — calls all Gemini models (2.5-flash/2.5-pro/etc.) via `model=` arg; exposes `run_bulk(...)` and `run_tool_use(...)`.

Adding a provider = one new file. Model knowledge lives here only.

**Reviewer (strategy)** — only two files for the foreseeable future:

- `_reviewer_single.py` — one LLM call. Reads `provider`, `model`, `effort`, `tooluse` from the resolved reviewer spec; dispatches to the correct `_llm_<provider>.run_bulk` or `run_tool_use`.
- `_reviewer_cluster.py` — composes N single-reviewers + a handler. Recursively resolves `use:` references in `workers`/`handler` blocks.

Reviewer files are **strategy patterns**, not model wrappers. No more `_reviewer_sonnetmax.py`, `_reviewer_sonnetmax_tool.py`, etc.

### Reviewer registry — `wiki/reviewers.yaml`

Named reviewer definitions. Edited rarely, separate from the role-config:

```yaml
sonnetmax:
  type: single
  provider: claude
  model: sonnet
  effort: max

sonnetmedium:
  type: single
  provider: claude
  model: sonnet
  effort: medium

sonnetmax_tool:
  type: single
  provider: claude
  model: sonnet
  effort: max
  tooluse: true

g25flash:
  type: single
  provider: gemini
  model: 2.5-flash
  effort: max

g25flash_lo:
  type: single
  provider: gemini
  model: 2.5-flash
  effort: low

g25flash-x3-sonnetmax:
  type: cluster
  workers: { use: g25flash, count: 3 }
  handler: { use: sonnetmax }

g25flash-x3-self:
  type: cluster
  workers: { use: g25flash, count: 3 }
  handler: { use: g25flash }
```

**Rules:**
- `type:` is exactly `single` or `cluster`.
- `provider:` is required for `type: single`. Bestemmer entydig hvilken `_llm_*.py` lastes.
- `tooluse:` is a boolean flag (default `false`). When `true`, dispatch builds tool-use-prompt and reviewer calls `run_tool_use`; when `false`, builds bulk-prompt and calls `run_bulk`.
- `effort:` is provider-specific; passed verbatim to the LLM-provider's `run_*` function.
- Cluster `workers`/`handler` reference other named reviewers via `use:`. Workers/handler `tooluse` is inherited from the named reviewer.

### Roles — `wiki/config.yaml`

`review:` umbrella → `roles:`. Each role gets symmetric `batch:`/`holistic:` subsections. `self_fix_rounds` moves to `roles.implementer`. Skip semantics: `rounds: 0` OR `reviewer: null` → skip.

```yaml
roles:
  discussion-review:
    holistic:
      rounds: 2
      reviewer: sonnetmax_tool

  plan-review:
    batch:
      rounds: 3
      reviewer: null
    holistic:
      rounds: 3
      reviewer: g25flash-x3-sonnetmax

  code-review:
    batch:
      rounds: 3
      reviewer: sonnetmax
    holistic:
      rounds: 1
      reviewer: g25flash-x3-sonnetmax
    diff_scope_threshold: 0.25

  implementer:
    self_fix_rounds: 2

llm:
  bulk_timeout: 900
  tool_use_timeout: 900
```

`config.yaml` shrinks to a one-screen summary; reviewer specs live in `reviewers.yaml`.

### Dispatch flow (recap)

1. Caller reads `roles.<role>.<scope>.reviewer` from `config.yaml` → name string (e.g. `sonnetmax_tool`).
2. Dispatch resolves name in `reviewers.yaml` → spec map.
3. If `type: cluster`, dispatch recursively resolves `workers.use` and `handler.use` to fully-resolved single-specs.
4. For each leaf single-spec:
   - Read `tooluse:`. Build prompt accordingly (inline files for bulk; paths for tool-use).
   - Call `_reviewer_single.run(spec, prompt)`, which dispatches to `_llm_<spec.provider>.run_bulk` or `run_tool_use` based on `spec.tooluse`.
5. Cluster aggregates worker outputs, hands to handler, returns final review.

## Scope

**Schema files:**
- New: `wiki/reviewers.yaml`
- Rewrite: `wiki/config.yaml` (live)
- Rewrite: `plugins/mill/templates/wiki-config.yaml` (fresh-setup default)
- New: `plugins/mill/templates/reviewers.yaml` (fresh-setup default)

**New helpers:**
- `_reviewers.py` — load `reviewers.yaml`, resolve names, expand cluster `use:` references. Validates `type ∈ {single, cluster}`, required fields per type.

**Reviewer modules:**
- New: `_reviewer_single.py` (replaces `_reviewer_sonnetmax.py`, `_reviewer_sonnetmax_tool.py`).
- Future: `_reviewer_cluster.py` (deferred to task 13).
- Delete after migration: `_reviewer_sonnetmax.py`, `_reviewer_sonnetmax_tool.py`.

**LLM-provider:**
- Update: `_llm_claude.py` to take `model:`, `effort:` as args (already does most of this).

**Readers (config consumers):**
- `_review_discussion.py`, `_review_plan.py`, `_review_code.py` — read from `roles.<role>.*` instead of `review.<type>.*`. Use `_reviewers.py` to resolve reviewer-by-name.
- `millpy-implement.py`, `millpy-implement-holistic.py` — read `self_fix_rounds` from `roles.implementer.self_fix_rounds`.

**Tests:**
- Update fixtures in `unit_tests/test-review-*.py`, `unit_tests/test-llm-claude.py` to new schema.
- Add `unit_tests/test-reviewers.py` for `_reviewers.py` resolver (single, cluster, missing-name, type-validation, cycle-detection).

**Migration:**
- Live `wiki/config.yaml` rewritten in-place via the task's commits.
- No backwards-compatibility shim — `wiki/` is owned by the operator and migrated atomically.

## Out of scope

- `_reviewer_cluster.py` implementation lives in task 13 (cluster-reviewer). Task 34 only defines the schema for cluster entries.
- Gemini reviewer module = `_reviewer_single.py` covers it once `_llm_gemini.py` exists. No separate module needed (was the original task 31 scope; now reduced to "implement `_llm_gemini.py`").

## Dependencies

- **Blocks:** task 31 (gemini-reviewer) — should target the new schema directly. After task 34 lands, task 31 reduces to "add `_llm_gemini.py` + reviewer registry entries for Gemini variants".
- **Unblocks:** task 13 (cluster-reviewer) — cluster `_reviewer_cluster.py` builds on the resolver from task 34.
