# Batch: v1-entrypoints

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: v1-entrypoints
cards: 5
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [helper-modules, repo-shortname-vscode-title]
```

## Batch Scope

Ports five v1 user-callable entrypoints into v2's flat `plugins/mill/scripts/` layout. Reference source at `C:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\` — port the logic, NOT the `millpy/core/` infrastructure (v2 has equivalents in flat helpers `_subprocess_util`, `_paths`, `_vscode`, `_active`).

Card-level ordering inside this batch:

- Card 22 (mill-color) and Card 26 (mill-fetch-issues) are independent of each other and of 22/23/24.
- Card 23 (mill-terminal) MUST land before Card 24 (mill-vscode) — Card 24 imports `_spawn_core.discover_active_worktrees` which Card 23 adds to `_spawn_core.py`.
- Card 25 (mill-worktree) is independent of 21-23.

The batch as a whole depends on Batch 02 because `mill-color` consumes the new `_vscode.write_settings` keyword form, AND on Batch 06 because Cards 22 and 24 use `_paths.resolve_short_name` (added in Batch 06's Card 17).

External interface: each `mill-<name>.py` exposes a `main(argv: list[str] | None = None) -> int` and a `if __name__ == "__main__": sys.exit(main())` block — the standard v2 entrypoint shape.

Batch-local decisions:

- v1's `_bootstrap` import handled the `millpy` package PYTHONPATH. v2 is flat; drop it. v1's `millpy.core.junction.create` becomes `_junction.create`. Same for git_ops → `_subprocess_util.run`.
- Color-name → hex mapping for `mill-color`: lift the table from v1's `spawn_task.WORKTREE_COLOR_NAME_TO_HEX`. Define once in `_spawn_core.py` (added in Card 22 if not yet present from earlier cards) and import from there.
- `mill-worktree` is the generic "create worktree without claiming wiki" companion to `mill-spawn`. It does NOT touch the wiki, does NOT write `active.slug.md`, does NOT write `status.md`. It DOES write the per-worktree `.millhouse/` setup (junctions + VS Code colour + window title) and records the parent branch for later mill-merge / mill-cleanup invocations.

## Cards

### Card 22: `mill-color.py` — set worktree title-bar colour

- **Reads:**
  - `plugins/mill/scripts/_vscode.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/mill-spawn.py`
- **Modifies:**
  - `plugins/mill/scripts/_spawn_core.py`
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/unit_tests/test-mill-spawn.py`
- **Creates:**
  - `plugins/mill/scripts/_config.py`
  - `plugins/mill/scripts/mill-color.py`
  - `plugins/mill/unit_tests/test-mill-color.py`
  - `plugins/mill/unit_tests/test-config.py`
