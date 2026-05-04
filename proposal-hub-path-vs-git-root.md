# Fix .millhouse/ and .wiki at cwd, not git-toplevel — background

## Why

`git rev-parse --show-toplevel` returnerer repo-roten, ikke cwd (hubben). Når mill brukes som plugin i en undermappe av et større repo, konstruerer 5 scripts `.millhouse/`-stier fra feil root — `.millhouse/` havner på repo-roten i stedet for cwd. Samme bug gjelder `.wiki`-junctionstien (ny layout fra rename-hub-junctions): den skal opprettes som `cwd / ".wiki"`, ikke `git_root / ".wiki"` eller `git_root / ".millhouse/wiki"`.

## Berørte scripts

| Script | Linje | Feil |
|---|---|---|
| `millpy-claim.py` | 167 | `mill_dir = git_root / ".millhouse"` |
| `millpy-color.py` | 79 | `mill_dir = git_root / ".millhouse"` |
| `millpy-spawn.py` | 107 | kopierer `.millhouse/` fra `git_root / ".millhouse"` |
| `millpy-worktree.py` | 269 | samme |
| `_config.py` | 42 | `local_path = git_root / ".millhouse" / "config.local.yaml"` |

`millpy-terminal.py` og `millpy-vscode.py` er korrekte — de bruker `resolve_hub_relative_path`.

## Fix

Erstatt `git_root / ".millhouse"` med `Path.cwd() / ".millhouse"` i de berørte scriptene. `_config.py` bør ta worktree-root (cwd) som parameter fremfor å beregne den fra git_root.

For mill-spawn og mill-worktree (som kopierer `.millhouse/` til ny worktree): kilde er alltid `cwd / ".millhouse"` — git_root er feil uansett form (container eller prefix).

## Allerede riktig

`resolve_hub_relative_path(worktree_root, hub_subpath)` finnes i `_paths.py` og brukes korrekt av terminal/vscode-scripts. Øvrige scripts skal ikke trenge den komplekse versjonen — de trenger bare `Path.cwd() / ".millhouse"`.
