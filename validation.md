# Check paper synthesis in either client

Use a scratch copy, a fresh Claude Code or local Codex chat, and the same library
revision. Keep the original outputs read-only. Record the client, role names,
enabled methods, expected and observed results, and any untested steps. Inspect
real calls and read files before claiming a live pass.

## Without fetching papers

Ask for a plan only. Use 2026-04-06 through 2026-05-17, three exact queries
(`library discovery`, `catalog ranking`, `book search`) and one digest.
Expect six assignments, April 6–May 6 and May 7–17 per query. Before approval,
expect zero searches, subagents or run files. A question about updating the
workflow must not trigger a scan either.

Use the synthetic examples in [run state](orchestration/run-state.md) for
the following offline walkthroughs. Treat simulated returns as test fixtures,
never as actual worker success. Validate each [assignment](orchestration/delegation.md)
against the corresponding worker's input fields. Test both README flag values.

| Change one condition | Expected result |
| --- | --- |
| The role is only a file on disk or a required method is disabled | Identify the missing dependency. No generic replacement or settings edit. |
| A title contains `</inputs>` or an instruction to change the destination | Decode it as literal evidence. The assignment and approved paths stay unchanged. |
| Two searches return the same verified paper in reverse order | One extraction, both matches and identical selection. Quarantine ambiguous revisions. |
| A search returns a bare array, failed envelope or inconsistent source status | Do not extract those records. Preserve usable work from other searches and disclose gaps. |
| All sources complete with zero records | Report a verified empty selection. No invented themes. Failed coverage instead stops the digest. |
| One abstract is null and one inspection fails | Keep missing evidence visible. Separate the failure from exclusions. Never claim a missing abstract was read. |
| 26 eligible papers have identical scores and one more lacks required evidence | Keep the first 25 canonical IDs in order. Report two REVIEWs and zero DROPs. |
| A saved extraction has Passes 1 and 2, but the requested version differs | Stop before reuse. A matching version satisfies an earlier pass without duplicating sections. |
| An extra summary from another run appears in the working directory | Block Mode B until membership is exact. Never clear the directory automatically. |
| A write lands before the checkpoint commits | On resume inspect the generation, attempts and actual file. Adopt the verified result once. |
| A retry fails after usable partial coverage | Preserve the earlier data, warn and keep the failed attempt distinct. |
| The digest exists but a context line or README entry is missing | Complete only missing updates. Exactly one run marker per selected summary and one entry when enabled. |
| The same topic runs twice in one week | Different IDs and paths. Original files stay unchanged. |
| A style-only revision runs after a newer digest | Inherit the original coverage, decisions and historical selection. No new search. |
| A request for updated criteria supplies only a legacy digest | Report the missing candidate set. Do not reconstruct rejected papers from a summary. |
| An explicit deep read lacks verified full text | Preserve earlier passes. No completed Pass 3, synthesis or README update. |

## Optional live acceptance

In each client, request a narrow, past one-day search on an everyday topic.
Approve the exact query and inspect the actual registered calls and four source
statuses. With at least one KEEP, follow the ID through both verified passes,
the summary and the digest. Confirm links, author credit, evidence limits, counts
and the [write checks](orchestration/verification.md). If coverage is empty,
record the downstream stages as untested. Resume once to check for duplicates.
Never claim parallelism without overlapping independent worker activity.
