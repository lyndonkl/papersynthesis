# Verify before advancing

The parent checks the actual response and reads back every claimed output. Treat an
error, missing file or unexpected path as a failure, even when the prose says success.
Resolve paths inside the project, reject traversal and symlink escapes, and verify
the expected destination and paper identity before accepting any file.

- **Search** — check the [search response and coverage](search-and-extraction.md).
  Retain source-specific warnings and errors even if all records are duplicates.
- **Extraction** — require a nonempty Markdown file with parseable YAML, matching
  `paper_id`, source version and the requested passes in `passes_completed`. Check the corresponding
  sections, including earlier passes. A valid deeper extraction satisfies an earlier
  request. From Pass 2 require a boolean `full_text_available` and evidence limits.
- **Mode A** — require matching `paper_id`, `mode: a`, `status: complete`, Headline,
  Summary, Specifics and the run context section. Check evidence against extraction.
- **Mode B** — require `mode: b`, `status: complete`, Headline, Themes and any
  Outliers. Match `kept_count`, `dropped_count`, `cluster_count` and
  `prior_digests_referenced` to the verified inputs and actual sections. Each KEEP
  appears once across themes and outliers. Verify the kept and dropped lists, links,
  one `<!-- digest: {digest_path} -->` context line per summary for this digest, and exactly one matching README
  entry when requested. Check that prior content survived. An empty run needs
  explicit empty sections. Never invent clusters to meet a target.

On failure, isolate the affected work, record the reason and completed steps, and
retry a transient failure only after checking the destination and waiting for any
existing writer. Never promote an unfinished file or count a tool failure as DROP.

Report the verified paths, the digest's Headline, coverage by query and source,
unique candidates, KEEP / REVIEW / DROP totals, extraction failures, limitations
and pending actions. Separate publication status from search coverage. For a deep
read return the extraction path, evidence limits and Pass 3 findings only.
