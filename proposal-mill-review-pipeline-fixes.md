# Review pipeline fixes — background

Bugs i review-subsystemet: filnavn, verdict-parsing, hub-sti, rate-limit-håndtering, og .ipynb-bulking. Alle berører `_review_*.py`, `millpy-review-*.py`, og mill-go SKILL.md. Ingen avhengighet mot andre Layer A-tasks.

---

## #300 — mill-go: holistic EXIT 1 + ingen JSON har ingen handling-branch

Per-batch implement-seksjonen i mill-go sier "Only treat exit 1 as unrecoverable when JSON line is absent." Holistic review-seksjonen mangler tilsvarende branch — sier bare "poll til EXIT, ekstraher JSON" uten fallback.

**Fix:** Legg til eksplisitt branch i holistic review-seksjonen av mill-go SKILL.md: "Hvis EXIT er non-zero og ingen JSON-summarylinje finnes — treat as pre-launch error: surface siste stderr-linje og halt."

---

## #306 — millpy-review-discussion: skriver til git_root i stedet for hub_path

I subdirectory-hub-oppsett (hub er submappe under git_root) skriver `millpy-review-discussion.py` review-fil til `<git_root>/_mill/reviews/` i stedet for `<hub_path>/_mill/reviews/`. mill-start bruker `hub_path` konsistent; review-scriptet er inkonsistent.

**Fix:** Bruk `_paths.resolve_active_hub(...)` for å bestemme `reviews_dir`-base i `millpy-review-discussion.py`, identisk med mill-start's konvensjon.

---

## #308 — review bulker inkluderer rå .ipynb med output-celler

`_review_common.py` `bulk_files`/`bulk_files_with_diff` leser rå `.ipynb` som UTF-8 tekst. Jupyter notebooks inkluderer all cell-output (base64 images, DataFrame-renders), som dominerer filstørrelsen. `new_avm_train.ipynb` er 1.6 MB på disk, bare 19 KB er kilde. Plan-review prompt nådde 1.73 M chars (~433 k tokens) og ble avvist med API 413.

**Fix:** `.ipynb`-aware reader i `_review_common.py` som bare inkluderer `cell.source` fra code/markdown-celler:

```python
def _read_for_bulk(p: Path) -> str:
    if p.suffix == ".ipynb":
        nb = json.loads(p.read_text(encoding="utf-8", errors="replace"))
        return "\n\n".join(
            "".join(cell.get("source", []))
            for cell in nb.get("cells", [])
            if cell.get("cell_type") in ("code", "markdown")
        )
    return p.read_text(encoding="utf-8", errors="replace")
```

---

## #315 — millpy-review-code: parse_verdict feiler når reviewer prepender prose-summary

`millpy-review-code.py` (bulk mode, holistic scope) klarte ikke parse verdict selv om review-filen ble skrevet korrekt til disk. Revieweren (sonnet-4-6, effort=high) returnerte tekst som BEGYNTE med prose-sammendrag ("Review written to `_mill/reviews/...`. Verdict is **REQUEST_CHANGES**...") etterfulgt av strukturert `# Review: ...` + yaml-blokk. CLI's `parse_verdict` scanner for ledende yaml-blokk og emitterte `ERROR: Could not parse verdict: no \`\`\`yaml block found.` CLI eksiterte 1 UTEN JSON-envelope, noe som bryter mill-go's step 3.5 ERROR-only-retry-sti.

**Fix (to deler):**
1. Gjør `parse_verdict` søke gjennom hele responsen etter yaml-blokk, ikke bare ledende.
2. Alltid emit JSON-envelope ved parse-feil slik at mill-go kan rute gjennom ERROR-only-retry.

---

## #316 — millpy-review-code: holistic filnavn bruker '-holistic-review-' i stedet for '-code-review-'

Holistic code review-filer lagres noen ganger som `{ts}-holistic-review-r{N}.md` i stedet for dokumentert mønster `{ts}-code-review-r{N}.md`. mill-go SKILL.md's holistic crash-recovery scan glober `*-code-review-r{H}.md` — `-holistic-`-prefiks bryter crash-recovery resume.

Observert: første holistic review (verdict-parse-feil) ble lagret som `20260516-194958-holistic-review-r1.md`; en retry med `opushigh` ga korrekt `20260517-062757-code-review-r1.md`. Navngiving avhenger av hvilken code-path kjører.

**Fix:** Håndhev ett enkelt navngivningsmønster i `_review_code._save_review` uavhengig av verdict-parse-utfall, matchende mønsteret mill-go's crash-recovery scan forventer.

---

## #317 — review-filnavn bruker lokal tid, ikke UTC

Review-filer i `_mill/reviews/` (discussion, plan, code) er timestampet med LOKAL tid, mens alle andre mill-artefakter (`_timestamp.now_utc_iso()`, `.scratch/bg-*` logg-filnavn) bruker UTC. Eksempel: holistic review kjørte `17:43:56Z` UTC, ble lagret som `20260516-194958-...` (19:49:58 CEST). Chronologisk sortering og sammenligning mot bg-logger blir upålitelig.

**Fix:** Rut review-fil-timestamp gjennom `_timestamp.now_utc_iso()` inne i `_review_common._save_review` eller der filnavnet konstrueres.

---

## #319 — mill-go: ingen auto-fallback ved rate-limit på holistic reviewer

Holistic code-review med `sonnethigh` ga `verdict: ERROR` med `error: "claude rate-limited (exit 1): ..."` på runde 2. mill-go's step 3.5 ERROR-only retry re-kjørte — samme rate-limit. mill-go haltet; operatøren måtte manuelt redigere `.millhouse/config.local.yaml` til `opushigh` og re-kjøre.

**Fix:** Når både initial kall og step 3.5 retry returnererer rate-limit ERROR (detekterbart fra `error:`-streng): tilby inline reviewer-bump-prompt til operatøren (eller, i autonomous_mode, fall tilbake til konfigurert `holistic.fallback_reviewer:`).

---

## Scope

| # | Fil(er) |
|---|---|
| #300 | mill-go SKILL.md (holistic-seksjon) |
| #306 | `millpy-review-discussion.py` |
| #308 | `_review_common.py` |
| #315 | `millpy-review-code.py` (`parse_verdict`), `_review_code.py` (JSON-envelope ved feil) |
| #316 | `_review_code._save_review` (filnavn-logikk) |
| #317 | `_review_common._save_review` eller `_timestamp`-kall der filnavn konstrueres |
| #319 | mill-go SKILL.md (holistic step 3.5 rate-limit-branch) |
