# Tasks

# Done

## **#007:** plan validator and wiki-guard hook false positives
[tooling-false-positives](proposal-tooling-false-positives.md) [done]

_plan_validate context-completeness resolves BCL types and qualified Type.Member symbols to wrong repo files (framework types must never resolve to repo files, Type.Member resolves via Type, members the card's own Edits: file declares count as covered); the PreToolUse Bash hook that guards the wiki matches the .wiki substring anywhere in the command, including quoted text and heredocs, and should block only commands that actually read or write the wiki clone.
