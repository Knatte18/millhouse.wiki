# Batch: repo-shortname-vscode-title

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: repo-shortname-vscode-title
cards: 3
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [helper-modules]
```

## Batch Scope

Adds the `repo.short_name` config field and integrates it into the VS Code title rendering so the hub shows `"<short>"` and worktrees / in-place tasks show `"<short>: <slug>"`. Also performs the one-shot live edit of this clone's `<WIKI_PATH>/config.yaml` to set `repo.short_name: MH`.

External interface: none (the new config field is consumed at the call sites updated in this batch; downstream batches do not depend on it).

Batch-local decisions:

- The default when `repo.short_name` is absent in config: `<repo>[:2].upper()` (e.g. `millhouse` → `MI`). Document the default in the template and in `mill-setup` SKILL.md so users know to override.
- Helper for short_name resolution: `_spawn_core` is wiki-spawn-only; the title logic touches both mill-setup (hub) and mill-spawn / mill-claim (task). Add the helper to `_paths.py` instead — it already owns wiki and repo-name resolution. Function: `_paths.resolve_short_name(cfg: dict, repo_name: str) -> str`.

## Cards

### Card 16: `repo.short_name` config field + resolver

- **Reads:** `plugins/mill/templates/wiki-config.yaml`, `plugins/mill/scripts/_paths.py`, `plugins/mill/scripts/_sibling.py` (sibling repo-name extraction), `plugins/mill/scripts/mill-spawn.py:206-221` (`_build_tokens`), `plugins/mill/scripts/mill-setup/SKILL.md` lines 253-275 (Phase 7 — VS Code window colour), `plugins/mill/unit_tests/test-paths.py`.
- **Modifies:** `plugins/mill/templates/wiki-config.yaml`, `plugins/mill/scripts/_paths.py`, `plugins/mill/unit_tests/test-paths.py`.
- **Creates:** none.
- **Requirements:**
  1. Add to `plugins/mill/templates/wiki-config.yaml` a new top-level section between the `# ---` divider above `junctions:` and `junctions:` itself:

     ```yaml
     # ---------------------------------------------------------------------------
     # Repo identity
     # ---------------------------------------------------------------------------
     # short_name — 2-4 character prefix used as the leading element of the
     # VS Code title in every workspace for this repo (hub + worktrees + in-place
     # claims). Format: "<short_name>" for the hub, "<short_name>: <slug>" for
     # task workspaces. Default when absent: <repo>[:2].upper() (e.g. "millhouse"
     # -> "MI"). Override here for clarity at small Windows-taskbar sizes.

     repo:
       short_name: ""    # e.g. "MH" for millhouse
     ```

  2. Add `resolve_short_name(cfg: dict, repo_name: str) -> str` to `_paths.py`:

     ```python
     def resolve_short_name(cfg: dict, repo_name: str) -> str:
         """Return the configured short name, or fall back to <repo>[:2].upper()."""
         repo_cfg = cfg.get("repo") or {}
         configured = repo_cfg.get("short_name")
         if configured:
             return str(configured)
         return repo_name[:2].upper()
     ```

  3. Tests in `test-paths.py`:
     - Configured `repo.short_name: "MH"` → `"MH"`.
     - Configured empty string → fallback (`<repo>[:2].upper()`).
     - Missing `repo:` block → fallback.
     - Missing `repo.short_name:` → fallback.
     - `repo_name="foobar"` → `"FO"`.
     - `repo_name="x"` → `"X"`.
- **Commit:** `feat(paths): add repo.short_name config field and resolver`

### Card 17: Wire `short_name` into mill-setup, mill-spawn, mill-claim title rendering

