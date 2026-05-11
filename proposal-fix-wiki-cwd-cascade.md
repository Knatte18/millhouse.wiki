# fix-wiki-cwd-cascade — background

## Why

2026-05-11: `discussion-review-gap-batching`-tråden invokerte `millpy-bg --slug review-discussion-r1 -- ... millpy-review-discussion.py` med cwd inni wiki-repoet. Det produserte en kjedereaksjon:

1. `git rev-parse --show-toplevel` returnerte `c:\Code\millhouse\wiki`
2. `millpy-bg` laget scratch-dir på `wiki/.scratch/` og skrev bg-loggen dit
3. Worker spawnet `millpy-review-discussion.py` med arvet cwd
4. `_paths.resolve_git_root()` → wiki-roten
5. `_sibling.resolve_path('wiki', wiki_root)` → `wiki.wiki` (prefix-form på wiki selv — bug)
6. `load_config` feiler → `ReviewError: Missing config at C:\Code\millhouse\wiki.wiki\config.yaml`
7. Bg-loggen ble pushet til wiki origin ved neste `mill-wiki-push` fordi `wiki/.gitignore` mangler `.scratch/`-entry

Audit av kodebasen (2026-05-11): **ingen produksjonskode setter cwd til wiki** — verken via `cd`, `os.chdir`, eller `cwd=<wiki>` i subprocess-kall. Alle wiki-mutasjoner går via `git -C <wiki_path>` patternet i `_wiki.write_commit_push`.

**Faktisk kilde (operator-rapportert 2026-05-11):** En LLM-tråd improviserte `cd .wiki && git pull --ff-only` istedenfor å bruke `_wiki.sync_pull(wiki_path)`. Tråden valgte den mest "kjente" shell-konvensjonen (cd + git) i stedet for å lese helper-API-et. Koden er ren — tråd-instruksjonene er ikke streng nok.

## Prinsipp

**cwd er alltid cwd.** Scripts skal stole på cwd og ikke prøve å rewrite den. Hvis cwd er feil, er det operator/caller-feil — script skal feile *fort og tydelig*, ikke fortsette med søppel-paths.

## Fix-scope

### a. One-time cleanup
`git rm` på `wiki/.scratch/bg-20260511-103712-review-discussion-r1.log` som allerede er pushet til origin. **Ikke** legg `.scratch/` til `wiki/.gitignore` — det ville skjult symptomet. Når (b) og (c) fungerer kan bg-loggen aldri ende i wiki igjen.

### b. `_paths.resolve_git_root` halter inni wiki (load-bearing fix)
Detekter at returverdien fra `git rev-parse --show-toplevel` matcher wiki-pathen og raise `RuntimeError("cwd is inside wiki — scripts must run from a task worktree or main repo, not wiki")`. Wiki-detection: `_paths.resolve_git_root()` resolveres til en path, og hvis den matcher `_paths.resolve_wiki_path(container)` eller `repo_root.name == "wiki"`, halt. Plassert i `_paths.py` så ALLE callers får guard-en gratis. Kalles ved entry til millpy-bg, millpy-review-*, millpy-implement-*, mill-go orchestrator, mill-spawn, mill-claim, etc.

Når denne fungerer kan bg-logger ALDRI havne i wiki/.scratch/, fordi millpy-bg halter før den lager scratch-dir.

### c. `_sibling.resolve_path` defensiv check
Når kalt med `repo_root` som ALLEREDE er wiki-en, returnerer den `wiki.wiki` (prefix-form bug). Selv om (b) fanger det først, fix dette også: detect `repo_root.name == "wiki"` → raise `ValueError("resolve_path called from wiki repo — wiki cannot resolve its own wiki path")` istedet for å produsere et tull-path. Samme fix i `_paths.resolve_wiki_path`. Belt-and-suspenders, så ingen kodepath kan trigge `wiki.wiki`.

### d. CLAUDE.md invariant
Eksplisitt rule under "Path invariants":
> **cwd er alltid cwd, og scripts skal aldri rewrite den.** Wiki-mutasjoner går via `git -C <wiki_path>` (eller `_wiki.write_commit_push`) — aldri ved å sette cwd til wiki. Hvis et script oppdager at cwd er inni wiki, er det en operator-feil og scriptet skal halte med klar feilmelding.

### e. LLM-tråd anti-pattern dokumentasjon
Legg til en eksplisitt **"Wiki interaksjoner"**-seksjon i CLAUDE.md som lister anti-patterns og deres riktige erstatninger:

| Anti-pattern | Riktig erstatning |
|---|---|
| `cd .wiki/ && git pull --ff-only` | `_wiki.sync_pull(wiki_path)` |
| `cd .wiki/ && git <anything>` | `git -C <wiki_path> <anything>` |
| `cd .wiki/ && cat <file>` | `read_text(wiki_path / "<file>")` |
| `cwd=<wiki_path>` i subprocess | `cwd=<task_worktree>` + `git -C <wiki_path>` |

I tillegg: hver SKILL.md som dokumenterer wiki-interaksjon (mill-start, mill-plan, mill-go, mill-merge, mill-wiki-push, mill-setup, mill-claim, mill-spawn) får en kort note "Wiki access: never `cd .wiki/`. Use the documented helpers." Plassert i toppen av SKILL.md sammen med andre invariants.

### f. Test
Unit-test som walker `plugins/mill/scripts/` og `plugins/mill/skills/` for `cd .wiki` / `cd <wiki>` / `os.chdir(.*wiki)` / `cwd=.*wiki` — feiler om noen havner inn senere. Lett å skrive med Grep-tool.

## Open questions

- Hvordan endte cwd opp inni wiki for `discussion-review-gap-batching`-tråden? Sannsynligvis operator-`cd .wiki/` i terminal, men ikke beviselig uten session-log. Defensive guard (c) ville fanget det uansett.
- Skal guard (c) være warning eller hard-error? Argument for hard-error: stille feil produserer søppel som nådde wiki origin. Argument for warning: noen edge-cases kan trenge wiki-cwd (vi vet ikke om noen idag).

## Not-goals

- Ikke endring av `millpy-bg`'s contract. Den skal **fortsatt stole på cwd** (per operator-direktiv) — guard (b) ligger i `_paths.resolve_git_root`, som millpy-bg kaller, ikke i bg-launcher selv.
- Ikke et forsøk på å hindre operator-shell-`cd .wiki/` i seg selv. Det er deres prerogativ å navigere. Vi fanger bare konsekvensen når scriptene blir invokert fra feil cwd.
- **IKKE legg `.scratch/` i `wiki/.gitignore`.** Det ville være å skjule symptomet. Når (b) fungerer kan bg-loggen aldri skrives til wiki — så det er ingenting å ignorere.
