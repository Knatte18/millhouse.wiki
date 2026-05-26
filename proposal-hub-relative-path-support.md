# Sub-project repo (hub_relative_path) support

## Why

Mill currently assumes `git_root == hub`. The supported setup is "millhouse is its own repo, with `wts/` as a sibling of `wiki/`". In a `hub_relative_path` setup — mill installed in a subfolder of an existing repo — several call sites silently break: config lookups read the wrong directory, `worktree_root` resolution misses the hub offset, wiki health-check fails to find `mill-config.yaml`, and review-path resolution computes paths against `git_root` instead of `hub`. Several SKILL.md files also document the wrong arg order for `_config.load_config`, which silently succeeds (returns template defaults) instead of failing loudly.

## What needs to happen

### Strict `_config.load_config` (#369, #370, #375)

`_config.load_config(wiki_path, git_root)` silently skips the repo layer when args are swapped. It should fail loudly with `TypeError` (or a sentinel arg-order assertion) so the doc-arg-swap (#370, #375) is detected at runtime, not by silent template-default fallback. After the helper is strict, fix the SKILL.md docs (#370, #375).

### mill-claim / mill-spawn (#359)

`mill-claim` reads config from `git_root` instead of `hub`; task/<slug>/ paths are stale because `worktree_root` is computed without the hub offset. Thread the explicit `hub` path everywhere a config or worktree lookup happens.

### mill-go step 4.5 worktree_root (#379)

`mill-go` step 4.5 sets `worktree_root = _paths.resolve_git_root()`. In a monorepo this is the outer repo, not the hub-subfolder worktree. Use `_paths.resolve_active_worktree` (or thread `hub` through) so per-batch path computations land in the right place.

### `_wiki.health_check` (#380)

`mill-go` calls `_wiki.health_check(hub_root)` but passes `_paths.resolve_git_root()`. In hub_relative_path the helper looks for `mill-config.yaml` in the outer repo and aborts. Take an explicit `hub` arg + use `_paths.resolve_hub_relative_path`.

### `millpy-review-code` `resolve_ref_paths` (#381)

`resolve_ref_paths` resolves plan context entries relative to `git_root`. In sub-project setups these should resolve relative to `hub` so `lib/` paths in plan cards match worktree files.

## Done when

All 7 issues closed; integration test added that runs mill-claim → mill-go → mill-merge in a sub-project (hub_relative_path) layout without any path failures.

## Sources

- #359, #369, #370, #375, #379, #380, #381
