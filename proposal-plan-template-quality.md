## Summary

Tre forbedringer i plan-template og mill-plan: batch-nummer i `depends-on` og overview (#17), skille `Reads:`/`Modifies:` overlapp ved å rename til `Context:`/`Edits:`/`Creates:` (#33), og krev stabile identifikatorer (funksjonnavn) i Requirements i stedet for vag prosa (#32).

## Scope

Plan-template + mill-plan SKILL.md.

## Foreslåtte batches

1. **Batch-nummer i overview** — legg `number:` felt i batch-frontmatter, vis i `depends-on` og overview-tabellen (#17)
2. **Reads/Edits/Creates split** — rename `Reads:` → `Context:` (kun lese-kontekst), behold `Modifies:` som `Edits:` (eksisterende filer som endres), `Creates:` som før. Oppdater plan-reviewer og code-reviewer til å bulk-le riktig liste (#33)
3. **Stabile identifikatorer** — krev funksjonnavn/klassennavn i Requirements (#32)

## Original GitHub issues (verbatim)

### Issue #17 — Plan overview-filen "00-overview.md" lister "depend on" med batch nav

**Labels:** (no labels)

Jeg vil ha nummer på batchen et batch avhenger av i listen "depends on". Ikke navnet på batchen. Navnet er helt intetsigende for å kunne finne avhengigheter. 
Tall er mye enklere for å avgjøre DAG-avhengighet. 

Og i oversikten:

batches:
  - name: doc-polish
    file: 01-doc-polish.md
    depends-on: []
    verify: null
  - name: helper-modules
    file: 02-helper-modules.md
    depends-on: []
    verify: python plugins/mill/unit_tests/run-all.py
  - name: spawn-core
    file: 03-spawn-core.md

Heg vil ha "nummer" på batchen først. deretter navn, fil, depends-on og verify., 
Nummeret er jo nå KUN gitt i filnavnet. Det er ikke bra.

### Issue #32 — mill-plan: require explicit Reads:/Edits:/Creates: lists per card to minimize implementer cold-start exploration

**Labels:** enhancement

## Problem

Cards in batch plans are sometimes vague: \"refactor X to use the new helper\" without naming the function or specifying the exact change. This forces the implementer to explore the codebase to understand what to do — reading files not listed in `Reads:`, discovering function names, inferring intent.

The plan template already has the right structure (`Reads:`, `Modifies:`, `Creates:`, `Requirements:`). The problem is in how Planner agents fill it.

## What can be improved

### 1. Requirements must use stable identifiers

Vague (bad): \"refactor the config loading to use the shared helper\"

Concrete (good): \"replace `_load_config` and `_deep_merge` in `mill-claim.py` with `from _config import load_config, deep_merge`\"

Function and class names are stable even as line numbers change (which they will — cards edit files sequentially within a batch). The Planner must look up actual function names during planning, not leave discovery to the implementer.

Note: line-range suffixes (e.g. `file.py:55-65`) are explicitly banned from `Reads:`/`Modifies:` because they become wrong the moment any earlier card adds or removes lines. Stable identifiers in Requirements are the correct alternative.

### 2. Reads: is an allowlist, not a hint

The template says \"every file the implementer reads\". This should be enforced as: the implementer reads ONLY the listed files. If a file is missing from `Reads:`, that is a plan defect — not an invitation for the implementer to explore.

The Planner instructions should state this explicitly so Planners take `Reads:` seriously during planning.

## Expected benefit

- Implementer opens exactly the listed files, looks up the named functions, makes the change. No codebase exploration.
- Input token cost reduced — no speculative reads.
- Faster batches, cheaper parallel dispatch.
- Plan review can catch missing `Reads:` entries as BLOCKING (reviewer sees \"this card edits `mill-claim.py` but it is not in `Reads:`\").

## Where the change goes

Planner instructions (the prompt/skill that drives mill-plan), not the plan-batch.md template — the template structure is already correct. The Planner needs stronger guidance on how to fill Requirements and how to treat Reads: as an allowlist.

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T17:51:26Z

### Issue #33 — plan-batch template: Reads/Modifies overlap is redundant; split into context-reads vs edits

**Labels:** enhancement

## Problem

The current template lists files under both `Reads:` and `Modifies:` for the same card. Any file you modify is obviously also read — listing it twice adds noise and makes `Reads:` ambiguous.

Additionally, plan-reviewer and code-reviewer have different access to these file categories:
- **Plan-reviewer** runs before implementation — `Creates:` files do not exist yet and cannot be bulked. It can only read files in `Reads:` and `Modifies:` (existing files on disk).
- **Code-reviewer** runs after implementation — all three categories exist and should be bulked.

This asymmetry is currently undocumented, causing plan-reviewers to potentially attempt loading non-existent files.

## Proposed change

Redefine the fields so they are non-overlapping:

- **Reads:** context-only — files read for understanding but not changed
- **Modifies:** files that are changed (implicitly also read — do not repeat in Reads)
- **Creates:** new files created by this card

The implementer reads `Reads ∪ Modifies`, writes to `Modifies ∪ Creates`. No file appears in more than one field.

Document the reviewer asymmetry explicitly in the template comment and in reviewer instructions:
- Plan-reviewer bulks: `Reads ∪ Modifies` (existing files only — `Creates` don't exist yet)
- Code-reviewer bulks: `Reads ∪ Modifies ∪ Creates` (all exist post-implementation)

## Context

- **Source repo:** https://github.com/Knatte18/millhouse.git
- **Branch:** small_enchancements
- **Timestamp:** 2026-04-26T17:51:26Z
