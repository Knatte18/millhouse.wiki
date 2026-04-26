# Batch: v1-entrypoints

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: v1-entrypoints
cards: 5
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [helper-modules]
```

## Batch Scope

Ports five v1 user-callable entrypoints into v2's flat `plugins/mill/scripts/` layout. Reference source at `C:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\` — port the logic from each `<name>.py`, NOT the `millpy/core/` infrastructure (v2 already has equivalents in flat helpers `_subprocess_util`, `_paths`, `_vscode`, `_active`).

Each entrypoint is independent of the others. Cards 21-25 may be implemented in any order within the batch (no inter-card deps inside this batch). The batch as a whole depends on Batch 02 because `mill-color` consumes the new `_vscode.write_settings` keyword form.

External interface: each `mill-<name>.py` exposes a `main(argv: list[str] | None = None) -> int` and a `if __name__ == "__main__": sys.exit(main())` block — the standard v2 entrypoint shape, matching `mill-spawn.py` / `mill-list.py`.

Batch-local decisions:

- v1 used Windows-specific path quirks (e.g. `os.environ['LOCALAPPDATA']` for VS Code). Port verbatim — Windows-first per project conventions.
- v1's `_bootstrap` import (`from . import _bootstrap`) handled the `millpy` package PYTHONPATH. v2 is flat; drop the `_bootstrap` import.
- v1's `millpy.core.junction.create` becomes v2's `_junction.create`. Same for git_ops → `_subprocess_util.run`.
- Color-name → hex mapping for `mill-color`: lift the table from v1's `spawn_task.WORKTREE_COLOR_NAME_TO_HEX`; ALSO add a constant in `mill-spawn.py` for the same mapping so the two entrypoints stay aligned (DRY: define once in `_spawn_core.py` and import from there).
- `mill-worktree` is the generic "create worktree without claiming wiki" companion to `mill-spawn`. It does NOT touch the wiki, does NOT write `active.slug.md`, does NOT write `status.md`. It DOES write the per-worktree `.millhouse/` set up (junctions + VS Code colour + window title). Use case (per discussion Q&A): the user wants a fresh worktree on an arbitrary branch with proper parent-branch tracking but no wiki claim.

## Cards

### Card 21: `mill-color.py` — set worktree title-bar colour

- **Reads:** `c:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\set_worktree_color.py` (full — port reference), `plugins/mill/scripts/_vscode.py` (Card 7's signature), `plugins/mill/scripts/_paths.py` (Card 16's `resolve_short_name`), `plugins/mill/scripts/_spawn_core.py` (for `_WORKTREE_COLOR_PALETTE`-style mapping; see decision above), `plugins/mill/scripts/mill-spawn.py:55-65` (the existing palette).
- **Modifies:** `plugins/mill/scripts/_spawn_core.py` (add the color-name → hex mapping if not already present from Cards 8 / 17).
- **Creates:** `plugins/mill/scripts/mill-color.py`, `plugins/mill/unit_tests/test-mill-color.py`.
- **Requirements:**
  1. Add `_spawn_core.WORKTREE_COLOR_NAME_TO_HEX` (only if not yet defined):

     ```python
     WORKTREE_COLOR_NAME_TO_HEX = {
         "green":  "#2d7d46",  # hub-only — but allow override via mill-color
         "purple": "#7d2d6b",
         "blue":   "#2d4f7d",
         "yellow": "#7d5c2d",
         "red":    "#6b2d2d",
         "cyan":   "#2d6b6b",
         "indigo": "#4a2d7d",
         "orange": "#7d462d",
     }
     ```

     Update `mill-spawn.py:55-65` to import this from `_spawn_core` instead of duplicating.
  2. New `mill-color.py`:
     - argparse: positional `color_name` (one of the keys above).
     - Resolve `git_root` via `_paths.resolve_git_root`.
     - Resolve cwd's `.vscode/settings.json` path: `git_root / ".vscode" / "settings.json"`.
     - Read existing settings.json to preserve the current `window.title` (don't clobber the title; only flip the colour). If absent, derive title from `_paths.resolve_short_name` + slug-from-active-marker.
     - Call `_vscode.write_settings(color_hex=hex_value, target=settings_path, window_title=existing_title)`.
     - Print the new colour name + hex.
  3. Tests in `test-mill-color.py`:
     - Mock `_vscode.write_settings`; run `main(["purple"])` against a tempdir git repo with an existing `.vscode/settings.json`; assert `write_settings` called with `color_hex="#7d2d6b"` and the existing window_title preserved.
     - `main(["nonsense"])` exits non-zero with a clear message.
     - `main([])` (no args) exits non-zero with a usage message.
- **Commit:** `feat(mill-color): port v1 entrypoint to v2 flat layout`

### Card 22: `mill-terminal.py` — open Claude in worktree

- **Reads:** `c:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\open_terminal.py` (full), `plugins/mill/scripts/_subprocess_util.py`, `plugins/mill/scripts/_paths.py`, the v1 `entrypoints/worktree.py` for context on how children are discovered.
- **Modifies:** none.
- **Creates:** `plugins/mill/scripts/mill-terminal.py`, `plugins/mill/unit_tests/test-mill-terminal.py`.
- **Requirements:**
  1. The v1 entrypoint scans `.millhouse/children/` for active worktrees and presents a picker. v2 has no `.millhouse/children/` concept — instead, scan `<container>/worktrees/*/` (or the configured worktrees-dir) for directories whose `.millhouse/active.slug.md` exists.
  2. Discovery flow:
     - Resolve container's worktrees-dir (use the same logic as `_resolve_worktrees_dir` from mill-spawn — promote it into `_spawn_core` if not already there, OR replicate inline with a `# TODO(dedupe)` comment).
     - For each subdirectory under worktrees-dir, read `.millhouse/active.slug.md` if present; collect `(path, slug, task_title)` tuples.
     - Present a numbered list (per Shared Decision "numbered text lists"): `1) <slug> — <task_title>` per entry.
     - User picks a number; abort on invalid.
  3. Launch: `subprocess.run([shutil.which("claude") or "claude", "--name", slug], cwd=picked_path)`. The exact argv matches v1's `_build_launch_argv`. Forward stdin/stdout/stderr (`subprocess.run` defaults are fine).
  4. Tests: mock `subprocess.run`; create a tempdir with two fake worktrees containing `.millhouse/active.slug.md`; mock `input` to return `"1"`; assert subprocess.run called with the picker's first entry's path.
- **Commit:** `feat(mill-terminal): port v1 entrypoint — Claude launcher across worktrees`

### Card 23: `mill-vscode.py` — open VS Code in worktree

- **Reads:** `c:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\open_vscode.py` (full), `plugins/mill/scripts/_subprocess_util.py`, `plugins/mill/scripts/_paths.py`.
- **Modifies:** none.
- **Creates:** `plugins/mill/scripts/mill-vscode.py`, `plugins/mill/unit_tests/test-mill-vscode.py`.
- **Requirements:**
  1. Same discovery flow as Card 22 (factor into `_spawn_core.discover_active_worktrees(worktrees_dir) -> list[tuple[Path, str, str]]` if both `mill-terminal` and `mill-vscode` need it — recommend doing this in Card 22 first, then Card 23 imports it).
  2. Launch: same argv-build logic as v1 — `code.cmd` / `code` / fallback `LOCALAPPDATA` path.
  3. CLI args via argparse: `--slug <slug>` to skip the picker; `--list` to print candidates without launching.
  4. Tests: mock `subprocess.run`; mock filesystem to look like two worktrees; assert `code` invocation receives the worktree path as its sole positional arg.
- **Commit:** `feat(mill-vscode): port v1 entrypoint — VS Code launcher across worktrees`

### Card 24: `mill-worktree.py` — generic worktree create (no wiki claim)

- **Reads:** `c:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\worktree.py` (full), `plugins/mill/scripts/mill-spawn.py` (to mirror its non-wiki bits — worktree creation, junction set, VS Code colour, copy `.millhouse/`), `plugins/mill/scripts/_worktree.py`, `plugins/mill/scripts/_junction.py`, `plugins/mill/scripts/_vscode.py`, `plugins/mill/scripts/_spawn_core.py` (Card 21's color mapping).
- **Modifies:** none.
- **Creates:** `plugins/mill/scripts/mill-worktree.py`, `plugins/mill/unit_tests/test-mill-worktree.py`.
- **Requirements:**
  1. Subcommands via argparse subparsers:
     - `create --branch <name> [--dir-name <name>] [--color <name>] [--dry-run]` — create a new worktree on `<branch>` (creates the branch if absent). Worktree path: `<worktrees_dir>/<dir-name or branch>`. NO wiki claim, NO `active.slug.md`. DOES copy `.millhouse/` (minus per-task junctions), recreate hub-scope junctions, write `.vscode/settings.json` with title `"<short_name>: <branch-or-dir-name>"` and colour from `--color` (or the auto-rotation if not specified).
     - `remove <worktree_path>` — `git worktree remove --force <path>`. Best-effort `_junction.remove` for any `.millhouse/wiki` and `.active` junctions inside.
     - `list` — `git worktree list --porcelain`, augmented with `slug` (read from each worktree's `.millhouse/active.slug.md` if present) and `task_title` (same).
  2. The colour-rotation logic for `create` (when `--color` not given): use the existing `mill-spawn.pick_worktree_color` — keep it where it is and import from there, OR move it to `_spawn_core` if the implementer judges that helps. Either decision is fine; Cards 8 / 21 may have already moved it.
  3. The branch creation case: if `<branch>` does not exist locally, run `git -C <git_root> branch <branch>` first, then `git -C <git_root> worktree add <path> <branch>`. If `<branch>` exists, just `worktree add` (which fails if it's already checked out elsewhere — surface the git error verbatim).
  4. The "parent-branch tracking" the user mentioned: capture the hub's HEAD branch BEFORE creating the worktree (same as `mill-spawn.main`'s lines 336-343), and write it to `<worktree_path>/.millhouse/parent.txt` as a single-line file. Future `mill-merge` / `mill-cleanup` invocations from the worktree can read this. Document the file location at the top of `mill-worktree.py`.
  5. Tests: mock git via `_subprocess_util.run`; create case asserts the right git invocations in order; remove case asserts `worktree remove --force`; list case parses fixture porcelain output.
- **Commit:** `feat(mill-worktree): port v1 entrypoint — generic worktree management`

### Card 25: `mill-fetch-issues.py` — GH issue fetcher

- **Reads:** `c:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\fetch_issues.py` (full), `plugins/mill/scripts/_gh_issues.py` (existing helper — re-use), `plugins/mill/scripts/_paths.py`.
- **Modifies:** none.
- **Creates:** `plugins/mill/scripts/mill-fetch-issues.py`, `plugins/mill/unit_tests/test-mill-fetch-issues.py`.
- **Requirements:**
  1. Thin CLI over `_gh_issues.fetch`. argparse args:
     - `--limit <N>` (default 100, matches v1).
     - `--out <path>` (default `<git_root>/.scratch/issues.json`).
  2. Flow:
     - `git_root = _paths.resolve_git_root()`.
     - `out = Path(args.out) if args.out else git_root / ".scratch" / "issues.json"`.
     - Ensure `out.parent` exists.
     - `issues = _gh_issues.fetch(limit=args.limit)`.
     - `out.write_text(json.dumps(issues, indent=2), encoding="utf-8")`.
     - Print the absolute path to the JSON file as the last stdout line (parity with v1).
  3. Exit codes: 0 on success; 1 on `_gh_issues.fetch` raising or `gh` not authed.
  4. Tests: mock `_gh_issues.fetch` to return a fixture list; assert JSON written; assert path printed.
- **Commit:** `feat(mill-fetch-issues): port v1 entrypoint — thin CLI over _gh_issues.fetch`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-mill-color.py`, `test-mill-terminal.py`, `test-mill-vscode.py`, `test-mill-worktree.py`, `test-mill-fetch-issues.py`. Manual smoke after Batch 07 lands the wrappers: from any worktree, run `python .millhouse/mill-fetch-issues.py --limit 5` to confirm forwarding works end-to-end.
