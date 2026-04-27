## Summary

Tre wiki-housekeeping-fixes i samme task: fjerne `pipeline.builder` (død config-nøkkel — ingen script leser den), konsolidere `implementers.code` og `pipeline.implementer` til én nøkkel, og legge til `.md`-suffiks i proposal-lenker så VS Code kan navigere dem.

## Scope

### 1. Wiki config-rydding (#12, #13)

To redigeringer i `plugins/mill/templates/wiki-config.yaml` (og evt. allerede-deployerte `wiki/config.yaml`-filer):

1. Fjern `pipeline.builder` (#13) — død nøkkel
2. Konsolider `implementers.code` og `pipeline.implementer` til én nøkkel (#12)

Konfigfiler som allerede har de gamle nøklene må håndteres gracefully av config-laster — enten ignorer dem stille eller advar.

### 2. VS-Code-friendly proposal-lenker (oppdaget 2026-04-27)

I dag skriver `mill-add.py` lenker som `[[<slug>]](proposal-<slug>)` — uten `.md`-suffiks. GitHub Wiki resolver det automatisk til `.md`, men VS Code's markdown-preview kan ikke følge lenken og viser "file not found".

Fix:
- `mill-add.py` line ~86: `slug_line = f"[[{slug}]](proposal-{slug}.md)"`
- `_sidebar.py` line ~100: `lines.append(f"- [{task['title']}](proposal-{task['slug']}.md)")`
- Migrer eksisterende lenker i `Home.md` (17 stk per 2026-04-27): regex-erstatt `(proposal-<slug>)` → `(proposal-<slug>.md)`. Sidebar regenereres av `_sidebar.regenerate`.

Proposals BLIR LIGGENDE FLATT i wiki root — ikke flytt til subdir. `_sidebar.py` har eksplisitt note (line 11) om at GitHub Wiki ikke renderer subdir-pages pålitelig. `_Sidebar.md` er navigasjonsmekanismen, ikke filhierarki.

Verifiser at `.md`-suffiks fungerer i GH-wiki før migrering — det BØR funke (markdown-standard), men sjekk en lenke etter første push.

## Original GitHub issues (verbatim)

### Issue #12 — wiki/config.yaml has redundant implementer config: implementers.code AND pipeline.implementer

**Labels:** enhancement

## Feedback

`wiki/config.yaml` has TWO keys controlling which implementer module is used:

```yaml
implementers:
  code: sonnet               # the "default" implementer for the "code" role

pipeline:
  builder: sonnet
  implementer: null          # if set, OVERRIDES implementers.code; null = inherit
```

This is over-engineered for current usage:

1. `implementers:` is a top-level block presumably designed for multiple implementer roles (e.g. `code`, `test`, `refactor`). But only ONE role exists today (`code`), so the block is effectively a single key-value pair behind an extra layer of indirection.
2. `pipeline.implementer` is an "override" for `implementers.code`. With one role, the override is the same as the value — there's no meaningful indirection happening, just two places to remember to look at.
3. New contributors look at this and ask "why two keys?" — confusion penalty without functional benefit.

## Suggested simplification

Drop `pipeline.implementer`. Keep `implementers:` as the single source of truth, even if it has only one entry today. When/if more roles emerge, they go alongside `code:` in the same block. Pipeline-specific overrides happen in `.millhouse/config.local.yaml` overlay (which already deep-merges over wiki config).

OR drop the whole `implementers:` block entirely and put `pipeline.implementer: sonnet` as the single key. The "implementers" namespace adds nothing today.

Either way, the dual-key design pretends to support multi-role configurability that hasn't materialised.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:20:00Z

### Issue #13 — wiki/config.yaml: pipeline.builder is dead — builder is the session running mill-go, not config

**Labels:** bug

## Feedback

`wiki/config.yaml` has:

```yaml
pipeline:
  builder: sonnet
  ...
```

With the in-line comment:

> builder — module name that orchestrates batches. Legit values today: sonnet | opus — picked by the builder role in mill-go SKILL.md.

But this key is conceptually broken AND practically dead:

**Conceptually:** the "builder" is the agent session that executes `/mill-go`. Whatever model Claude Code is running in that session IS the builder. The wiki config cannot downgrade or upgrade the agent's model — it has no spawn-mechanism for a different builder.

**Practically:** `grep -rn "pipeline.builder\|cfg.*builder" plugins/mill/scripts plugins/mill/skills` returns ZERO matches. No script or skill reads `pipeline.builder`. The value `sonnet` sits there inert.

## Suggested fix

Drop `pipeline.builder` entirely from:
- `wiki/config.yaml` (live wiki) — one-shot edit
- `plugins/mill/templates/wiki-config.yaml` (template, future clones)
- The accompanying comment block

Keep `pipeline.auto_merge` and `pipeline.auto_report` — those ARE read and gate real behaviour.

## Why this matters

Confuses readers. Suggests a configurability that doesn't exist. The comment "picked by the builder role in mill-go SKILL.md" doesn't even hold — `mill-go/SKILL.md` does NOT consult this key (verified by grep).

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T11:24:00Z
- **Related:** issue #12 (implementer dual-key redundancy)
