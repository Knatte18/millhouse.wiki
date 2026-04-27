# Discussion: (bug 1) Worktree context-fixes: parent.txt fallback + path resolution

```yaml
task: "(bug 1) Worktree context-fixes: parent.txt fallback + path resolution"
slug: mill-merge-parent-fallback
status: discussing
parent: main
```

## Problem

GitHub issue #24 (consolidated into this wiki task) reported that `mill-merge` and `mill-cleanup` read the parent branch only from `<wiki>/active/<slug>/status.md`. Worktrees created by `mill-worktree create` have no wiki claim — so they have no `status.md` — so the original ask was: *fall back to `<worktree>/.millhouse/parent.txt`*, the single-line file `mill-worktree` writes for that purpose.

In discussion we **rejected** that fix because it entrenches a deeper rot: "parent branch" was being stored in two different places depending on how the worktree was born (status.md for `mill-spawn`, `parent.txt` for `mill-worktree`). Parent branch is a mill workflow concept, not a git fact (git has no first-class "parent" — branches point at commits, commits have parents, and `git config branch.<name>.merge` already means upstream-tracking). It belongs in **one** place: the task's `status.md`.

While re-examining the storage model we also identified that `status.md` is missing two pieces of information needed for the wiki to be self-describing: the actual **branch name** (today derived from `cfg.spawn.branch_prefix + slug`, which fails cross-developer because Alice's prefix differs from Hanf's) and an explicit **slug** row (today implicit in the directory name). Adding these makes `wiki/active/<slug>/` independently sufficient for any reader to identify the branch the task lives on.

The task therefore has two strands: (1) **collapse parent storage** to status.md only — drop `parent.txt` entirely; (2) **enrich status.md** with `slug:` and `branch:` rows so the wiki state stands on its own.

## Scope

**In:**

- `plugins/mill/scripts/mill-worktree.py` — drop the `.millhouse/parent.txt` write at the end of `_cmd_create`; drop the parent-branch capture (`_spawn_core.capture_parent_branch`) call that exists only to feed parent.txt; remove the multi-line TODO comment block (lines ~11–16) referencing mill-merge/mill-cleanup; trim the docstring's parent.txt sentence.
- `plugins/mill/unit_tests/test-mill-worktree.py` — drop the assertion that `parent.txt` is written (the comment header at line 40 and the verification block at lines ~103–114).
- `plugins/mill/templates/status-discussing.md` — add `slug: <SLUG>` and `branch: <BRANCH>` rows to the top fenced-yaml block; add the two tokens to the comment header's `Tokens:` list.
- `plugins/mill/scripts/_status.py` — extend `render_initial` to accept and substitute `slug` and `branch`; add `_status.read_slug(status_path) -> str` (returns `slug:` row, or derives from `status_path.parent.name` when missing — no warning, redundant info); add `_status.read_branch(status_path, *, cfg, slug) -> str` (returns `branch:` row, or derives from `f"{cfg['spawn']['branch_prefix']}/{slug}"` when the prefix is non-empty / falls back to bare `slug` when the prefix is empty — same formula as `mill-spawn.py:152` and `mill-claim.py:210` — emitting a one-line `[_status] warning: deriving branch from cfg.spawn.branch_prefix for slug=<slug>` to stderr each call). Also update the module-level `Public API:` docstring (lines 18–29) to list `read_slug` and `read_branch`.
- `plugins/mill/scripts/_spawn_core.py` — `write_initial_status` gets a `branch:` parameter; pass `slug` (already in scope) and the new `branch` through to `_status.render_initial`.
- `plugins/mill/scripts/mill-spawn.py` — pass `branch_name` into `write_initial_status` (the variable already exists at line 152).
- `plugins/mill/scripts/mill-claim.py` — pass `branch_name` into `write_initial_status` (the variable already exists at line 210).
- `plugins/mill/skills/mill-merge/SKILL.md` — Step 1's `_active.ActiveError → mode='worktree'` (unclaimed-worktree) branch is replaced by an early halt: *"This worktree has no wiki claim — `mill-merge` needs `status.md` to know the parent branch. Run `mill-claim` to convert this worktree to a tracked task, or merge manually."* The `mode='worktree'` label itself remains in use for **claimed**-task worktrees — Step 10's "Worktree mode" subsection and the stale-worktree edge handling are unchanged. Only the unclaimed branch is removed.
- `plugins/mill/scripts/mill-cleanup.py` — update the orphan-worktree report message (line ~120) to mention `mill-worktree remove` as the cleanup avenue.
- **Update every existing `render_initial(...)` and `write_initial_status(...)` caller** to pass the new `slug=` and `branch=` keyword args (required, no defaults). Full list:
  - `plugins/mill/unit_tests/test-status.py` lines 25, 98, 112, 125, 167, 184 — direct `render_initial(...)` calls.
  - `plugins/mill/unit_tests/test-abandon.py` line 26 — direct `_status.render_initial(...)` call.
  - `plugins/mill/unit_tests/test-spawn-core.py` line 372 — `write_initial_status(...)` call.
  - `plugins/mill/integration_tests/test-abandon.py` line 81 — direct `_status.render_initial(...)` call.
  - `plugins/mill/integration_tests/test-inspect.py` line 57 — direct `_status.render_initial(...)` call.
  - `plugins/mill/integration_tests/test-status.py` line 58 — direct `_status.render_initial(...)` call.
  - `plugins/mill/unit_tests/test-mill-spawn.py` — mocked `write_initial_status`; the existing `call_args` slug/parent_branch assertions (lines ~211–219) extend to assert the new `branch` arg.
  - `plugins/mill/unit_tests/test-mill-claim.py` — same shape: extend `call_args` assertions (lines ~230–234) to cover the new `branch` arg.
