- Sources: #495 -- millpy-review-plan: misleading non-existent-path validator errors when cwd is not the nested mill-project root
- Sources: #496 -- mill-go: holistic crash-recovery helper uses git_root/_mill, breaks subfolder hubs
- Sources: #497 -- mill-merge: subfolder-hub path bug + cleanup-commit deletes parent branch _mill/status.md
- Sources: #504 -- mill-go: step 2b calls _cleanliness.revert_out_of_scope_drift which is absent in 2.0.0 (loomyard)
- Sources: #505 -- mill-go: cleanliness gate calls _cleanliness.revert_out_of_scope_drift which is absent in installed plugin (NORCE)
- Sources: #506 -- mill-merge: Path Setup assumes _mill/ at git root, breaks on nested hub (resolve_task_path(git_root))
Run gh issue view #N for full detail.