- **Reads:** `plugins/mill/scripts/_vscode.py` (post Card 7 generalisation), `plugins/mill/scripts/mill-spawn.py:380-386`, `plugins/mill/scripts/mill-claim.py` (Card 11 / 12), `plugins/mill/skills/mill-setup/SKILL.md` lines 253-275 (Phase 7), `plugins/mill/scripts/_paths.py` (Card 16's resolver), `plugins/mill/scripts/mill-setup/SKILL.md` (the SKILL.md, full).
- **Modifies:** `plugins/mill/scripts/mill-spawn.py`, `plugins/mill/scripts/mill-claim.py`, `plugins/mill/skills/mill-setup/SKILL.md`.
- **Creates:** none.
- **Requirements:**
  1. `mill-spawn.py:380-386` — replace the existing `window_title = f"{picked.title}: " + "${activeEditorShort}"` and `_vscode.write_settings(color_hex=color, window_title=window_title, target=...)` with the new `short_name + slug` form:

     ```python
     short = resolve_short_name(cfg, git_root.name)
     _vscode.write_settings(
         color_hex=color,
         target=worktree_path / ".vscode" / "settings.json",
         short_name=short,
         slug=slug,
     )
     ```

     Drop the `picked.title` interpolation entirely — the new form is `"<short>: <slug>"`. The previous `${activeEditorShort}` behaviour is gone (was a per-file suffix that depended on which file was open).
  2. `mill-claim.py` — when cwd IS the hub (detected via `git_root == Path.cwd()` resolved equally; or via `_active.read_all(mill_dir).get("branch")` == current branch on hub), update `<git_root>/.vscode/settings.json` title to `"<short>: <slug>"`. Skip when cwd is in some other coloured worktree (already a task workspace; user knowingly chose to claim into it). Skip the colour bump in both cases.
     - Detection: read existing `.vscode/settings.json`. If `titleBar.activeBackground == "#2d7d46"` (the canonical hub green), this is the hub; update title only. Otherwise, do nothing to settings.
     - Use a small inline helper in `mill-claim.py` for the JSON read/edit. Do NOT introduce a backup file (`.vscode/settings.json.bak`) — the in-place title change is reversible by the next `mill-merge` (Card 14 can optionally restore the hub title; document this in Card 14's commit message rather than implementing it here). Out of scope for this card: title restoration on merge.
  3. `mill-setup` SKILL.md Phase 7 update:
     - Read `repo.short_name` from `<wiki-dir>/config.yaml` deep-merged with `.millhouse/config.local.yaml`.
     - Pass it to `_vscode.write_settings` as `short_name=<short>`, no `slug=` (hub form). Title becomes `"<short>"`.
     - Update the SKILL.md table around line 261 to mention "Title format for the hub: `<short_name>` from `repo.short_name` config (default: `<repo>[:2].upper()`)" instead of "**just the repo short-name** (e.g. `millhouse`)".
     - Update the example call on line 271 to the new keyword form: `python -c "from pathlib import Path; import _vscode; from _paths import resolve_short_name; _vscode.write_settings(color_hex='#2d7d46', target=Path('.vscode/settings.json'), short_name=resolve_short_name(cfg, '<short-name>'))"`.
  4. Update tests in `test-mill-spawn.py` (Card 9) to assert the new keyword args. Update `test-mill-claim.py` (Card 11/12) to assert hub-title flip when cwd is the hub.
  5. Acceptance check: after this card lands, manually:
     - Open the hub workspace in VS Code → title shows `"MH"` (assumes Card 18 has set `repo.short_name: MH`; if Card 18 has not landed yet, the default `MI` shows — that is acceptable interim state).
     - Run `mill-spawn --slug foo` → new worktree's title is `"MH: foo"`.
     - Run `mill-claim --slug bar` from the hub → hub title flips to `"MH: bar"`.
- **Commit:** `feat(vscode-title): wire repo.short_name through mill-setup, spawn, claim`

### Card 18: One-shot — write `repo.short_name: MH` to live wiki/config.yaml

- **Reads:** `<WIKI_PATH>/config.yaml` (live state), `plugins/mill/scripts/_wiki.py`.
- **Modifies:** `<WIKI_PATH>/config.yaml` (committed via `_wiki.write_commit_push`).
- **Creates:** none.
- **Requirements:**
  1. Read `<WIKI_PATH>/config.yaml`. Locate the position immediately above the `junctions:` block.
  2. Insert the new `repo:` section (matching the template form from Card 16):

     ```yaml
     # ---------------------------------------------------------------------------
     # Repo identity
     # ---------------------------------------------------------------------------
     # See template wiki-config.yaml for documentation.

     repo:
       short_name: MH
     ```

  3. Write via a Python snippet using `_wiki.write_commit_push(wiki, ['config.yaml'], 'config: set repo.short_name to MH')`. Raw `Edit` against the wiki path is forbidden by Shared Decision.
  4. After this card lands, the user's hub workspace should already show `MH` once VS Code reloads (no re-run of mill-setup needed; Phase 7's idempotency means a future re-run would also show `MH`).
- **Commit:** `config: set repo.short_name to MH` (the wiki commit; the hub-side commit message is `config(wiki): set repo.short_name to MH for live wiki`).

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-paths.py`, `test-vscode.py` (Card 7), `test-mill-spawn.py`, `test-mill-claim.py`. The wiki edit (Card 18) is a one-shot; verify post-edit by reading the live `<WIKI_PATH>/config.yaml` and confirming `repo.short_name: MH` is present.