- `plugins/mill/unit_tests/test-status.py` — also add new cases for `read_slug` (present, missing-falls-back-to-path), `read_branch` (present, missing-derives-from-cfg-and-warns), and `render_initial` (renders new fields).

**Manual step (not code):**

- Edit `<wiki>/active/mill-merge-parent-fallback/status.md` (this very task) to add `slug: mill-merge-parent-fallback` and `branch: hanf/mill-merge-parent-fallback` rows to the top yaml block. Done by hand at end-of-task before merge so the read-with-fallback warning never fires for this task.

**Out:**

- Cross-developer `mill-resume` fix (the change here *enables* it by storing branch authoritatively, but actually rewriting `mill-resume` Phase 4 to read status.md instead of deriving from `cfg.branch_prefix` is a separate task).
- Active discovery in `mill-cleanup` of orphan worktrees (auto-detecting "this branch is fully merged into parent, drop the worktree"): no `parent.txt` to read; no signal of "done" exists for unclaimed worktrees; YAGNI.
- A `--parent <branch>` flag on `mill-merge` to override the missing-claim halt: YAGNI; user merging an unclaimed worktree is going off the standard path anyway and can run plain git.
- Automated migration script for in-flight `status.md` files. Read-with-fallback handles them at runtime; manual back-fill for the one in-flight task that mints itself out of this work (this very task) is sufficient.
- Retiring `active.slug.md`: explicitly kept (per discussion) as the per-worktree claim marker that `mill-start` reads on entry.
- Touching `_parent_branch.resolve` or `test-parent-branch.py`: the helper still reads status.md's `parent:` row (unchanged); the no-fallback "halt with ParentBranchError" semantics remain correct for the in-place / worktree-with-claim paths.
- Adding `parent.txt` to `mill-spawn` or `mill-claim` (the original GH-issue framing was the inverse direction — drop, not add).

## Decisions

### parent-storage-collapse

- **Decision:** Drop `.millhouse/parent.txt` entirely. Parent branch lives only in `status.md`'s `parent:` row.
- **Rationale:** Parent branch is a mill workflow concept (where to merge back to), not a git fact. status.md is the canonical mill-side workflow record. Two storage shapes for the same concept — gated on which factory function created the worktree — is conceptual rot the user wants to remove rather than entrench.
- **Rejected:** (a) The original GH #24 framing — add a parent.txt fallback to mill-merge/mill-cleanup. Keeps the redundancy. (b) Move parent into git config (`git config branch.<name>.mill-parent`) — per-clone, not pushed, no portability win over parent.txt. (c) Commit a `parent.txt` to the task branch — guaranteed merge-conflict file (every branch has different content) plus pollutes every PR. (d) Use git refs/notes — not pushed by default, exotic, attached to commits not branches.

### no-claim-halt

