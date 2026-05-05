# codeguide improvements — background

To uavhengige forbedringer i codeguide-pluginen, safe i én worktree.

## A. codeguide-generate: sibling-mode placement rule

codeguide-generate SKILL.md spesifiserer ikke hvor `_codeguide/`-mapper skal plasseres i sibling-mode. Design-intent: sibling og inline produserer identisk mappestruktur — hvert prosjekt får sin egen `_codeguide/` på mirrored path under `<container>/codeguide/<rel>/`. F.eks. gir et prosjekt på `src/csharp/MyProject/` docs på `<container>/codeguide/src/csharp/MyProject/_codeguide/` i sibling-mode — speiler hva inline-mode ville plassert på `<repo>/src/csharp/MyProject/_codeguide/`.

Agenter uten denne regelen defaultet til å plassere all docs under ett enkelt repo-nivå `_codeguide/modules/`, som kollapser per-prosjekt-strukturen.

**Fix:**
1. Legg til eksplisitt placement-regel i codeguide-generate SKILL.md under sibling-mode-seksjonen: opprett `_codeguide/` på `<sibling_anchor>/<rel_to_git_toplevel>/_codeguide/` — NOT under ett felles `_codeguide/modules/`.
2. Legg til et worked eksempel med multi-project repo.
3. `resolve.py`'s sibling walk håndterer allerede denne layouten korrekt — ingen kodeendring nødvendig.

Folded: #106.

## B. codeguide-setup: --branch flag for one-repo-many-branches

`/codeguide-setup --sibling --from-url <url>` støtter clone fra eksternt repo, men kun default-branch. For one-repo-many-branches-pattern (én delt repo med en branch per prosjekt-codeguide) trengs `--branch <name>` i tillegg.

Use-case: `HenrikNORCE/all-codeguides-and-wikis` med branches `codeguide/millhouse`, `codeguide/other-repo` osv.

**Fix:**
1. Legg til CLI-flag `--branch <name>` i codeguide-setup.
2. Step 4 (sibling-anchor creation): når `--from-url <url>` + `--branch <name>` gitt:
   - Branch finnes på remote: `git clone -b <branch> --single-branch <url> <sibling-anchor>`
   - Branch finnes ikke: `git init <sibling-anchor>` + `git remote add origin <url>` + `git checkout -b <branch>` (orphan branch)
3. Oppdater SKILL.md Usage med eksempel.

Speiler `mill-setup-wiki-url` (task 4) som introduserer samme `--from-url` + `--branch`-pattern for wiki.
