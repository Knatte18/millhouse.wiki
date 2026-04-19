# Rebuild skills index â€” background

## Why

v1 had `mill-skills-index` that scanned every `SKILL.md` frontmatter and
wrote a flat `SKILLS.md` at repo root. Claude Code uses that file at
session start to know what skills exist.

In v2 we explicitly dropped `mill-skills-index` from the M0.5 carry list
(see `ref-v1-reuse.md`) because the v2 skill catalog is still in flux â€”
we will rebuild it fresh once the catalog stabilises (end of Layer 02 or
early Layer 04).

## What needs to happen

1. Write `plugins/mill/skills/mill-skills-index/SKILL.md` â€” the skill
   that regenerates `SKILLS.md`.
2. Skill scans every `plugins/*/skills/*/SKILL.md`, extracts frontmatter,
   writes `SKILLS.md` at repo root grouped by plugin.
3. Decide a trigger: manual (`/mill-skills-index`) vs automatic
   (hook on session start).

## Dependencies

- None technically, but waits for the skill catalog to stabilise.
  Running it before then just produces a file that becomes stale.

## Related

- `specs/roadmap/README.md` â€” cross-cutting checklist has this item