- **Decision:** When `mill-merge` runs in a worktree that has no `active.slug.md`, halt early in Step 1 with: *"This worktree has no wiki claim — `mill-merge` needs `status.md` to know the parent branch. Run `mill-claim` to convert this worktree to a tracked task, or merge manually."* Remove only the `_active.ActiveError → mode='worktree'` (unclaimed) branch; the `mode='worktree'` label itself stays — it remains the correct label for claimed-task worktrees in Step 10 and in the stale-worktree edge.
- **Rationale:** Without parent.txt, the no-claim path has nothing to fall back to. Unclaimed worktrees are intentionally local-by-design (no Home.md row, no wiki commit, no portability). If the user wants the standard merge flow, they should claim the task first; otherwise plain git is one command away.
- **Rejected:** Keep `mode='worktree'` and prompt the user interactively for the parent branch — re-introduces an ad-hoc input path that exists nowhere else; halt is simpler and steers the user into the canonical workflow.

### status-md-self-describing

- **Decision:** `status.md` gains `slug:` and `branch:` rows in its top fenced-yaml block. `mill-spawn` and `mill-claim` populate them at write time via `_status.render_initial`.
- **Rationale:** Wiki state must be self-describing — anyone reading `wiki/active/<slug>/` should be able to identify the branch without inferring from `cfg.spawn.branch_prefix + slug` (which is per-developer config and silently fails cross-developer). Slug is implicit in the path today; making it explicit is honest documentation and costs nothing.
- **Rejected:** (a) Add the fields to `active.slug.md` only — that file is gitignored so the cross-developer bug remains. (b) Retire `active.slug.md` and merge it into status.md — explicitly kept (different concern: per-worktree claim presence vs wiki-side public state).

### read-with-fallback-no-migration

- **Decision:** `_status.read_branch` falls back to `f"{cfg['spawn']['branch_prefix']}/{slug}"` (or bare `slug` when the prefix is empty) when `branch:` is absent and emits a one-line stderr warning each call. `_status.read_slug` falls back to `status_path.parent.name` when `slug:` is absent (silent — fully redundant). No automated migration script.
- **Rationale:** This in-flight task's status.md (and any others on the cluster) predates the new fields. Read-with-fallback keeps everything working without a hard cutover. Manual back-fill of *this* status.md before merge is the only fix-up needed; future tasks get the fields automatically via `mill-spawn` / `mill-claim`.
- **Rejected:** (a) Hard cutover (error on missing `branch:`) — forces every in-flight task to abandon-and-respawn. (b) One-shot migration script that walks `wiki/active/*/status.md` and back-fills — overkill for the one or two tasks affected; adds a script that becomes dead weight.

### cleanup-keeps-orphan-report

- **Decision:** `mill-cleanup` continues reporting unclaimed worktrees as `"orphan worktree"`; only the message text gets updated to mention `mill-worktree remove` as the cleanup avenue.
- **Rationale:** Without `parent.txt`, mill-cleanup has no signal of which parent an unclaimed worktree was forked from, hence no way to ask "is this branch fully merged?" Auto-detecting "done" for unclaimed worktrees would require either a manual flag or git heuristics — both YAGNI.
- **Rejected:** Active discovery + auto-drop (no "done" signal); active discovery + report-only (current message is good enough; just needs the action hint).

### no-defensive-validation

- **Decision:** Read accessors handle exactly two shapes: the file is present with the field, or the file is present without the field (fallback). No "what if the field is empty / multi-line / contains a newline / has weird quoting" branches. `render_initial`'s rendering is the only writer; if it produces invalid output, fix it there.
- **Rationale:** Documented project principle (CLAUDE.md "Don't add error handling … for scenarios that can't happen") plus the user's explicit reinforcement during discussion: *"Det skal da ikke være noen 'malformed' i den. Ting skal fikse. Vi trenger ikke å ha metoder som skal fikse at ANDRE metoder har fucket up."*
- **Rejected:** Strip-whitespace + first-non-empty-line salvage logic for `branch:` row (would only mask writer bugs).

## Technical context

**`_status.py` patterns to follow:**
- Yaml-block manipulation: existing `update_field` and `append_phase` show the fenced-block parsing pattern (`_split_fences`, regex-based row substitution, full-file rewrite). The new `read_slug` / `read_branch` accessors should follow the same approach as the existing `read_parent_branch` (use `read_full` to get the parsed top-yaml block as a dict, look up the key, return string or `None`).
- `render_initial` already raises `KeyError` on unresolved `<TOKEN>` placeholders — the new `<SLUG>` / `<BRANCH>` tokens get the same treatment automatically.

