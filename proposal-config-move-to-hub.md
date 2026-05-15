# Config out of wiki — background

## Why

Wiki er et eget git-repo som oppdateres kontinuerlig uavhengig av worktrees. To maskiner som kjorer parallelt kan begge skrive til wiki/config.yaml og wiki/agents.yaml, noe som gir merge-konflikter og ustabil config under kjoring. Config er ikke tasks — den bor ikke i wiki.

## Hva trenger aa skje

1. Flytte `wiki/config.yaml` og `wiki/agents.yaml` til et committed sted i hub-worktreen (f.eks. `.millhouse/config.yaml` og `.millhouse/agents.yaml`, eller et dedikert toppniva-directory).
2. Oppdatere `_review_common.load_config()` og alle kallere som i dag sender `wiki_path` — de ma lese fra hub-path i stedet.
3. Oppdatere `_reviewers.load()` tilsvarende.
4. Oppdatere `mill-setup`: seed config i hub, ikke wiki. Template `plugins/mill/templates/wiki-config.yaml` domt om eller gitt nytt navn.
5. Oppdatere `_paths.py` med en dedikert hjelper for aa finne config-fila i hub.
6. Wiki-innhold etter flytt: kun `Home.md` og `proposal-*.md`. Ikke noe mer.

## Konsekvenser

- Config-endringer blir vanlige git-commits pa main-branch, ikke wiki-commits.
- To maskiner som kjorer parallelt far ikke konflikter pa config (de leser fra sin lokale clone av main).
- `roles.implementer.model: haiku` og lignende verdier lever i repo, versjonert med koden.
- `pipeline.autonomous_mode`-flagget (som skrives under kjoring) bor fortsatt vurderes — kanskje dette MA vaere per-maskin (i `.millhouse/`) og aldri i delt config.

## Apne sporsmal

- Skal ny config-fil vaere committed (delt) eller gitignored (per-maskin)?
  Trolig committed for delt konfig, med `.millhouse/config.local.yaml` for per-maskin-overrides (som i dag).
- Hva med `agents.yaml`? Bor ogsa til hub.
- Runtime-skrivbare flagg (`autonomous_mode`) bor muligens skilles ut i en egen per-maskin state-fil under `.millhouse/`.
