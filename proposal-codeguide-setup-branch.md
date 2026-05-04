# codeguide-setup --branch — background

## Why

`/codeguide-setup --sibling --from-url <url>` støtter clone fra eksternt repo, men kun default-branch. For one-repo-many-branches-pattern (én delt repo med en branch per prosjekt-codeguide) trengs `--branch <name>` i tillegg.

Use-case: bruker har `HenrikNORCE/all-codeguides-and-wikis` med branches `codeguide/millhouse`, `codeguide/other-repo` osv.

## Hva som må gjøres

1. Legg til CLI-flag `--branch <name>` i codeguide-setup.
2. Step 4 (sibling-anchor creation): når `--from-url <url>` + `--branch <name>` gitt:
   - Branch finnes på remote: `git clone -b <branch> --single-branch <url> <sibling-anchor>`
   - Branch finnes ikke: `git init <sibling-anchor>` + `git remote add origin <url>` + `git checkout -b <branch>` (orphan branch)
3. Oppdater SKILL.md Usage med eksempel.

## Use-case eksempel

```
/codeguide-setup --sibling --from-url https://github.com/HenrikNORCE/shared.git --branch codeguide/millhouse
```

## Relatert

Speiler `mill-setup-wiki-url` som introduserer samme `--from-url` + `--branch`-pattern for wiki.