**Current `_status.render_initial` signature** (lines 67–116):
```python
def render_initial(task_title, task_description, timestamp, parent_branch) -> str
```
Becomes:
```python
def render_initial(task_title, task_description, timestamp, parent_branch, slug, branch) -> str
```
Both new params are required (no `None` defaults — callers always know them). The token map gets `"SLUG": slug` and `"BRANCH": branch`.

**Current template** at `plugins/mill/templates/status-discussing.md`:
```yaml
phase: discussing
task: <TASK_TITLE>
task_description: |
  <TASK_DESCRIPTION>
parent: <PARENT_BRANCH>
```
Becomes (order: phase, slug, branch, parent kept together for readability; task block last):
```yaml
phase: discussing
slug: <SLUG>
branch: <BRANCH>
parent: <PARENT_BRANCH>
task: <TASK_TITLE>
task_description: |
  <TASK_DESCRIPTION>
```
Comment header's `Tokens:` line gets `<SLUG>`, `<BRANCH>` appended.

**`_spawn_core.write_initial_status`** (lines 670–709):
- Add `branch: str` parameter (slug already accepted).
- Pass both into `_status.render_initial`.
- Update the docstring's Args block.

**`mill-spawn.py`** (line ~225, the `write_initial_status` call): pass `branch_name` (already computed at line 152).

**`mill-claim.py`** (lines ~286–292, the `write_initial_status` call): pass `branch_name` (already computed at line 210).

