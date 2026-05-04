# mill-setup wiki-url override — background

## Why

I dag hardkoder mill-setup Phase 1 wiki-URL som `<origin>.wiki.git` (GitHub wiki-konvensjon). Det betyr at man ikke kan bruke et separat dedikert repo som wiki — kun GitHub wiki tied til samme repo.

Codeguide-setup støtter allerede dette via `--from-url <url>` (clone i stedet for `git init`). Wiki-setup bør ha samme valgmulighet.

## Hva som må gjøres

1. Legg til CLI-flag `--from-url <url>` i mill-setup (eller config-key `wiki_repo_url:` i `.millhouse/config.local.yaml`, eller begge).
2. Phase 1: hvis `--from-url` (eller config) gitt → bruk den. Ellers fall tilbake til `<origin>.wiki.git`.
3. Phase 2-8 er uendret (samme clone, seed, junctions, etc.).
4. Oppdater mill-setup SKILL.md med Usage-eksempler.

## Åpne spørsmål

- CLI-flag, config-key, eller begge? CLI er rask for one-shot setup; config persisterer for re-runs.
- `--sibling`-flag som i codeguide? Wiki er alltid sibling, så `--sibling` er overflødig her — bare `--from-url` holder.
