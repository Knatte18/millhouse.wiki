# Branch/slug/claim fixes — background

Bugs i hvordan mill håndterer branch-navn, slug-resolusjon, og oppstart av review-subprosesser. Alle henger sammen: prefix-mismatch i slug-resolusjon propagerer til manglende JSON-output, stale branch-push og cwd-mismatch. Ingen avhengighet mot andre Layer A-tasks.

---

## #297 og #302 — slug_from_branch: crash + hard-fail på prefix-mismatch

**#297:** `_marker.slug_from_branch()` raises `MarkerError` ved prefix-mismatch; `millpy-review-discussion.py` og `millpy-review-plan.py` kaller dette ved oppstart og eksiterer 1 uten JSON. Brancher uten konfigurert prefix (f.eks. `avm-cuda-migration`) kan ikke reviewes.

**#302:** `slug_from_branch` hard-failer selv om branch-navnet (uten prefix) matcher en eksisterende slug i Home.md. mill-plan tolererer samme branch; mill-go gjør det ikke — inkonsistens som krever manuell `git branch -m`.

**Fix:**
1. Ved prefix-mismatch: prøv rå branch-navn som slug-oppslag mot Home.md. Hvis hit — accept og warn, ikke halt.
2. Strukturert JSON-feil (`verdict: ERROR`) hvis prefix-mismatch ikke kan resolves, slik at orchestrator håndterer feilen i stedet for blank exit.

---

## #298 — mill-plan: ingen handler for review-subprocess som eksiterer uten JSON

Når `millpy-review-plan.py` feiler FØR den emitter JSON (f.eks. pga. #297 prefix-mismatch), finner mill-plan's log-poll `[mill-bg] EXIT` men ingen JSON-summarylinje. Step 4.5 (ERROR-retry) krever et JSON-envelope som ikke eksisterer. Ingen dokumentert code path; operatøren må manuelt skippe.

**Fix:** Review-scripts emitter minimal strukturert JSON ved startup-feil:

```json
{"type": "plan", "round": 1, "verdict": "ERROR", "blocking_count": 0,
 "reviews": [{"scope": "holistic", "verdict": "ERROR",
               "error": "slug resolution failed: ..."}]}
```

Alternativt: dokumenter eksplisitt exit-1-uten-JSON-håndtering i mill-plan SKILL.md step 4.5.

---

## #301 — millpy-implement: push bruker stale branch fra status.md etter rename

`millpy-implement.py` leser branch-navn fra `status.md` og pusher via `git push origin <branch>`. Hvis lokal branch ble omdøpt etter at status.md ble skrevet, feiler push med `error: src refspec <old-name> does not match any`. Lokal repo har en dangling `mill-go: start batch`-commit med `state: running`.

**Fix:** Enten (a) les branch-navn fra `git branch --show-current` ved push-tid (status.md advisory-only), eller (b) valider at `status.md`-branch og `git branch --show-current` matcher FØR state-mutasjon og emit strukturert stuck-JSON ved mismatch.

---

## #304 — millpy-claim.py: extra slash i branch_name

`millpy-claim.py:212` bruker `f"{branch_prefix}/{slug}"`, mens `millpy-spawn.py:156` bruker `f"{branch_prefix}{slug}"`. `spawn.branch_prefix` er dokumentert til å inkludere separator (f.eks. `"hanf/"`). mill-claim adderer et ekstra `/` og produserer `hanf//hardware-assumptions-audit` som `git checkout -b` avviser.

**Fix:** Endre linje 212 til `f"{branch_prefix}{slug}"`.

---

## #312 — mill-plan: bash cwd-mismatch feiler stille første millpy-bg-launch

I Windows VS Code-sesjon kan den første Bash-terminalen ha PWD = main-worktree mens session-cwd = task-worktree. `millpy-bg`'s inner script resolver git-root fra Bash PWD, leser branch `main`, og eksiterer 1 uten JSON. Operatøren må prepende `cd <task-worktree> &&` manuelt.

**Fix (to deler):**
1. Legg til prelude-steg i mill-plan SKILL.md: "Verifiser at `pwd` i Bash-terminalen matcher task-worktree FØR du launcher noen subprocess."
2. `millpy-bg.py`: ved startup, verifiser at cwd matcher slug's canonical worktree (`_paths.resolve_active_worktree`). Emit tydelig feil med forslag ved mismatch.

---

## Scope

| # | Fil(er) |
|---|---|
| #297, #302 | `_marker.py` (`slug_from_branch`) |
| #298 | `millpy-review-plan.py`, `millpy-review-discussion.py`, `millpy-review-code.py` (startup JSON-feil) |
| #301 | `millpy-implement.py` (branch-navn ved push) |
| #304 | `millpy-claim.py:212` |
| #312 | mill-plan SKILL.md (prelude), `millpy-bg.py` (cwd-validering) |
