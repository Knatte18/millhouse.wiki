## Summary

`_gh_issues.fetch()` henter kun `number,title,body,labels,createdAt`. Kommentarer på issues er ikke med, så kontekst lagt til i diskusjonstråder mistes når mill-ghissues-to-tasks gjør triage. Fix: legg til `comments`-felt med liste av `{author, body, createdAt}`.

## Scope

10-20 linjer i `plugins/mill/scripts/_gh_issues.py`. Bruk `gh issue view <N> --json comments` per issue (eller legg `comments` til i `gh issue list --json` om støttet).

## Discovered i

Denne sesjonen — under triage av 32 åpne issues hadde 10 issues kommentarer med relevant ekstra-kontekst som `fetch()` ikke ga oss.

## Original GitHub issues (verbatim)

### Issue #36 — (not in fetched set)
