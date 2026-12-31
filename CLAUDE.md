# Paper synthesis in Claude Code

For a request to run, resume or revise a paper digest, catch up on the literature
or deep-read a paper, read [orchestrator.md](orchestrator.md) in the **main conversation**.
Resolve paths from the project root and keep approvals in this conversation.

Use the Agent tool for independent assignments in parallel. Choose the registered
`literature-scan-coach`, `paper-extractor` and `paper-synthesizer` roles required
by the route. For plugin installations resolve the actual qualified names, e.g.
`thinking-frameworks-skills:paper-extractor`. Verify required skill preloads and
invoke the parent's relevance skill only when ranking. Report missing permissions
or roles. Keep workers focused on their own assignment.

For questions about the project, setup, review or maintenance, answer the request
without starting a literature scan. Preserve prior runs, personal configuration
and the reader's defaults. Do not publish or commit a run unless asked.
