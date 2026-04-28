# Batch: manifest-and-bulk-expansion

```yaml
task: 7 — par-B — Bug-rydding i review-subsystem
batch: manifest-and-bulk-expansion
cards: 6
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [reviewer-interface-session-id]
```

## Batch Scope

Add a `## Files included` manifest at the top of every bulked artefact section so the reviewer has an explicit, scannable inventory of files in the prompt before consulting any individual delimiter. Expand the bulking surface to include cross-batch dependency files that already exist on disk (`creates_union ∩ disk_set`) so reviewers can verify cross-batch contracts. Strengthen the four reviewer-prompt templates' source-grounding rule to direct the reviewer to consult the manifest before emitting NEED_CONTEXT. These changes prevent most NEED_CONTEXT hallucinations (#5, #7) at the prompt layer; batch 05 adds the resume-fallback safety net for residual cases.

This batch does NOT change the resume-retry logic — it ONLY changes what the reviewer sees in the prompt. After this batch the next reviewer call (live or stub) carries a richer artefact section; mill-go and the test harness do not need to know.

## Cards

### Card 14: add `build_manifest_section` helper

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_common.py`
- **Creates:** none
- **Requirements:** Add a new public helper `build_manifest_section(file_paths: list[Path]) -> str` to `_review_common.py`. Implementation:

  ```python
  def build_manifest_section(file_paths: list[Path]) -> str:
      """Return a `## Files included` markdown block listing every bulked file.

      Output shape (no trailing newline):

          ## Files included (N=<count>)

          - <path-1>
          - <path-2>
          ...

      The manifest is the FIRST thing the reviewer reads inside the
      artefact section. Its job is to remove the long-context
      haystack effect: the reviewer scans this list, then can answer
      "is file X provided?" in O(1) instead of scanning a 200k-char
      bulk for the matching `--- FILE: X ---` delimiter.
      """
  ```

  Body:
  - Use absolute paths (`p` as-is — caller has already resolved). Render each as `f"- {p}"`.
  - Empty input → return `"## Files included (N=0)\n\n(no files)"` (still emit the heading so the reviewer knows the section was intentional).
  - Non-empty: heading line + blank line + bullet list, joined with `"\n"`. No trailing newline (callers concatenate with `\n\n`).

  Place the function next to `bulk_files` in the file (group bulk-related helpers). Add it to the module-level public-API docstring.
- **Commit:** `feat(review-common): build_manifest_section helper for prompt manifests`

### Card 15: prepend manifest + expand bulking in `_review_plan`

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_plan.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_plan.py`
- **Creates:** none
- **Requirements:** Two changes inside `_review_plan.py`:

  Part A — `_review_one_batch` (per-batch worker, currently lines 109–171):
  1. Add `build_manifest_section` to the imports from `_review_common`.
  2. After `reads = resolve_ref_paths(...)` (now using the new kwargs from batch 02): compute the set of cross-batch ancestor-creates files that ALREADY exist on disk:
     ```python
     ancestors_on_disk = [
         project_root / (root or "") / raw
         for raw in creates_union
         if (project_root / (root or "") / raw).exists()
         and (project_root / (root or "") / raw) not in {overview_path, batch_path, *reads}
     ]
     ```
     The `not in {...}` guard prevents double-bulking files already in the per-batch list.
  3. Construct the artefact section. For tool-use mode (mode == "tool-use"): include the manifest as the very first block, then the existing structured prose. For bulk mode: include the manifest as the first block, then `bulk_files([overview_path, batch_path, *reads, *ancestors_on_disk])` as the bulk content. Both modes use the same manifest helper.

     Concretely:
     ```python
     all_bulked = [overview_path, batch_path, *reads, *ancestors_on_disk]
     manifest = build_manifest_section(all_bulked)

     if batch_reviewer.MODE == "tool-use":
         read_list = "\n".join(f"- {p}" for p in [*reads, *ancestors_on_disk]) or "(none)"
         artefact_section = (
             f"{manifest}\n\n"
             f"## Plan files to review\n"
             f"- Overview: `{overview_path}`\n"
             f"- Batch:    `{batch_path}`\n\n"
             f"Read both files above. Then read the source files listed under "
             f"`Reads:` / `Modifies:` / `Creates:` in the batch + cross-batch creates "
             f"that exist on disk:\n{read_list}"
         )
     else:
         bulked = bulk_files(all_bulked)
         artefact_section = (
             f"{manifest}\n\n"
             f"## Plan content (overview + batch + Reads/Modifies/Creates files + cross-batch ancestor creates)\n"
             f"{bulked}"
         )
     ```

  Part B — holistic block in `run()` (currently lines 264–325):
  1. Compute `all_creates_on_disk` similarly: ancestor-creates already on disk that aren't already in `all_reads` or in `[overview_path, *batch_files]`.
  2. Prepend the manifest to the artefact section using `build_manifest_section([overview_path, *batch_files, *all_reads, *all_creates_on_disk])`.
  3. The bulk content for the bulk-mode case becomes `bulk_files([overview_path, *batch_files, *all_reads, *all_creates_on_disk])`.

  Notes:
  - `creates_union` is computed in `run()` (from batch 02) — the parameter must be passed into `_review_one_batch` (already done in batch 02). Verify the closure captures it.
  - `project_root / root / raw` resolution inside the `ancestors_on_disk` comprehension must mirror `resolve_ref_paths`'s standard-resolution branch — wiki-prefixed Creates entries (rare but possible) take the wiki-resolution branch instead. The simplest approach: factor the resolve-only-don't-fail logic out, OR call `resolve_ref_paths` with creates_union pre-populated so it returns just the on-disk subset. Pick whichever reads cleanest; the goal is to avoid duplicating the wiki-vs-project resolution logic.

  **Recommended:** add a new helper `_review_common.resolve_existing_paths(raw_paths, project_root, root, *, wiki_root) -> list[Path]` that resolves and returns ONLY paths that exist on disk (silently dropping anything that doesn't). Call this from both `_review_plan` and `_review_code` for the cross-batch-ancestors-on-disk computation. This avoids duplicating the wiki/standard branching.
- **Commit:** `feat(review-plan): manifest section + cross-batch creates_union bulk expansion`

### Card 16: add `resolve_existing_paths` helper used by Card 15 and Card 17

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_common.py`
- **Creates:** none
- **Requirements:** Add `resolve_existing_paths(raw_paths, project_root, root, *, wiki_root) -> list[Path]` to `_review_common.py`. Implementation:

  ```python
  def resolve_existing_paths(
      raw_paths: list[str],
      project_root: Path,
      root: str | None,
      *,
      wiki_root: Path | None = None,
  ) -> list[Path]:
      """Resolve raw paths and return only those that already exist on disk.

      Mirrors resolve_ref_paths's resolution logic (wiki/ prefix routes
      through wiki_root; otherwise project_root + root). Unlike
      resolve_ref_paths, missing paths are silently dropped — no warning,
      no error, no creates_union check. Used to expand the bulk with
      cross-batch ancestor creates that already exist; missing creates
      are not an error here, they just aren't included.
      """
  ```

  Body: same defensive None+lower-case-none filter as `resolve_ref_paths`; same wiki-prefix routing; for each candidate, if `candidate.exists()` append it, else skip silently. Return the list.

  Add to the module-level public-API docstring. Place after `resolve_ref_paths`.

  This helper is the safe alternative for the bulk-expansion case where missing files are expected (a sibling batch's Creates: that hasn't been implemented yet → file legitimately missing → just don't bulk it).
- **Commit:** `feat(review-common): resolve_existing_paths helper (silent drop, no creates_union)`

### Card 17: prepend manifest + expand bulking in `_review_code`

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/scripts/_review_code.py`
  - `plugins/mill/scripts/_review_plan.py`
- **Modifies:**
  - `plugins/mill/scripts/_review_code.py`
- **Creates:** none
- **Requirements:** Mirror Card 15's changes in `_review_code._build_artefact_section` (currently lines 93–119) and `_review_code.run`.

  1. Add `build_manifest_section`, `resolve_existing_paths` to the imports from `_review_common`.
  2. In `_review_code.run`: after `referenced = resolve_ref_paths(...)` and the dedup pass that builds `source_files`, compute `ancestors_on_disk = resolve_existing_paths([raw for raw in creates_union if raw not in all_raw_refs], project_root, root, wiki_root=wiki_root)`. Filter out anything already in `source_files`.
  3. Pass `ancestors_on_disk` into `_build_artefact_section` as a new positional argument. Update the function signature accordingly.
  4. Inside `_build_artefact_section`:
     ```python
     all_bulked = [overview_path, *batch_files, *source_files, *ancestors_on_disk]
     manifest = build_manifest_section(all_bulked)

     if reviewer_mode == "tool-use":
         batch_list = "\n".join(f"  - `{p}`" for p in batch_files) or "  (none)"
         read_list = "\n".join(f"- `{p}`" for p in [*source_files, *ancestors_on_disk]) or "(none)"
         return (
             f"{manifest}\n\n"
             f"## Plan + source files to review\n"
             f"- Overview: `{overview_path}`\n"
             f"- Batch file(s):\n{batch_list}\n\n"
             f"Read the overview and every batch file above. Then read every "
             f"source file listed below for full context (includes cross-batch "
             f"ancestor creates already on disk):\n{read_list}"
         )

     bulked = bulk_files(all_bulked)
     return (
         f"{manifest}\n\n"
         f"## Plan + source content (overview + batch files + referenced source + ancestor creates)\n"
         f"{bulked}"
     )
     ```
  5. The `extra_files` (NEED_CONTEXT re-fire path from batch 05) are appended to `source_files` as today; that logic does not change in this batch.
- **Commit:** `feat(review-code): manifest section + cross-batch creates_union bulk expansion`

### Card 18: strengthen four reviewer-prompt templates' source-grounding rule

- **Reads:**
  - `plugins/mill/templates/review-plan-batch.md`
  - `plugins/mill/templates/review-plan-holistic.md`
  - `plugins/mill/templates/review-code-batch.md`
  - `plugins/mill/templates/review-code-holistic.md`
- **Modifies:**
  - `plugins/mill/templates/review-plan-batch.md`
  - `plugins/mill/templates/review-plan-holistic.md`
  - `plugins/mill/templates/review-code-batch.md`
  - `plugins/mill/templates/review-code-holistic.md`
- **Creates:** none
- **Requirements:** Replace the existing `## Source-grounding rule` paragraph in all four templates with a strengthened version that explicitly references the manifest. Concrete replacement (apply identically to all four):

  Old text (varies per file but always near a `## Source-grounding rule` heading):
  > **Never guess.** If you cannot verify a claim without reading a source file that was not provided above, emit `verdict: NEED_CONTEXT` and list the missing files under `## Missing context`. The orchestrator will re-fire the review with those files added. Fabricating file contents — or inferring them from filename / position alone — is a worse failure than halting honestly.

  New text:
  > **Never guess.** A `## Files included` manifest at the top of the artefact section above lists every file delivered to you in this prompt. Before emitting `verdict: NEED_CONTEXT`, scan the manifest and confirm the file you claim is missing is genuinely absent from the list. If a file IS in the manifest but you cannot find its content via the `--- FILE: <path> ---` delimiter, that is a long-context recall failure on your side — re-scan; do not emit NEED_CONTEXT for files in the manifest. Only emit `verdict: NEED_CONTEXT` for paths that are NOT in the manifest, and explain under `## Missing context` why each path is needed (one line per path). The orchestrator will re-fire the review with those files added. Fabricating file contents — or inferring them from filename / position alone — is a worse failure than halting honestly.

  All four templates get the same paragraph. Surrounding sections (`## Constraints`, `## Criteria`, `## Output format`, etc.) stay unchanged.

  Verify the rendered prompts (in subsequent batch tests) include the new wording — but no test changes are needed in this card; the templates are pure prose.
- **Commit:** `docs(review-templates): direct reviewer to consult manifest before NEED_CONTEXT`

### Card 19: unit test `build_manifest_section` and `resolve_existing_paths`

- **Reads:**
  - `plugins/mill/scripts/_review_common.py`
  - `plugins/mill/unit_tests/test-review-common.py`
- **Modifies:**
  - `plugins/mill/unit_tests/test-review-common.py`
- **Creates:** none
- **Requirements:** Add unit tests in `test-review-common.py` after the `compute_creates_union` block from batch 02.

  Update the import block to add `build_manifest_section` and `resolve_existing_paths`.

  Tests for `build_manifest_section`:
  - Empty input → output is `## Files included (N=0)\n\n(no files)`.
  - Three-path input → output starts with `## Files included (N=3)`, followed by blank line, then three `- <path>` bullets in order.
  - Output has no trailing newline (so callers can `f"{manifest}\n\n"` cleanly).

  Tests for `resolve_existing_paths`:
  - Path on disk → returned.
  - Path NOT on disk → silently dropped (no error, not in result).
  - Wiki-prefixed path that exists under wiki_root → returned.
  - Wiki-prefixed path missing → silently dropped (no `wiki_root provided` error — this helper is for non-fatal expansion).
  - `None` and `"none"` (any case) tokens silently dropped.
  - Mixed: `[<exists>, <missing>, "none", None, <wiki-exists>]` → returns `[<exists>, <wiki-exists>]`.

  Each assertion gets a `print(f"PASS: ...")` line.
- **Commit:** `test(review-common): build_manifest_section + resolve_existing_paths`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py` covers the new helpers via the unit tests added in Card 19. The template changes are markdown — no compile errors possible — and any change is exercised the next time a reviewer fires (which the integration tests in batch 06 will catch).

After this batch:
- Every bulked prompt opens with a `## Files included (N=X)` manifest.
- Both per-batch and holistic prompts include cross-batch ancestor `Creates:` files that already exist on disk.
- The reviewer-prompt templates explicitly direct the reviewer to consult the manifest before emitting NEED_CONTEXT.
- Unit tests pin manifest formatting and `resolve_existing_paths` semantics.
