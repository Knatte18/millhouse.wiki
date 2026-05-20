# Fix mill-setup PS profile venv injection -- background

## Why

mill-setup injects a `# mill-venv-start / mill-venv-end` block into the PowerShell profile
to activate the mill plugin cache venv at PS startup. Two bugs were found:

1. **Double injection.** mill-setup does not check whether the block already exists before
   writing. Running mill-setup a second time (e.g. after a cache upgrade) appends a second
   identical block, activating the venv twice and cluttering the profile.

2. **OneDrive Documents redirect.** On machines where Documents is redirected to OneDrive
   (`C:\Users\<user>\OneDrive - <org>\Documents`), `$PROFILE` resolves to the OneDrive path,
   not `C:\Users\<user>\Documents`. mill-setup likely resolves the profile path via a
   hardcoded or `os.path.expanduser`-based heuristic that misses the redirect, causing it to
   write (or check) the wrong file.

Both bugs were discovered when the user's PS prompt showed `(.venv)` in every fresh session
and the profile at the standard path appeared empty. The actual profile was at the OneDrive
path and contained two activation blocks.

## What needs to happen

1. Resolve `$PROFILE` correctly -- call `powershell.exe -NoProfile -Command $PROFILE` to get
   the actual path rather than constructing it from `USERPROFILE`.
2. Before injecting, scan the existing profile content for the `mill-venv-start` marker. Skip
   injection if the block is already present (idempotent).
3. Consider whether PS profile injection is necessary at all. mill scripts always call the
   explicit cache venv path (`${CLAUDE_PLUGIN_ROOT}/.venv/Scripts/python.exe`); the profile
   activation only adds convenience for manual use. If the policy is that users never activate
   the venv manually, remove the injection entirely.

## Open questions

- Is PS profile injection documented as an intentional feature of mill-setup, or was it
  an experiment that was never removed?
- Should the fix update the injected block path when the cache version changes (e.g. 2.0.0
  -> 2.1.0), or remove + re-add?
