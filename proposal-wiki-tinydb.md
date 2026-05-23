# Wiki TinyDB migration — background

## Why

Home.md er i dag _både_ datastore og rendered view. Det gjør strukturell manipulering vanskelig (f.eks. flytte en task, endre status, legge til felt) og krever markdown-parsing i alle scripts. TinyDB (en enkel JSON-fil) som canonical store separerer data fra presentasjon og gjør wikien maskinlesbar uten parsing.

## Datamodell

Hver task er et JSON-objekt med disse feltene:

| Felt | Type | Beskrivelse |
|---|---|---|
| `id` | int | Unikt løpenummer, aldri gjenbrukt |
| `slug` | str | Kebab-case identifier (som i dag) |
| `title` | str | Menneskelesbar tittel |
| `group` | str\|null | Layer/gruppe (A, B, C, D, Z, eller null) |
| `brief` | str | Kort forklaring (1-2 setninger) |
| `body` | str | Lang bakgrunn (det som i dag er proposal-*.md) |
| `status` | str | `null`, `active`, `done`, `pr-pending`, `ready-to-merge`, `blocked` |

JSON-filen (`tasks.json`) lever i wiki-repoet og er den eneste kilden til sannhet. `proposal-*.md`-filer og `Home.md` blir begge genererte artefakter.

## Daemon-endringer

- `_store.py` erstattes med TinyDB wrapper (`tinydb`-pakke, lagrer til `tasks.json`)
- Alle read/write-operasjoner går mot TinyDB, ikke markdown
- Ny `render()` funksjon i serveren: genererer `Home.md` (og evt. `_Sidebar.md`) on the fly etter hver mutasjon
- Klienten får strukturerte svar (task-objekter), ikke rå markdown

## Render-funksjon

`render(wiki_path, db)` -> None:
- Leser alle tasks fra TinyDB
- Grupperer etter `group`
- Skriver `Home.md` med eksisterende format (bakoverkompatibel med GitHub Wiki-visning)
- Skriver `_Sidebar.md`
- Kan utvides til andre views uten å endre datamodellen

## Fordeler

- Status i Home.md er nå maskinskrivbar uten markdown-parsing
- `proposal-*.md` forsvinner som separat filformat — body-feltet tar over
- Nye views (f.eks. per-group-liste, done-archive) koster ingenting
- Enklere migrering av tasks (endre group, status, rekkefølge)

## Migrering

1. Parse eksisterende `Home.md` + `proposal-*.md` til task-objekter
2. Generer `tasks.json` med auto-tildelte id-er
3. Render `Home.md` fra JSON (verifiser at output er semantisk ekvivalent)
4. Commit og push begge filer
5. Slett `proposal-*.md` etter verifisering

## Avhengigheter

- Venter på `wiki-v3-adoption` (V2-scripts bruker V3-API) — ellers vil V2-scripts fortsette å skrive direkte til Home.md og overskrive rendered output
- `tinydb` legges til `pyproject.toml`

## Åpne spørsmål

- Skal `tasks.json` commites til wiki-repoet (synlig på GitHub), eller leve utenfor git?
- Rekkefølge innen gruppe: eksplisitt `order`-felt, eller bevares fra innleggingsrekkefølge (TinyDB preserverer insertion order)?
