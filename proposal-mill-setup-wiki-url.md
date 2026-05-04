# mill-setup wiki-url + branch override — background

## Why

I dag hardkoder mill-setup Phase 1 wiki-URL som `<origin>.wiki.git` (GitHub wiki-konvensjon). Det betyr at man ikke kan bruke et separat dedikert repo som wiki — kun GitHub wiki tied til samme repo.

Codeguide-setup støtter allerede `--from-url <url>` (men også uten `--branch`). Wiki-setup bør ha samme valgmulighet, OG begge bør støtte `--branch` for one-repo-many-branches-pattern (én delt repo med en branch per prosjekt).

## Hva som må gjøres

1. Legg til CLI-flag `--from-url <url>` og `--branch <name>` i mill-setup (eller config-keys `wiki_repo_url:` + `wiki_branch:` i `.millhouse/config.local.yaml`, eller begge).
2. Phase 1: hvis `--from-url` (eller config) gitt → bruk den. Ellers fall tilbake til `<origin>.wiki.git`.
3. Phase 2: hvis `--branch <name>` gitt:
   - Branch finnes på remote: `git clone -b <branch> --single-branch <url> <dest>`
   - Branch finnes ikke: `git init <dest>` + `git remote add origin <url>` + `git checkout -b <branch>` (orphan branch, pushes ved første commit)
4. Phase 3-8 er uendret (samme seed, junctions, etc.).
5. Oppdater mill-setup SKILL.md med Usage-eksempler for begge flagsene.

## Use-case

Bruker har ETT delt repo `HenrikNORCE/all-codeguides-and-wikis` med en branch per prosjekt-wiki:
```
/mill-setup --from-url https://github.com/HenrikNORCE/shared.git --branch wiki/millhouse
```

## Åpne spørsmål

- CLI-flag, config-key, eller begge? CLI er rask for one-shot setup; config persisterer for re-runs.
- `--sibling`-flag som i codeguide? Wiki er alltid sibling, så `--sibling` er overflødig her — bare `--from-url` + `--branch` holder.
