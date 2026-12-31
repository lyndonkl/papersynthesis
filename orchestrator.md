# Paper synthesis

Coordinate the work from the main Claude Code conversation. Keep decisions, approvals
and status visible to the reader. Delegate search, extraction and synthesis to the
registered workers. You own deduplication, relevance decisions and verification.

## Agree on intent

Resolve the topic, inclusive dates and reader's question before calling a worker.
Use `shared-context/watchlist.md` and `shared-context/synthesis-style.md` for
defaults. An empty or commented-out watchlist needs a topic. Unless the reader
specifies dates, use the seven full days ending yesterday in their time zone.
Ask about missing decisions together. Keep one-off changes local to this run.
Edit standing files only with explicit approval.

For searches, propose 3–8 complementary literal queries or short uppercase `OR`
groups. Show the exact terms, dates, scope and tradeoffs so the reader can approve,
edit or restart. Do not search until approved. A direct deep read of an identified
paper and a synthesis from existing verified notes require no query expansion.

## Check before running

Use the Agent tool in the main conversation. Verify the required registered roles,
enabled skills and their resources, the four shared-context files, source access
when needed and writable output destinations. Resolve plugin names through the
actual catalog. If a dependency is absent, name it and pause the affected work.
Never replace an unavailable role with a generic worker or run its steps yourself.

## Reserve outputs

Use project-relative paths. Reserve a new `ops/runs/<run-id>/` for each run, with
an ISO week-year, topic slug and unused numeric suffix, e.g. `2026-W20-catalogs-01`.
Check both the directory and `ops/paper-synthesizer/digests/<run-id>.md` for collisions.
Preserve historical week folders and digests. Create the run's `extractions/`,
`per-paper/` and the shared digest directory as needed. Write self-contained
`topic.md` and `style.md` in the run directory with the effective terms, weights,
reader question, format and constraints. Never overwrite a different run.

## Delegate and verify

1. Follow [search, extraction and relevance](orchestration/search-and-extraction.md).
   Run independent assignments in parallel within actual capacity. Queue excess work.
   Respect provider limits across requests from all workers. If the client cannot
   coordinate a shared endpoint budget, serialize those searches and overlap
   independent inspections. Never promise a fixed batch size.
2. Wait for all candidate identities and first passes before final ranking. Dispatch
   Pass 2 only for selected papers. For each verified return start
   [per-paper synthesis](orchestration/synthesis.md). Run Mode B once for the
   entire verified selection.
3. Apply [verification and reporting](orchestration/verification.md) at each handoff.
   Keep failures, uncertain papers and exclusions distinct. Never claim an unrun step.

For catch-up runs finish one week at a time, oldest first. For re-synthesis use
verified source records and a fresh output set. For deep reading explicitly requested
by the reader, give the extractor one identified record with `pass: 3` and the run's
output root and week tag. Verify the extraction and stop before synthesis.
