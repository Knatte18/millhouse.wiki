# mill-go / mill-plan loop hardening

## Why

`#000 mill-orchestrator` redesigns the orchestration pipeline (Thread A/B split, planning as subagent), but `#000` is a long-shot redesign — the current loop has to remain runnable until then. Several review-loop bugs filed during recent runs make the current pipeline brittle: review files lost at merge, NITs ignored, crash-recovery picking up stale artifacts, mill-plan batches that exceed implementer context, false-positive overstep detection.

## What needs to happen

### Holistic review file commit (#362, #378)

The holistic APPROVE branch currently commits status.md but not the review file — it then gets deleted silently at cleanup. Stage the review file in the same commit as the state transition. Same issue surfaces in two filed places (#362 + #378); fix both at once.

### NITs on APPROVE (#360)

When the reviewer returns `APPROVE` with NIT findings, the loop skips the fix pass. NITs must always be applied. Either trigger a fix pass with NIT-only findings, or require the reviewer to upgrade NITs to BLOCKING before APPROVE.

### Crash-recovery stale review file (#373)

After an ERROR-only retry, H-counter and CLI review-file round numbers desync. Crash-recovery probe `*-code-review-{batch_name}-r{H}.md` may find a stale file from before the retry. Normalize: ERROR retries either consume H, or the probe must check file mtime/SHA against status.md's recorded round.

### Holistic overstep false-positive (#374)

The overstep detector diffs porcelain before vs after the review window. A user commit during the window trips it. Detector should compare HEAD SHA delta against the implementer's commit list, not raw porcelain.

### mill-plan batch sizing (#371)

mill-plan produces batches that exceed the implementer's context budget (observed: 27/38 cards stuck with "token budget reached"). Add a heuristic card-count cap (or a token-estimate gate) at plan synthesis time and split oversized batches.

### mill-plan review worker exit-without-JSON (#372)

`millpy-review-plan.py` invoked via `millpy-bg.py` can terminate without printing a JSON line (observed: worker silent exit). No retry path documented. Treat missing JSON as an ERROR-equivalent and route through the two-pass retry.

### Implementer stuck on user-global CLAUDE.md (#363)

When a batch card targets `C:\Users\hanf\.claude\CLAUDE.md`, the tool system blocks home-dir edits — implementer reports `stuck_type: transient`, retries don't help. Detect home-dir paths in batch card targets at plan time and classify as `infrastructure` / require operator action.

## Done when

All 8 issues closed; mill-go orchestrator loop survives concurrent commits, NITs, oversized plans, and home-dir targets without operator intervention.

## Sources

- #360, #362, #363, #371, #372, #373, #374, #378
