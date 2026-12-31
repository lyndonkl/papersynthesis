# Choose a route

Read only the relevant route. First distinguish an instruction **to run** from
a question about the workflow. Ask once about any ambiguity that changes the
work. If the request only asks for a plan, stop before writes, delegation or retrieval.

| Request | Route | Scope |
| --- | --- | --- |
| “Run my weekly digest.” | WEEKLY | One digest for the seven full days ending yesterday in the reader's time zone. |
| “Catch me up on three weeks.” | CATCH_UP | Three contiguous seven-day windows ending yesterday, oldest first. Finish each digest before using it as history. |
| “How has catalog search changed in six weeks?” | ON_DEMAND | One report over the specified span. Split retrieval windows, rank once. |
| “Apply my new criteria to the May run.” | RE_SYNTHESIZE | Reuse verified source material. Rerank if criteria changed. |
| “Deep-read the second paper in that digest.” | DEEP_READ | Identify one paper unambiguously and request Pass 3 only for it. |

For “resume this run” or “retry the second query”, use the named
[checkpoint](run-state.md) and its original route. Identify the run with the reader
when multiple match. An interruption alone does not authorize another search.

## Read older preferences

Preserve the reader's topics, weights, criteria and voice. For operational details,
the active workflow and registered roles take precedence over older examples.
Use the last four eligible preceding digests for history and
`ops/runs/<run-id>/papers.md` for the new papers list. Old week-based paths,
altitude headings and source access examples do not define new outputs or grant
tool access.

## Fresh search

1. Resolve the audience, question, dates and desired format. Use exact dates
   for calendar requests. A named ISO week starts on Monday. Derive `week_tag`
   from the window's last date using the ISO week-year. Confirm an unclear time
   zone or the difference between one long report and several weekly reports.
2. Read the four files under `shared-context/`. Take active terms from the
   `## keywords` section of `watchlist.md`. Stop at the divider or next heading. Skip comments, examples and blank
   lines. Expand `|` alternatives, strip inline comments and parse `:: weight`
   separately from literal terms. When there are no active terms, get a topic.
   A supplied one-off topic replaces or narrows the defaults as requested.
3. Propose 3–8 complementary searches unless the reader already specified the
   exact set. Show literal query strings, inclusive dates, arXiv categories,
   number of calls after date splitting, scope and expected output. A query is
   one literal phrase or a short group joined by uppercase `OR`. Send no
   `AND`, `NOT`, field selectors or wildcards. Explain any unsupported syntax
   before proposing an alternative. Never silently broaden or weaken a request.
4. Wait for approval of the exact plan, including all windows for catch-up.
   Accept explicit prior approval of that same plan. Reconfirm changed scope.
   Store the approved literal terms as the effective watchlist, preserving
   applicable weights. Ask before changing any standing defaults.

For example, for a six-week search on library discovery the reader might approve
`"library catalog" OR "library catalogue"`, `catalog ranking` and `book discovery`.
Show the two date chunks per query (six assignments), explain the broader third
term and offer to narrow it. Do not put labels or explanations in a query.

## Re-synthesis

Identify one source run. Check provenance and available evidence before starting.
Use the same selection for a style-only change. For revised criteria, supply the
original candidate set and history to the filter. A kept list alone cannot support
a new ranking. Explain missing records and stop if the requested comparison is
unsupported. Avoid external retrieval unless the reader authorizes it. Create
fresh summaries and one new digest. Leave the source files intact.

## Deep read

Resolve a single record from an ID, supplied metadata or verified earlier extraction.
If identification requires a search, agree on that separately. Confirm full-text
access is permitted. Use the source ISO week or the publication date's ISO week.
Give `paper-extractor` the record, `pass: 3`, isolated `output_root` and `week_tag`.
Verify its completed passes and full-text evidence. No ranking, thematic synthesis
or README update. Report any unavailable source instead of inventing a deep read.
