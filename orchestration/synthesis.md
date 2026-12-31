# Produce a digest

Use the registered `paper-synthesizer` for both modes. Pass the same self-contained
`topic_path` and `style_path` snapshots for this run. Apply the writer's requested
emphasis within the worker's required sections. Treat altitude labels in older style
examples as planning aids. The worker owns the output format.

## Mode A · one verified KEEP

Send `mode: "a"`, `extraction_path`, `output_path`, `topic_path` and `style_path`.
The output is `per-paper/<slug>.md` inside this run. Use the extraction filename stem.
Do not give two workers the same path. Keep caveats about missing full text, abstracts,
versions or uncertain results attached to affected claims.

## Mode B · one writer

Wait for every selected paper to have a [verified summary](verification.md).
If a KEEP failed, pause for repair. Do not silently reduce the kept count. Compare
all `*.md` in this run's `per-paper/` with the expected IDs, one summary per KEEP.
Stop for missing, extra, duplicate or incomplete files. A legitimately empty selection
has an empty directory and zero themes.

Use the [Mode B template](delegation.md) to supply verified membership, coverage
and a fixed historical selection. Include only completed preceding digests,
checking title, identities, week and evidence links for legacy files without a
status. Exclude later weeks, the current run, and revisions of this same selection.
Pass an explicit empty list when no prior digest qualifies. Report history gaps.

Delegate **once** with these project-relative paths and values.

| Parameter | Value |
| --- | --- |
| `mode` | `"b"` |
| `per_paper_summary_dir` | This run's `per-paper/` only |
| `digest_path` | `ops/paper-synthesizer/digests/<run-id>.md` |
| `papers_list_path` | This run's `papers.md` |
| `prior_digests_dir` | `ops/paper-synthesizer/digests/` |
| `dropped_records_path` | This run's `dropped.json`, including `[]` when empty |
| `topic_path` and `style_path` | This run's `topic.md` and `style.md` |
| `append_to_recent_digests` | True for weekly and catch-up digests. False otherwise. |
| `readme_path` | `README.md` when appending. Omit otherwise. |

Reserve the digest, papers list, per-paper context lines and any README update for
this worker. Serialize shared README writes between runs. For continuity use only
eligible prior digests, excluding the target and any unfinished runs. Keep older
records read-only. [Verify the full set](verification.md) before announcing success.
