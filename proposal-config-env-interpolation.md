# Env-variable interpolation in config YAML — background

## Why

The three-tier config stack (wiki → machine → local) was introduced to let one
machine use a different reviewer (e.g. cluster review on a GPU-rich box) without
touching per-worktree configs. The machine tier adds a file to maintain
(`~/.millhouse/config.machine.yaml`), a template to keep in sync, a loading layer
in `_config.py`, and a test file — all for a use case that an env var in
`.bashrc`/`.profile` covers equally well.

With env interpolation in config values, `wiki/config.yaml` can express:

```yaml
roles:
  code-review:
    holistic:
      reviewer: ${MILL_CODE_REVIEWER:-sonnetmedium}
```

Cluster machine sets `export MILL_CODE_REVIEWER=g25flash` in its shell profile.
Other machines set nothing; the default wins. No extra file, no extra layer.

## What needs to happen

1. **`_config.py` post-processing:** after deep-merge, walk all string values and
   expand `${VAR:-default}` (and bare `${VAR}`) using `os.environ`. Bare `${VAR}`
   with no default resolves to empty string when unset (not an error).
2. **Remove `_machine.py`** and the machine-layer read from `_config.py`.
3. **Remove `plugins/mill/templates/config.machine.yaml`.**
4. **Simplify `plugins/mill/templates/config.local.yaml`** — drop `roles:`
   examples (those are now env vars). Keep only `hub_relative_path`, `wiki:`,
   and `verify.skip_known_broken` (the three keys that are genuinely local-file
   concerns, not per-machine concerns).
5. **Update `wiki/config.yaml`** to use env syntax on reviewer keys where
   per-machine override is useful.
6. **Replace `test-machine.py`** with env-interpolation tests in `test-config.py`.
7. **Update mill-setup** to stop probing for `~/.millhouse/config.machine.yaml`
   (Phase 4.95 status report).

## Open questions

- Should interpolation happen before or after deep-merge? After is simpler
  (one pass over the final dict), but means env vars can only appear as leaf
  values, not as entire sub-tree overrides. That is fine for the expected use cases.
- Which specific keys in `wiki/config.yaml` should ship with `${VAR:-...}` syntax
  vs. plain values? At minimum: `roles.*.*.reviewer`. Timeouts are a candidate too.
