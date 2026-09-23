# Deactivate codeguide integration -- background

## Why

User's own words: codeguide has been benched, and gives no real benefit anymore, because Claude has become far better at grepping a live repo, so the value codeguide's generated docs provided has largely evaporated. What remains is pure cost: every git-commit call resolves whether codeguide is initialized and, if so, runs a sync step -- time spent for no longer-there benefit.

GitHub issue https://github.com/Knatte18/millhouse/issues/1137 becomes moot once this lands: its reported bug is a stray '2> err.txt' artifact from codeguide's resolve_scope.py tripping mill-go's untracked-file scope gate. Deactivating codeguide means resolve_scope.py stops running, so the artifact stops being produced -- the underlying mechanism, not a patch to the redirect target.

## What needs to happen

Grep the mill plugin for 'codeguide' as the starting point -- plugins/mill/skills/git-commit/SKILL.md, mill-start/SKILL.md, workflow/SKILL.md, mill-merge-in/SKILL.md, mill-go-base/SKILL.md, mill-quick/SKILL.md, git-clone/SKILL.md, millhouse-issue/SKILL.md, code-comments/SKILL.md; plugins/mill/scripts/_sibling.py, _parent_branch.py; plugins/mill/templates/implementer-brief.md, fixer-batch-brief.md, fixer-holistic-brief.md; CLAUDE.md's container layout section. For each, decide whether the codeguide call/reference should be deleted outright or is actually general-purpose plumbing (e.g. _sibling.py's sibling-repo resolution may be used for more than just codeguide -- check before deleting).

No existing mill-config.yaml on/off toggle exists for codeguide today -- activation is decided dynamically per the codeguide plugin's own resolve.py (inline vs sibling vs not-found), not a config flag. Decide during discussion whether deactivation means removing the calling code entirely (this repo's actual direction, since the user wants the per-commit resolve-and-check cost gone, not just suppressed) versus adding a config flag that defaults off (keeps the option alive, but the resolve-and-check cost the user wants to stop paying would only move, not disappear, unless the flag is checked before resolve.py runs at all).

The separate plugins/codeguide/ plugin itself (skills codeguide-generate/codeguide-maintain/codeguide-setup/codeguide-update) is out of scope for deletion in this task unless discussion decides otherwise -- the immediate ask is to stop millhouse's own skills from calling into it, not necessarily to delete the plugin.

## Dependencies / open questions

- Whether to also strip codeguide from CLAUDE.md's documented container layout (the 'codeguide/ <- codeguide clone' line and the conventions it implies for new hub setups via mill-setup).

- Sources: #1137 — codeguide/resolve_scope.py: stray '2> err.txt' stderr redirects left in project root trip mill-go's scope-violation gate
Run 'gh issue view #1137' for full detail.
