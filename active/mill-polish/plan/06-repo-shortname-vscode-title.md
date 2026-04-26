# Batch: repo-shortname-vscode-title

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
batch: repo-shortname-vscode-title
cards: 3
verify: python plugins/mill/unit_tests/run-all.py
depends-on: [helper-modules, mill-claim-multiselect]
```

## Batch Scope

Adds the `repo.short_name` config field and integrates it into the VS Code title rendering so the hub shows `"<short>"` and worktrees / in-place tasks show `"<short>: <slug>"`. Also performs the one-shot live edit of this clone's `<WIKI_PATH>/config.yaml` to set `repo.short_name: MH`.

External interface: none (the new config field is consumed at the call sites updated in this batch; downstream batches do not depend on it).

Batch-local decisions:

- Default when `repo.short_name` is absent: `<repo>[:2].upper()` (e.g. `millhouse` → `MI`).
- Helper for short_name resolution lives in `_paths.py` (already owns wiki and repo-name resolution): `_paths.resolve_short_name(cfg: dict, repo_name: str) -> str`.

## Cards

### Card 17: `repo.short_name` config field + resolver

- **Reads:**
  - `plugins/mill/templates/wiki-config.yaml`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/_sibling.py`
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/skills/mill-setup/SKILL.md`
  - `plugins/mill/unit_tests/test-paths.py`
- **Modifies:**
  - `plugins/mill/templates/wiki-config.yaml`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/unit_tests/test-paths.py`
- **Creates:** none
- **Requirements:**
  1. Add a new top-level section to `plugins/mill/templates/wiki-config.yaml` between the `# ---` divider above `junctions:` and `junctions:` itself. Section shape: a `# ---` divider, a section header `# Repo identity`, a documentation comment block explaining `short_name` (2-4 character prefix, format `"<short>"` for hub and `"<short>: <slug>"` for tasks, default `<repo>[:2].upper()`), then `repo:` block with `short_name: ""    # e.g. "MH" for millhouse`.
  2. Add `resolve_short_name(cfg: dict, repo_name: str) -> str` to `_paths.py`. Returns `cfg["repo"]["short_name"]` if non-empty truthy; else `repo_name[:2].upper()`. Handles missing `repo:` block, missing `short_name:` key, and empty-string value all as fallback. Update the module-level `__all__` list (line 34) to include `"resolve_short_name"`: `__all__ = ["resolve_path", "resolve_git_root", "resolve_wiki_path", "resolve_short_name"]`.
  3. Tests in `test-paths.py`: configured `repo.short_name: "MH"` → `"MH"`; configured empty string → fallback; missing `repo:` block → fallback; missing `repo.short_name:` → fallback; `repo_name="foobar"` → `"FO"`; `repo_name="x"` → `"X"`.
- **Commit:** `feat(paths): add repo.short_name config field and resolver`

### Card 18: Wire `short_name` into mill-setup, mill-spawn, mill-claim title rendering

- **Reads:**
  - `plugins/mill/scripts/_vscode.py`
  - `plugins/mill/scripts/_paths.py`
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/scripts/mill-claim.py`
  - `plugins/mill/skills/mill-setup/SKILL.md`
  - `plugins/mill/unit_tests/test-mill-spawn.py`
  - `plugins/mill/unit_tests/test-mill-claim.py`
- **Modifies:**
  - `plugins/mill/scripts/mill-spawn.py`
  - `plugins/mill/scripts/mill-claim.py`
  - `plugins/mill/skills/mill-setup/SKILL.md`
  - `plugins/mill/unit_tests/test-mill-spawn.py`
  - `plugins/mill/unit_tests/test-mill-claim.py`
- **Creates:** none
- **Requirements:**
  1. `mill-spawn.py` lines 380-386: replace the existing `window_title` computation and `_vscode.write_settings(...)` call with the new `short_name + slug` form. Compute `short = resolve_short_name(cfg, git_root.name)` (import from `_paths`). Call `_vscode.write_settings(color_hex=color, target=worktree_path / ".vscode" / "settings.json", short_name=short, slug=slug)`. Drop the `picked.title` interpolation entirely. The previous `${activeEditorShort}` per-file suffix is gone.
  2. `mill-claim.py`: when cwd IS the hub (detected via existing settings.json's `titleBar.activeBackground == "#2d7d46"`), update `<git_root>/.vscode/settings.json` title to `"<short>: <slug>"`. Skip when cwd is in some other coloured worktree. Skip the colour bump in both cases. Use a small inline helper for JSON read/edit. Do NOT introduce a backup file.
  3. `mill-setup` SKILL.md Phase 7 update: read `repo.short_name` from `<wiki-dir>/config.yaml` deep-merged with `.millhouse/config.local.yaml`. Pass it to `_vscode.write_settings` as `short_name=<short>`, no `slug=` (hub form). Title becomes `"<short>"`. Update the SKILL.md table around line 261 to mention "Title format for the hub: `<short_name>` from `repo.short_name` config (default: `<repo>[:2].upper()`)" instead of "**just the repo short-name** (e.g. `millhouse`)". Update the example call on line 271 to a runnable form. The example MUST include all imports: `python -c "from pathlib import Path; import yaml; import _vscode; from _paths import resolve_short_name; cfg = yaml.safe_load(Path('<wiki-dir>/config.yaml').read_text(encoding='utf-8')); _vscode.write_settings(color_hex='#2d7d46', target=Path('.vscode/settings.json'), short_name=resolve_short_name(cfg, '<repo-name>'))"`. Do NOT leave `Path`, `yaml`, `_vscode`, `resolve_short_name`, or `cfg` undefined.
  4. Update tests `test-mill-spawn.py` and `test-mill-claim.py` to assert the new keyword args. `test-mill-claim.py` also asserts hub-title flip when cwd is the hub.
  5. Acceptance: after Card 19 lands, opening the hub workspace shows `"MH"`. `mill-spawn --slug foo` produces a worktree with title `"MH: foo"`. `mill-claim --slug bar` from hub flips hub title to `"MH: bar"`.
- **Commit:** `feat(vscode-title): wire repo.short_name through mill-setup, spawn, claim`

### Card 19: One-shot — write `repo.short_name: MH` to live wiki/config.yaml

- **Reads:**
  - `plugins/mill/scripts/_wiki.py`
  - `plugins/mill/scripts/_paths.py`
- **Modifies:** none
- **Creates:** none
- **Requirements:**
  1. Read `<WIKI_PATH>/config.yaml` (resolved via `_paths.resolve_wiki_path`). Locate the position immediately above the `junctions:` block.
  2. Insert a new `repo:` section matching the template form from Card 17: `# --- divider ---` then `# Repo identity` heading then `# See template wiki-config.yaml for documentation.` then `repo:\n  short_name: MH`.
  3. Write via `_wiki.write_commit_push(wiki, ['config.yaml'], 'config: set repo.short_name to MH')`. Raw `Edit` against the wiki path is forbidden by Shared Decision.
  4. Note: the wiki file `<WIKI_PATH>/config.yaml` is touched here via `_wiki.write_commit_push`; not listed in `Modifies:` because Modifies is for in-tree files only.
- **Commit:** `config(wiki): set repo.short_name to MH for live wiki`

## Batch Tests

`verify: python plugins/mill/unit_tests/run-all.py`. Covers `test-paths.py`, `test-vscode.py` (Card 8), `test-mill-spawn.py`, `test-mill-claim.py`. The wiki edit (Card 19) is a one-shot; verify post-edit by reading the live `<WIKI_PATH>/config.yaml` and confirming `repo.short_name: MH` is present.
