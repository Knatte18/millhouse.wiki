# Port mill to POSIX, not just Windows — background

## Why

millhouse was developed on Windows and much of it assumes that platform
implicitly: `.venv\Scripts\python.exe` hardcoded in skill examples, `winreg`
for persistent env vars, `USERPROFILE`, PowerShell (`pwsh`, `.ps1`) as the
only shell target, and CRLF/Windows-path assumptions scattered through
`SKILL.md` files. The goal is **dual support** — Linux/macOS working
alongside Windows, never replacing it. The pattern to follow throughout is
the one `_junction.py` already uses: `if os.name == "nt": ... else: ...`,
adding a POSIX branch next to the Windows one, never deleting the Windows
path.

This was discovered by bootstrapping millhouse from scratch on a fresh
native Ubuntu machine (no WSL) and hitting the Windows-only assumptions one
by one.

## What's already done

- `plugins/mill/skills/mill-setup/SKILL.md` fully ported: `<VENV_PYTHON>`
  computed once via file-existence check
  (`.venv/bin/python` vs `.venv/Scripts/python.exe`) and reused through every
  phase; Phase 4.7 (`.cmd` wrappers + `winreg`-based persistent `PYTHONPATH`)
  gated to Windows-only with an explicit, documented POSIX skip, since every
  mill skill already receives `PYTHONPATH=` inline per invocation and never
  depended on the global var; Phase 4.8/Phase 8 made OS-aware
  (`os.name == 'nt'` branch, matching `_junction.py`'s convention).
- `plugins/mill/scripts/_winenv.py`: `import winreg` at module level crashed
  immediately on POSIX. Guarded so the module imports cleanly everywhere and
  only raises when a Windows-only function is actually called.
- `plugins/mill/scripts/_gitignore.py`: real bug, not just a doc gap —
  `**/.wiki/`, `**/.portals/`, `**/.active/` trailing-slash glob patterns
  never match symlinks in git, only real directories. Junctions are real
  directories on Windows (works fine) but symlinks on POSIX
  (`_junction.py`'s POSIX branch), so these paths would have been committed
  as machine-specific symlinks. Fixed by dropping the trailing slash.
- `plugins/mill/templates/vscode-tasks.json`: hardcoded `"command": "pwsh"`
  for the auto-terminal task, which fails on folder-open without `pwsh`
  installed. Switched to VS Code's native per-OS `windows`/`linux`/`osx`
  task keys.
- `update-plugins.sh` added as the POSIX counterpart to `update-plugins.ps1`
  (force-syncs local plugin source into the Claude Code plugin cache via
  `rsync`, bypassing `claude plugin update`'s version gate; updates
  `MILL_PYTHON` in `~/.claude/settings.json` instead of setting a Windows
  registry env var).
- Three unrelated-to-Windows-per-se but portability-relevant test bugs found
  and fixed while running the full unit suite on this machine:
  `test-cleanup.py`, `test-millpy-color.py`, `test-millpy-terminal.py` had
  tmpdir git fixtures that never set a local `user.name`/`user.email`,
  relying on the host having a global git identity configured (this machine
  only has a repo-local identity) — made hermetic. `test-guards.py`'s
  no-unicode-arrow guard (exists because Windows cp1252 crashes on
  non-ASCII stdout) had a false positive on a test that deliberately prints
  an arrow to verify a UTF-8 stdout guard survives — added an allowlist
  entry.
- `test-millpy-bg.py`: a test simulating Windows by patching the real
  `os.name` to `"nt"` broke on Python 3.12+, where `pathlib.Path()`
  re-checks `os.name` at instantiation time — any `Path(...)` call anywhere
  in the process then tries to construct a real `WindowsPath`, which raises
  `UnsupportedOperation` on non-Windows. Fixed by rebinding the `os` name
  inside `_subprocess_util`'s own namespace to a proxy object instead of
  mutating the shared module, and by patching the two Windows-only
  `subprocess` constants (`CREATE_NO_WINDOW`, `CREATE_NEW_PROCESS_GROUP`)
  that don't exist as attributes on POSIX's `subprocess` module.

Both fixes landed on `main` (squash-merged from `hanf/mill-setup-linux`);
the test fixes are on `hanf/linux-port-more`, not yet merged.

## What needs to happen

A full sweep of the rest of the repo for the same class of problem. Known
starting points, not yet investigated:

- Every other `plugins/mill/skills/*/SKILL.md` — grep hit counts earlier in
  this investigation showed ~10 scripts and most skill docs reference
  `.venv\Scripts\python.exe`, `pwsh`, or PowerShell-only examples in their
  invocation snippets. `mill-setup` was the only one actually ported so far.
- `plugins/mill/scripts/*.py` beyond `_winenv.py`/`_gitignore.py` — anything
  else with an unguarded `import winreg`, Windows-only `subprocess` flags,
  or backslash path literals.
- `plugins/mill/integration_tests/test-bootstrap.ps1` and any other
  `.ps1`-only test/tooling scripts — same POSIX-counterpart treatment as
  `update-plugins.ps1` → `update-plugins.sh`, if they're meant to run
  outside Windows too.
- The `.claude/settings.json` at repo root still has a leftover Windows path
  in `MILL_TEST_PYTHON` from the original dev machine.
- Confirm whether `psmux`/`pwsh`-based dispatch (mill-config.yaml's
  `llm.claude.dispatch: psmux`, `psmux.shell_path`) has any POSIX
  equivalent path, or whether that's intentionally Windows-only tooling
  outside this port's scope — needs a decision, not just a mechanical fix.

## Explicitly out of scope for this task

Found while investigating unit test failures but confirmed **unrelated to
platform** — real bugs, but separate work:

- `millpy-merge-in-subagent.py` line ~247: `return 1` when `--mode` is
  missing, but the test (and the script's own docstring) expect
  `sys.exit(2)`.
- `test-language-skills-directive.py`'s `test_render_fixer_brief`: stale
  fixture missing the `NITS_ONLY_CARVEOUT` template token that
  `millpy-fix.py` now supplies.
- `test-millpy-spawn.py` / `test-millpy-claim.py`: shared fixture helper
  (`_run_main_with_mocks` and its sibling) globally patches `Path.exists`
  to always return `True` but never stubs `wiki._client`, so code under
  test believes `/fake/wiki/tasks.json` exists and tries to actually open
  it.
- `test-review-cli.py`: `plan_brief_path`/`code_brief_path` resolve to
  `.../wts/millhouse/_mill/briefs/...` (this real repo's own name) instead
  of the fixture's `.../wts/my-slug/...` — the test itself labels this
  "(regression)". Worth a standalone look; may be a real hub_root/git_root
  resolution bug in nested-hub-layout reviews, independent of this port.

## Dependencies / open questions

- Should this become one large task or be split per-skill/per-script batch?
  Given the unknown scope ("det er helt sikkert mer"), a discussion +
  batched plan (mill-plan's normal DAG-of-cards approach) is probably
  better than one big diff.
- Decide the psmux/pwsh-dispatch scope question above before planning batches
  that touch `mill-config.yaml`'s `llm.claude.dispatch` handling.

## Related

- Branch `hanf/mill-setup-linux` (merged to `main`, commit `3b3ff72e`):
  mill-setup POSIX port + `update-plugins.sh`.
- Branch `hanf/linux-port-more` (not yet merged): test-suite portability
  fixes (`test-cleanup.py`, `test-millpy-color.py`, `test-millpy-terminal.py`,
  `test-guards.py`, `test-millpy-bg.py`).
