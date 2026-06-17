- Sources: #484 -- millpy-review-discussion writes briefs to git-toplevel _mill/ while rest of mill tooling uses nested worktree root
- Sources: #490 -- resolve_task_path: resolves _mill paths against git root, breaks nested mill project root
- Sources: #491 -- review-discussion vs review-plan place _mill/briefs in different dirs in nested mill layout
- Sources: #493 -- Prevent whole-repo formatter drift on task branches + add clean PR-to-parent path for stacked tasks
Run gh issue view #N for full detail.
- Note: mill-merge path setup assumes worktree_root == git_root; in nested hub (hub_relative_path set), _mill/ is under the subdir and mill-merge breaks the same way -- mill-go resolves this correctly via resolve_hub_path but mill-merge does not.