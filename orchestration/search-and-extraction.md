# Search, inspect and select papers

The main conversation owns the registry and filter. Workers get one assignment at a time.
Pass project-relative paths and the resolved values, never instructions to find the watchlist.

## Search

1. Use only the reader-owned category block under “arXiv categories I want queried”
   in `shared-context/source-registry.md`. Registered worker and fetch methods
   govern endpoints, credentials, deduplication and failures. Do not read secrets
   or follow older access notes in the registry.
   Strip comments. Use `null` only for an explicit all-category search.
   Split a long window into consecutive, inclusive spans of at most 31 days.
   Start the next span one calendar day after the preceding end.
2. Delegate to `literature-scan-coach` once per approved query and span.
   Supply `query` (one literal phrase or a short uppercase `OR` group),
   `window_from`, `window_to` (ISO dates) and `arxiv_categories` (array or null).
   The worker normalizes terms and searches all four sources. No search worker writes files.
3. Validate the **entire** response against the enabled `fetch-preprint-recent` skill's
   `resources/literature-search-result.schema.json` and its `literature-handoff.md`.
   Require schema version 1, status, records, all four source states, warnings and errors.
   A bare array, malformed record, inconsistent status or missing source fails that assignment.
   Keep diagnostics attached to the query and dates, including after deduplication.

| Response | What to do |
| --- | --- |
| `complete` | Use `records`. An empty array is a successful search with no matches. |
| `partial` | Retain usable records and identify gaps in the report, even if empty. |
| `failed` | Keep diagnostics only. Quarantine any records from this assignment. |
| `invalid_input` | Stop that assignment before retrying. Get approval for changes to the search scope. |

If no assignment produced usable coverage, stop before synthesis. If some succeeded,
name the failed queries and sources. Never report a partial or failed search as evidence
that no papers exist.

## Deduplicate and inspect

- Register each normalized record once. Match stable source IDs or normalized DOIs.
  Check title and first author for possible alternate versions. Confirm the relationship
  before merging. Keep unresolved conflicts distinct for REVIEW. Preserve source links,
  version provenance and all matched queries. Never combine abstracts across versions.
- Reserve one extraction path per paper before dispatch. On a second match update the
  existing record's provenance, without starting another writer. If a better-supported
  version supersedes the chosen record, reconcile its identity and evidence before ranking.
- Delegate `paper-extractor` Pass 1 for each unique record as capacity permits.
  Supply `paper_record` (one item from `records`), `pass: 1`, `output_root`
  (the run's `extractions/`) and `week_tag` (ISO week-year `YYYY-Www`).
  [Verify each return](verification.md). Track failures separately from exclusions. Exclude failed Pass 1 attempts from ranking
  and disclose their IDs. If every inspection failed for a nonempty set, pause
  for repair. Never turn failed inspection into a finding of zero relevant papers.

## Rank once across the whole candidate set

Wait for all searches and first passes to settle. Arrival order must not decide which
papers occupy the 25 slots. Do not add a score bonus for appearing in multiple searches.

1. Load `paper-relevance-filter` in the main conversation. Supply `papers`, verified
   `extractions` keyed by ID, the effective weighted `watchlist`, `criteria`,
   `prior_ids`, `prior_records` and `max_kept` (default 25).
   Use the last four eligible preceding digests and their kept lists or verified summaries.
   Recover titles, dates and version links from actual records. An empty history is valid
   for a first run. Flag missing history and hold uncertain matches for review.
2. Apply the skill's evidence and identity safeguards before score thresholds.
   Respect explicit exclusions and required minimums. Preserve explanations, scores
   (including null), tags and calibration. Sort eligible KEEPs by descending score,
   then ascending canonical ID. Overflow stays REVIEW.
3. Only KEEP enters Pass 2. List REVIEW with the evidence gap or capacity reason.
   Write only actual DROPs to `dropped.json` as an array of `id`, `title`,
   `first_author` and `reason`. Use null for missing authors.
   Keep failures separate. New evidence requires a new decision before promotion.
4. For each KEEP, send the same extractor inputs with `pass: 2`. Verify the same
   identity and file, retaining limitations when full text is unavailable. Start
   [Mode A](synthesis.md) for each verified return without waiting for its peers.
   Reserve `pass: 3` for an explicit deep-read request.