**`mill-worktree.py`** changes:
- Drop the multi-line TODO block (lines 11–16 in the docstring).
- Drop the `parent.txt` sentence in the docstring's first paragraph (lines 4–9).
- Drop `parent_branch = _spawn_core.capture_parent_branch(git_root)` (line 80).
- Drop step 9 from the docstring's numbered list (line 67) and the trailing parent.txt write block (lines 162–165).
- The `_spawn_core` import becomes unused at module level once the parent-branch capture is gone (it's also used for `WORKTREE_COLOR_NAME_TO_HEX, pick_worktree_color` — those stay).

**`mill-merge/SKILL.md`** Step 1: the `_active.ActiveError → mode='worktree'` branch (in the paragraph starting "Try to call `active_data = _active.read_all(...)`...") becomes an early halt with the no-claim message. The subsequent main-worktree halt for `active_data is None` is obsoleted (the early halt covers it). The `mode='worktree'` label itself **stays** — it remains the right label for claimed-task worktrees that aren't in-place; Step 10's "Worktree mode" subsection and the stale-worktree edge handling are unchanged. After the change, every reachable mill-merge invocation has `active_data` set: it's either `mode='inplace'` or `mode='worktree'` (claimed) — the unclaimed branch is gone.

**`mill-cleanup.py`** orphan-worktree message at line 120:
```python
to_report.append(
    f"orphan worktree: {w['path']} (no matching active/<slug>/ dir)"
)
```
Becomes:
```python
to_report.append(
    f"orphan worktree: {w['path']} (no matching active/<slug>/ dir; "
    f"run 'mill-worktree remove {w['path']}' to clean up)"
)
```

**Test patterns** (see `unit_tests/test-status.py`, `unit_tests/test-cleanup.py`):
- `tempfile.TemporaryDirectory` for fixtures, `Path(tmp)` everywhere.
- One `def main() -> int:` per file with a try/except wrapping all assertions; print `PASS:` / `FAIL:` lines; return 0/1.
- `sys.path.insert(0, str(HUB / "plugins" / "mill" / "scripts"))` boilerplate at the top.

**Existing tests that should keep passing without changes:**
- `test-parent-branch.py` — `_parent_branch.resolve` is unchanged (still status.md only).
- `test-cleanup.py`'s `read_parent_branch` cases — `_status.read_parent_branch` is unchanged.

## Constraints

From CLAUDE.md and project memory:

- **No defensive code against own writers.** Read accessors handle (file-present-with-field) and (file-present-without-field-falls-back). They do **not** handle malformed fields, empty values, multi-line values, or quoting weirdness. If `render_initial` produces invalid output, fix the renderer.
- **Don't add error handling for scenarios that can't happen.** No `try`/`except` around `_status.render_initial`'s output. No "validate the branch exists in git" logic in `read_branch` — that's downstream's problem.
- **Don't design for hypothetical requirements.** No `--parent` flag on `mill-merge`. No migration script. No active worktree discovery in `mill-cleanup`.
- **Comment discipline.** No "added for the parent.txt fix" comments. No what-comments on the new `slug:` / `branch:` template rows; the names are self-describing.
- **All path resolution via `_paths.py`** — the new code reads paths from existing helpers (`_paths.resolve_wiki_path`, etc.) where applicable; no new private path resolvers.
- **Plugin scripts use `${CLAUDE_PLUGIN_ROOT}`** — n/a here (no new SKILL.md cross-references; the changes are to existing skills/scripts).

No `CONSTRAINTS.md` file at the hub root.

## Testing

**TDD candidates (write the test first, then the implementation):**

- `_status.read_slug(status_path)` — present in yaml block returns the value; absent returns `status_path.parent.name`; no warning either way.
- `_status.read_branch(status_path, *, cfg, slug)` — present returns the value; absent returns `cfg["spawn"]["branch_prefix"] + "/" + slug` (or just `slug` when prefix is empty), AND emits a stderr warning containing `slug=<slug>`. Capture stderr via `contextlib.redirect_stderr(io.StringIO())` to assert the warning is present.
- `_status.render_initial(...)` — returns text containing `slug: <slug>` and `branch: <branch>` rows in the rendered yaml block. Negative path: a missing `<SLUG>` token in the template still raises `KeyError` (existing behavior).

**Existing tests to update:**

- `unit_tests/test-mill-worktree.py` — delete the parent.txt write check (lines ~103–114, plus the comment at line 40). The remaining assertions (worktree created, branch checked out, `.vscode/settings.json` written) stay.
- All callers of `render_initial(...)` and `write_initial_status(...)` enumerated in Scope above — the change is mechanical (add `slug=<slug>, branch=<branch>` keyword args) but every one must pass for the test suite to be green. `integration_tests/` files are updated alongside `unit_tests/` since both invoke the same helper signatures.
- `unit_tests/test-mill-spawn.py` and `unit_tests/test-mill-claim.py` — their existing `call_args` slug + parent_branch assertions get a parallel `branch` assertion. No new test methods needed; the existing happy-path tests already cover the call-site shape.

**Unchanged but should keep passing:**

- `test-parent-branch.py` — `_parent_branch.resolve` semantics are unchanged.
- `test-cleanup.py`'s `read_parent_branch` cases (`_status.read_parent_branch` still reads only status.md `parent:`).
- Any `mill-spawn` / `mill-claim` integration-shaped tests under `unit_tests/` should continue to pass after the `write_initial_status` signature gains its new param (callers in tests will need the new arg too — find via grep on `write_initial_status(`).

**Out of scope:**

- Integration tests with real `git` / real `claude` (per the project's `unit_tests/` discipline of in-memory + tempfile only; `integration_tests/` is local-dev land).
- End-to-end mill-worktree-create → mill-merge regression (the unit tests cover the helper logic; the skill prose change is reviewable on its own).

## Q&A log

- **Q:** Should the fix follow GH #24's literal ask — fall back to `parent.txt`? **A:** No. Storing parent in two places gates it on factory function; user wants to remove the rot, not entrench it. Drop `parent.txt`; status.md is the only source.
- **Q:** Could git itself encode parent (config / refs / notes / merge-base heuristic)? **A:** No clean answer — git has no first-class "parent branch" concept; every workflow that wants one stores it externally. status.md (already committed via wiki) is the right home for mill's purposes.
- **Q:** Should `parent.txt` be moved to a git-tracked path? **A:** No. Committing it per-branch would make it a guaranteed merge-conflict file; main-branch sentinel handling is awkward; squash-merging would bring it back into main's history.
- **Q:** What does "+ path resolution" in the task title mean? **A:** Category umbrella; the concrete bug is parent-handling. Discussion expanded scope to add `slug:` / `branch:` to status.md for wiki self-describability — the closest thing to a "path resolution" sub-bug.
- **Q:** Should `active.slug.md` be retired in favour of status.md carrying its fields? **A:** No — kept as the per-worktree claim presence marker that `mill-start` reads on entry. Different concern from wiki-side public state.
- **Q:** Should `mill-merge` accept a `--parent` flag for unclaimed worktrees? **A:** No, YAGNI — user going off-script can use plain git.
- **Q:** Should `mill-cleanup` actively discover and clean up unclaimed worktrees? **A:** No — without `parent.txt` there's no "done" signal to test against; user runs `mill-worktree remove` themselves.
- **Q:** Migration approach for in-flight `status.md` files lacking the new fields? **A:** Read-with-fallback at runtime + a one-line stderr warning. The one in-flight task affected (this one) is back-filled manually before merge. No automated migration script.
