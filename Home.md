# Tasks

## Handler/cluster reviewer
[[cluster-reviewer]](proposal-cluster-reviewer)

Add Gemini-backed cluster reviewer: N parallel workers share a cached-content upload, a Claude handler aggregates their outputs into one verdict. Purely additive — same reviewer interface, no changes to existing backends.

## Codeguide seed for the hub repo
[[codeguide-seed]](proposal-codeguide-seed)

One-shot /codeguide-setup + /codeguide-generate run to seed the hub's _codeguide/ tree. Deferred until mill-go can orchestrate its first real task — the codeguide plugin is already shipped, only the seeding remains.

