# mill-path-hardcodes — background

## Why

Multiple mill skills and scripts hardcode `_mill/` and `task/` paths directly instead of going through `_paths.resolve_task_path`, breaking backward compatibility with in-flight worktrees that predate the working-dir rename. Additionally, mill-setup has two related junction/config placement bugs when used in subdirectory-hub mode.

## What needs to happen

- **#284 / #288 / #291:** Replace hardcoded `Path("_mill/status.md").resolve()`, `git add _mill/status.md`, `git rm -r _mill/` in mill-go, mill-finalize, and mill-merge SKILL.md with `_paths.resolve_task_path`-based resolution.
- **#280:** Align mill-start/mill-plan SKILL.md instructions with `wiki/config.yaml`'s `paths:` block (canonical: `_mill/plan/`, `_mill/discussion.md`, `_mill/reviews/`).
- **#293:** mill-setup Phase 4 uses `git rev-parse --show-toplevel` as `target_root` instead of cwd when `hub_relative_path != "."` — junctions land in git root instead of actual hub dir.
- **#294:** mill-setup Phase 3.1 skips `config.yaml` entirely if it exists but does not validate required blocks. Missing `paths:` block causes downstream KeyError in mill-spawn. Add block-level upsert or at minimum a validation warning.

## Related

- resolve_task_path compat shim in `_paths.py`
- mill-setup Phase 4.9 already computes `hub_relative_path` (proof of cwd != git-root)
- wiki/config.yaml template as reference for required blocks