- **Requirements:**
  1. Add to `_spawn_core.py` (if not already present from earlier cards): both `WORKTREE_COLOR_NAME_TO_HEX` (a dict, used by `mill-color` for name→hex lookup) AND `WORKTREE_COLOR_PALETTE` (a list derived from the dict's values, used by `pick_worktree_color` for rotation). Define ONCE; the list is built as `WORKTREE_COLOR_PALETTE = list(WORKTREE_COLOR_NAME_TO_HEX.values())` so the two stay synchronised. Mapping: `{"green": "#2d7d46", "purple": "#7d2d6b", "blue": "#2d4f7d", "yellow": "#7d5c2d", "red": "#6b2d2d", "cyan": "#2d6b6b", "indigo": "#4a2d7d", "orange": "#7d462d"}`. Also move `pick_worktree_color` from `mill-spawn.py` into `_spawn_core.py` so `mill-color.py` (this card) and `mill-worktree.py` (Card 25) can import it without cross-entrypoint dependency.
  1b. Update `mill-spawn.py:55-65` to drop the local `_WORKTREE_COLOR_PALETTE` definition and import `WORKTREE_COLOR_PALETTE` from `_spawn_core`. Update `mill-spawn.py`'s `pick_worktree_color` call sites to import the function from `_spawn_core` instead of using the local copy. Verify `mill-spawn.py:380-386` still works with the new import.
  2. New `mill-color.py`: argparse positional `color_name` (one of the keys above). Resolve `git_root` via `_paths.resolve_git_root`. Resolve cwd's `.vscode/settings.json` path. Read existing settings.json to preserve `window.title` (do NOT clobber the title; only flip the colour). If absent, derive title from `_paths.resolve_short_name` + slug-from-active-marker. Call `_vscode.write_settings(color_hex=hex_value, target=settings_path, window_title=existing_title)`. Print the new colour name + hex.
  3. Reference v1 implementation at `C:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\set_worktree_color.py` for the original argv shape and exit-code conventions; port the logic only.
  4. Tests: mock `_vscode.write_settings`; `main(["purple"])` against tempdir git repo with existing `.vscode/settings.json` → assert `write_settings` called with `color_hex="#7d2d6b"` and existing window_title preserved. `main(["nonsense"])` exits non-zero. `main([])` exits non-zero.
- **Commit:** `feat(mill-color): port v1 entrypoint to v2 flat layout`

### Card 23: `mill-terminal.py` — open Claude in worktree

- **Reads:**
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_active.py`
- **Modifies:**
  - `plugins/mill/scripts/_spawn_core.py`
- **Creates:**
  - `plugins/mill/scripts/mill-terminal.py`
  - `plugins/mill/unit_tests/test-mill-terminal.py`
- **Requirements:**
  1. v1 scanned `.millhouse/children/` — v2 has no such concept. Discovery: scan `<container>/worktrees/*/.millhouse/active.slug.md` (or the configured worktrees-dir).
  2. Add `_spawn_core.discover_active_worktrees(worktrees_dir: Path) -> list[tuple[Path, str, str]]` returning `(path, slug, task_title)` triples. Used by `mill-terminal` and `mill-vscode` (Card 24). For each subdirectory, read the marker via `_active.read_all` and skip on missing/malformed.
  3. `mill-terminal.py` flow: resolve worktrees-dir; call `discover_active_worktrees`; present numbered list per the canonical format (Shared Decision); user picks; abort on invalid. Launch via `subprocess.run([shutil.which("claude") or "claude", "--name", slug], cwd=picked_path)`. Forward stdin/stdout/stderr.
  4. Reference v1 implementation at `C:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\open_terminal.py`.
  5. Tests: mock `subprocess.run`; create tempdir with two fake worktrees containing `.millhouse/active.slug.md`; mock `input` to return `"1"`; assert subprocess.run called with first entry's path.
- **Commit:** `feat(mill-terminal): port v1 entrypoint — Claude launcher across worktrees`

### Card 24: `mill-vscode.py` — open VS Code in worktree

Note: Card 24 depends on Card 23 (must run after) — Card 23 adds `_spawn_core.discover_active_worktrees` which Card 24 imports.

- **Reads:**
  - `plugins/mill/scripts/_subprocess_util.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_spawn_core.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/mill-vscode.py`
  - `plugins/mill/unit_tests/test-mill-vscode.py`
- **Requirements:**
  1. Same discovery flow as Card 23 — import `_spawn_core.discover_active_worktrees`.
  2. Launch: `code.cmd` / `code` / fallback `LOCALAPPDATA` path (mirroring v1's `_build_launch_argv`).
  3. CLI args via argparse: `--slug <slug>` to skip the picker; `--list` to print candidates without launching.
  4. Reference v1 implementation at `C:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\open_vscode.py`.
  5. Tests: mock `subprocess.run`; mock filesystem to look like two worktrees; assert `code` invocation receives the worktree path as its sole positional arg.
- **Commit:** `feat(mill-vscode): port v1 entrypoint — VS Code launcher across worktrees`

### Card 25: `mill-worktree.py` — generic worktree create (no wiki claim)

- **Reads:**
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/scripts/_worktree.py`
  - `plugins/mill/scripts/_junction.py`
  - `plugins/mill/scripts/_vscode.py`
  - `plugins/mill/scripts/_spawn_core.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/mill-worktree.py`
  - `plugins/mill/unit_tests/test-mill-worktree.py`
- **Requirements:**
  1. Subcommands via argparse subparsers: `create --branch <name> [--dir-name <name>] [--color <name>] [--dry-run]`; `remove <worktree_path>`; `list`.
  2. `create`: create a new worktree on `<branch>` (creates the branch if absent). Worktree path: `<worktrees_dir>/<dir-name or branch>`. NO wiki claim, NO `active.slug.md`. DOES copy `.millhouse/` (minus per-task junctions), recreate hub-scope junctions, write `.vscode/settings.json` with title `"<short_name>: <branch-or-dir-name>"` and colour from `--color` (or auto-rotation via `_spawn_core.pick_worktree_color` — moved into `_spawn_core` by Card 22).
  3. `remove`: `git worktree remove --force <path>`. Best-effort `_junction.remove` for any `.millhouse/wiki` and `.active` junctions inside.
  4. `list`: `git worktree list --porcelain`, augmented with `slug` and `task_title` from each worktree's `active.slug.md` if present.
  5. Branch creation: if `<branch>` does not exist locally, run `git -C <git_root> branch <branch>` first; then `git -C <git_root> worktree add <path> <branch>`. If `<branch>` exists, just `worktree add` (which fails if checked out elsewhere — surface git error verbatim).
  6. Parent-branch tracking: capture hub's HEAD branch before creating the worktree (mirrors `mill-spawn.main` lines 336-343). Write to `<worktree_path>/.millhouse/parent.txt` as a single-line file. Document the file location at the top of `mill-worktree.py`. NOTE: `mill-merge` and `mill-cleanup` currently read parent branch from `status.md` — which `mill-worktree`-created worktrees do NOT have (no wiki claim). For now, `mill-worktree`-created worktrees are out of scope for `mill-merge`/`mill-cleanup`; users merge them by hand. Add a `# TODO(mill-merge,mill-cleanup): fall back to .millhouse/parent.txt when status.md is absent` comment in `mill-worktree.py` AND a follow-up task entry in Home.md (or a GH issue) so the gap is tracked.
  7. Reference v1 implementation at `C:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\worktree.py`.
  8. Tests: mock git via `_subprocess_util.run`; create case asserts the right git invocations in order; remove case asserts `worktree remove --force`; list case parses fixture porcelain output.
- **Commit:** `feat(mill-worktree): port v1 entrypoint — generic worktree management`

### Card 26: `mill-fetch-issues.py` — GH issue fetcher

- **Reads:**
  - `plugins/mill/scripts/_gh_issues.py`
  - `plugins/mill/scripts/_paths.py`
- **Modifies:** none
- **Creates:**
  - `plugins/mill/scripts/mill-fetch-issues.py`
  - `plugins/mill/unit_tests/test-mill-fetch-issues.py`
- **Requirements:**
  1. Thin CLI over `_gh_issues.fetch`. argparse args: `--limit <N>` (default 100, matches v1); `--out <path>` (default `<git_root>/.scratch/issues.json`).
  2. Flow: `git_root = _paths.resolve_git_root()`; `out = Path(args.out) if args.out else git_root / ".scratch" / "issues.json"`; ensure `out.parent` exists; `issues = _gh_issues.fetch(limit=args.limit)`; `out.write_text(json.dumps(issues, indent=2), encoding="utf-8")`; print absolute path as last stdout line (parity with v1).
  3. Exit codes: 0 success; 1 on `_gh_issues.fetch` raising or `gh` not authed.
  4. Reference v1 implementation at `C:\Code\millhouse-legacy\plugins\mill\scripts\millpy\entrypoints\fetch_issues.py`.
  5. Tests: mock `_gh_issues.fetch` to return fixture list; assert JSON written; assert path printed. Add a second test for the failure path: mock `_gh_issues.fetch` to raise `GhError("auth failure")`; assert `main([])` returns `1`.
- **Commit:** `feat(mill-fetch-issues): port v1 entrypoint — thin CLI over _gh_issues.fetch`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-mill-color.py`, `test-mill-terminal.py`, `test-mill-vscode.py`, `test-mill-worktree.py`, `test-mill-fetch-issues.py`. Manual smoke after Batch 07 lands the wrappers: from any worktree, run `python .millhouse/mill-fetch-issues.py --limit 5` to confirm forwarding works end-to-end.
