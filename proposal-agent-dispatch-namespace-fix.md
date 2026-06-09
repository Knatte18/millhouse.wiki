- Sources: #437 -- mill-go agent dispatch: prepare stage emits bare subagent_type; Agent tool needs namespaced form
- Sources: #440 -- agent-dispatch: prepare-stage subagent_type omits mill: namespace, Agent tool rejects it
- Sources: #442 -- mill-go agent-dispatch: prepare stage emits bare subagent_type that Agent tool rejects
- Sources: #444 -- agent-dispatch: prepare-stage subagent_type lacks mill: namespace, Agent tool rejects it
- Sources: #447 -- millpy-implement --stage prepare: returns subagent_type without mill: namespace prefix, breaking agent dispatch
- Sources: #448 -- review CLIs (agent-mode prepare): subagent_type emitted as bare mill-reviewer/mill-implementer, Agent tool needs mill: prefix
- Sources: #450 -- mill-go: Agent-mode dispatch uses bare subagent_type but Agent registry requires mill: prefix
Run "gh issue view #N" for full detail.