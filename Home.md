# Tasks

# Done

## **#095:** mill-go/mill-plan/mill-merge: dispatch-classification, watchdog, entry-gate, and implementer-compliance gaps (round 2)
[mill-pipeline-dispatch-entrygate-gaps](proposal-mill-pipeline-dispatch-entrygate-gaps.md) [done]
Depends on: #???: mill-unit-test-suite-breakage (missing)

A second cluster of live-dry-run-discovered gaps across the Execute/dispatch/entry-gate surface (same shape as the already-done mill-pipeline-skill-doc-gaps task): stall/watchdog notifications don't fit mill-go step 4's classification branches, and the 600s stall watchdog doesn't tolerate long silent verify runs; step 4(c)'s TaskOutput liveness probe floods orchestrator context and should prefer a cheap file-existence check; tree-guard checkpoint snippets omit check_and_restore's return signature and the required if result["triggered"]: guard; mill-plan has no sanctioned re-entry path for revising an already-approved plan; mill-merge's Entry Step 4 parent-branch resolution runs before Step 5's phase gate and crashes on documented closed-PR re-entry; and mill-implementer intermittently omits its required trailing JSON status line despite completing all work cleanly.
