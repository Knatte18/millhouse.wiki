## Summary

Strenger med kolon (`task: mill v2 housekeeping: ...`) skrives ukvalifisert til YAML og krasjer `yaml.safe_load`. Treffer `active.slug.md` (mill-spawn), `status.md` (statusskriver), `00-overview.md` (plan-frontmatter). Fix: alle YAML-writers må quote strenger som kan inneholde kolon.

## Scope

Samme rotårsak to steder. #14 fanget bugen i to writers (active.slug.md + status.md). #8 fanget den i plan-overview-frontmatter. Alt sentralisert til ett task: alle YAML-writers må bruke quoting (`"..."` eller block-scalar) for verdier som kan inneholde kolon.

## Affected files

- `plugins/mill/scripts/mill-spawn*.py` (writes `active.slug.md`)
- `_status.py` writer side (writes `status.md`)
- Plan overview writer (writes `00-overview.md`)

## Original GitHub issues (verbatim)

### Issue #8 — overview-frontmatter: task titles with ':' break yaml parse

**Labels:** bug

## Feedback

The plan-overview fenced-yaml block (`plan/00-overview.md`) stores the task title verbatim. When the title contains a colon (a normal English punctuation usage, e.g. `mill v2 housekeeping: fix, cleanup, and convenience`), the resulting frontmatter line is:

```yaml
task: mill v2 housekeeping: fix, cleanup, and convenience
```

`yaml.safe_load` fails on this with `ScannerError: mapping values are not allowed here` because yaml interprets the second `:` as a nested mapping key. `_review_plan._load_root_from_overview` catches `yaml.YAMLError` silently and returns `None`, so the in-tree review flow degrades gracefully — but ANY other consumer doing `yaml.safe_load` on the frontmatter crashes immediately.

Hit concretely in this session when an inline holistic-only review script tried to parse the frontmatter to read `root:` — script crashed at line 1, column 27.

## Reproduce

```python
import yaml
fm = '''task: mill v2 housekeeping: fix, cleanup, and convenience
slug: mill-polish
approved: true
'''
yaml.safe_load(fm)  # raises yaml.scanner.ScannerError
```

## Suggested fix

Either (a) `_status.render_initial` and `mill-spawn._build_tokens` (the writers of frontmatter) auto-quote any value containing `:` — `task: "mill v2 housekeeping: fix, cleanup, ..."` is yaml-valid; or (b) document the constraint that task titles must avoid `:` and validate at `mill-add` time.

Recommend (a) — auto-quoting at write-time is invisible to the user and removes a real footgun. The writers know they're emitting yaml; they should pre-quote scalars containing yaml-special chars (`:`, `#`, `-` at start, etc.).

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:15:00Z

#### Comment from Knatte18

**Cross-ref: I filed #14 covering the same root cause across more writers.**

#14 caught the unquoted-colon bug in TWO additional writers beyond the overview-frontmatter case described here:

1. \`.millhouse/active.slug.md\` â€” written by mill-spawn (or whatever writes it). Same yaml pattern, same crash.
2. \`wiki/active/<slug>/status.md\` â€” written initially with the same unquoted form. Doesn't crash mill-plan (which only uses regex-based \`append_phase\`) but DOES crash any caller of \`_status.read_status\`. mill-go's entry phase gate is the first such caller, so the bug had been latent until the orchestrator started reading the field at runtime.

The \"plan-overview\" instance reported here is the third writer with the same bug. So this is a repo-wide pattern: \*every yaml-block writer is doing string concatenation instead of \`yaml.safe_dump\`\*. The recommended fix in this issue (auto-quote at write time) needs to be applied across all of them, not just the overview writer.

Concrete writers worth auditing (from grep + this run):
- \`mill-spawn.py\` (active.slug.md)
- \`_status.render_initial\` (status.md)
- whatever writes \`00-overview.md\` (mill-plan-related)
- any future helper that emits a fenced \`yaml\` block (mill-add for task descriptors? mill-groom for backlog?)

A unit test that round-trips a value containing \`:\`, \`#\`, leading \`-\`, and \`'\` through each writer would lock the invariant in.

Suggest closing #8 OR #14 as duplicate (whichever is preferred â€” they describe the same bug from different angles) and tracking the cross-writer audit on the surviving issue.

### Issue #14 — active.slug.md: unquoted task_title with colon breaks YAML parse and blocks mill-go entry

**Labels:** bug

## Feedback

`mill-spawn` (or whatever writes `.millhouse/active.slug.md`) emits the `task_title:` value as a raw, unquoted string. When the title contains a colon, the resulting yaml is invalid.

### Repro

`.millhouse/active.slug.md` in this worktree contains:

```yaml
slug: mill-polish
task_title: mill v2 housekeeping: fix, cleanup, and convenience
branch: small_enchancements
spawned_at: 2026-04-25T13:45:51Z
```

The second `:` (inside the title) is parsed as a mapping separator. `_active.read_all` calls `yaml.safe_load(block)` and raises:

```
yaml.scanner.ScannerError: mapping values are not allowed here
  in "<unicode string>", line 2, column 33:
    task_title: mill v2 housekeeping: fix, cleanup, and convenience
                                    ^
```

`_active.read_slug` re-raises as `ActiveError`. mill-go entry step 2 halts before reaching the builder lock or `status.md`. The task is unrecoverable without manually editing `active.slug.md` to quote the title.

### Fix

Whoever serializes the active.slug.md yaml block must go through `yaml.safe_dump` (which auto-quotes when needed), not raw f-string concatenation. Same applies to any other field that could contain a colon, `#`, leading dash, etc.

Worth auditing other writers of fenced yaml blocks in the wiki (status.md `task:` line uses the same pattern with the same task title and was emitted correctly — likely already goes through `safe_dump` — so the bug is specific to the active.slug.md writer).

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:05:30Z

#### Comment from Knatte18

**Scope correction:** I underestimated this in the original report.

While running mill-go entry-phase on the same task, `_status.read_status` (which calls `yaml.safe_load` on the full status yaml block) hit the *same* error on `wiki/active/mill-polish/status.md`:

```
yaml.scanner.ScannerError: mapping values are not allowed here
  in "<unicode string>", line 3, column 27:
    task: mill v2 housekeeping: fix, cleanup, and convenience
                              ^
```

So the bug is in **at least two writers**: whichever script seeds `active.slug.md` AND whichever seeds `status.md` (likely both `mill-spawn`, but also possibly `_status.render_status_md` / equivalent). The original report's assumption that status.md "was emitted correctly" was wrong â€” `mill-plan` only ever calls `append_phase` (regex-based on the `phase:` line), so the broken yaml block doesn't surface until something does a real `safe_load` of the whole block. mill-go entry-phase is the first such caller.

Fix: audit every helper that writes a fenced yaml block in the wiki and route through `yaml.safe_dump` (or quote known-risky fields). A targeted unit test that round-trips a task title containing `:`, `#`, leading dash, etc. through each writer would catch regressions.

In the meantime I quoted the `task_title:` in active.slug.md and the `task:` in status.md by hand to unblock the running task.
