# Review: mill v2 housekeeping: fix, cleanup, and convenience — 09-skill-redesigns

```yaml
verdict: REQUEST_CHANGES
reviewer_model: sonnetmax
reviewed_file: 09-skill-redesigns
date: 2026-04-26
```

## Findings

### [BLOCKING] Modified SKILL.md files retain `plugins/mill/scripts` path snippets

**Step:** Card 26 + Card 27 (all path snippets in both files)
**Issue:** Both `mill-groom/SKILL.md` and `mill-ghissues-to-tasks/SKILL.md` contain multiple `PYTHONPATH=plugins/mill/scripts` snippets. The shared "Plugin-root path resolution" decision explicitly applies to batch 09 and requires every path snippet in a NEW or MODIFIED SKILL.md to use `$CLAUDE_PLUGIN_ROOT`. Neither card's requirements mention updating these snippets.
**Fix:** Add a requirement to each card: replace all `PYTHONPATH=plugins/mill/scripts` occurrences in the file with `PYTHONPATH=${CLAUDE_PLUGIN_ROOT}/scripts` (bash) / `$env:CLAUDE_PLUGIN_ROOT/scripts` (PowerShell).

---

### [NIT] Card 26 Req 1 conflicts with batch-scope decision on active tasks

**Step:** Card 26, Requirement 1 vs. Batch Scope
**Issue:** Req 1 says "Keep Step 2… intact" but Step 2's scope table says `[active]` → "Never / skip entirely," while the batch scope decision says active tasks must appear in the numbered listing (read-only). If Step 2 is kept intact, the scope table contradicts the new Step 3 behavior.
**Fix:** Add a sub-requirement to Req 1: update Step 2's scope table row for `"active"` to `"Yes (listed, read-only) / none"`.

---

### [NIT] Card 27 leaves junction-based wiki-path resolution in Step 2

**Step:** Card 27, `mill-ghissues-to-tasks` Step 2
**Issue:** Existing Step 2 says to resolve the wiki path via the `junctions:` block in `config.yaml`, which violates the CLAUDE.md path invariant ("junctions are convenience-only… never referenced as authoritative paths in code"). The file is being modified by Card 27, making this a fixable opportunity.
**Fix:** Add a requirement: replace Step 2's junction-based wiki resolution with `_paths.resolve_wiki_path(_paths.resolve_git_root())` (matching the entry-checks pattern already used in `mill-groom`).

## Verdict

REQUEST_CHANGES  
One blocking omission: path-snippet updates are missing from both cards' requirements.