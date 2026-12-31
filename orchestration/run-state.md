# Run state and recovery

The main conversation owns the checkpoints. Read [run types](run-types.md) to choose the route and [verification](verification.md) before accepting any result. A checkpoint records what happened. It never grants permission to run a search, replace a file or change a default.

## Reserve one run

After the required approvals and preflight, reserve a fresh directory `R = ops/runs/<run-id>/` with an exclusive create. Use `YYYY-Www-<topic>-<nn>`, for example `2026-W20-library-catalogs-01`. Use the run's ISO week tag, a short lowercase ASCII slug with single hyphens and a numeric suffix starting at 01. If either the directory or the matching digest exists, try the next suffix. Only an explicit resume reuses an ID. Reject paths outside the expected root, symlink escapes and collisions. Keep all stored paths project-relative.

| Owner | Files |
|---|---|
| Main conversation | `R/run.json`, `queries.json`, `papers.json`, `diagnostics.json`, `dropped.json`, plus self-contained `topic.md` and `style.md` in R |
| Extractor | `R/extractions/<week_tag>/<slug>.md`, with `output_root` set to `R/extractions/`. One active pass per paper. |
| Synthesizer A | `R/per-paper/<slug>.md` for one verified KEEP. Use the extraction filename stem. |
| Synthesizer B | `ops/paper-synthesizer/digests/<run-id>.md`, `R/papers.md`, this run's summary closers and, when enabled, the matching entry in `README.md` |

Create the output directories before dispatch, including the shared digest directory.
In `topic.md` freeze the actual question and effective weighted terms. In `style.md`
freeze the resolved audience, format, language and any one-off changes. Preserve
the worker's required headings and evidence rules. Never copy credentials or
arbitrary commands into these files. Serialize Mode B across runs that share the README. Search workers return data only. Keep the old week folders, overrides, paper lists and digests readable and unchanged.

## Checkpoints

These examples show one synthetic search in progress. Store plain UTF-8 JSON. The first example is an illustrative first run in an empty workspace. In `run.json`, freeze the approved scope, distinct unchunked queries, criteria and pre-run history. Preserve the corresponding approval in diagnostics. For missing history, record nulls and the gap in diagnostics. Empty history means a confirmed first run.
Use `prior_digests` for the eligible project-relative digest paths agreed for Mode B.
Freeze only verified prior inputs. If part of the history is unavailable, keep the
known records, describe the gaps and apply the filter's uncertainty rules.

```json
{
  "schema_version": 1, "generation": 1,
  "run_id": "2026-W20-library-catalogs-01",
  "week_tag": "2026-W20",
  "mode": "ON_DEMAND",
  "parent_run_id": null,
  "window_from": "2026-05-11",
  "window_to": "2026-05-17",
  "arxiv_categories": ["cs.IR"],
  "approved_queries": ["library catalogs", "catalog search", "library discovery"],
  "criteria": "Keep evaluations of public library catalog search.",
  "prior_digests": [], "prior_ids": [], "prior_records": [], "max_kept": 25,
  "append_to_recent_digests": false,
  "phase": "search", "status": "running", "coverage": "pending"
}
```

`queries.json` has one stable ID per literal query and date chunk. Partition each approved window into contiguous, non-overlapping chunks of at most 31 inclusive days. Save the exact dates and full validated result per lane, including source statuses, warnings and errors. Use `null` while waiting or if no valid result arrived.

```json
{
  "q1": {
    "query": "library catalogs", "window_from": "2026-05-11", "window_to": "2026-05-17",
    "status": "complete",
    "result": {
      "schema_version": 1, "status": "complete",
      "records": [{
        "id": "arxiv:2605.10001", "source": "arxiv", "title": "Library catalogs",
        "authors": ["A. Reader"], "date": "2026-05-12",
        "abstract": "We compare two catalog search interfaces.",
        "url": "https://example.org/paper"
      }],
      "sources": {"biorxiv": "complete", "medrxiv": "complete", "pubmed": "complete", "arxiv": "complete"},
      "warnings": [], "errors": []
    }
  },
  "q2": {"query": "catalog search", "window_from": "2026-05-11", "window_to": "2026-05-17", "status": "running", "result": null},
  "q3": {"query": "library discovery", "window_from": "2026-05-11", "window_to": "2026-05-17", "status": "pending", "result": null}
}
```

`papers.json` starts as `{}`. Key each entry by canonical paper ID. Keep the normalized record, matching lane IDs and evidence for merged identities. Resolve lane IDs to distinct literal queries when reporting matches. Never derive a path directly from a record ID.

```json
{
  "arxiv:2605.10001": {
    "record": {
      "id": "arxiv:2605.10001", "source": "arxiv", "title": "Library catalogs",
      "authors": ["A. Reader"], "date": "2026-05-12",
      "abstract": "We compare two catalog search interfaces.",
      "url": "https://example.org/paper"
    },
    "matched_queries": ["q1"], "status": "pending",
    "decision": null, "score": null, "rationale": null,
    "extraction_path": null, "summary_path": null
  }
}
```

- `diagnostics.json` starts as `[]`. Append events such as `{"phase":"search","id":"q2","attempt":1,"code":"dispatched","message":"Awaiting search result"}`. Record failures, gaps, approval decisions, retries and outstanding writes with their IDs. Exclude credentials and private tool transcripts.
- `dropped.json` starts as `[]`. Rebuild from DROP records only, with `id`, `title`, `first_author` (null if missing) and `reason`. Report unresolved REVIEW and failed work separately.

## Advance safely

1. For each checkpoint, increment the generation. First record an intent event
   in diagnostics with the generation, affected IDs, attempt and paths. Checkpoint
   dispatch before launching a worker. After verification, checkpoint the result.
   Replace each changed JSON file using a validated sibling temporary file and
   rename. Log a prepared event with the same generation, then write `run.json`
   last and read back the checkpoint. Pause on a failed write or validation.
   A newer diagnostics generation than `run.json` signals an interrupted write.
   Reconcile it against the accepted envelopes and verified files before proceeding.
   Rebuild derived decisions and counts only from known inputs. If the source
   of truth is ambiguous, pause and report the affected IDs.
2. Lane status moves from `pending` to `running` to the envelope status. A missing or invalid response is `failed` with a diagnostic. Only `complete` and `partial` lanes contribute records. Pause on `invalid_input` for correction. After all lanes settle, coverage is `complete` if all completed, `partial` if some coverage is usable but incomplete, or `failed` if none is usable. Stop on failed coverage. Only complete coverage with zero records establishes no matches.
3. Run phase tracks the earliest unfinished step. Use `search → pass_1 → rank → pass_2 → mode_a → mode_b → complete` for a digest. Pass 1 may overlap search. After ranking, start Mode A for each verified Pass 2 while the other papers progress. Paper status tracks the last verified milestone. Move from `pending` to `pass_1`, then rank once all queries and Pass 1 attempts settle. Save scores, rationale and the decision. DROP becomes `dropped`, REVIEW becomes `review`, KEEP becomes `kept` and can advance to `pass_2` then `mode_a`. Use `failed` with the last good path and diagnostic for a failed paper. Never count it as a DROP.
4. Before Mode B, reconcile the exact IDs in `per-paper/` against verified KEEP summaries. Pause on missing, stale or duplicate inputs. Use run status `running`, `paused`, `failed` or `complete`. Mark complete only after [all required outputs](verification.md) pass. Keep coverage separate and disclose gaps even after successful writing.

Keep working files local. Do not stage checkpoints, downloaded PDFs or reader preferences automatically.
Paths in diagnostics identify the project artifact, never a credential-bearing URL.
A completed run may still have partial retrieval coverage. Disclose it in both the
digest and the final report.

## Reusing older notes

Reconstruct the normalized record from the original search result or verified
metadata. Preserve the exact ID and version, ordered authors, source, title, URL
and ISO date. Supply `abstract: null` when absent. For PubMed, a verified numeric
`PMID:` or legacy `pmid:` prefix yields the same slug. For an unsupported DOI-only
identifier, do not invent a PMID. Resolve an alias from a trusted record or pause.
Record provenance, never edit an old ID in place. Reuse only matching notes with
verified version evidence. If a new ID or revision requires fresh extraction, use
a new destination. Report missing data before requesting new retrieval.

## Resume or start a new run

- **Resume** the named run with a single active coordinator. Confirm the stored ID, schema, scope and approvals. Use the frozen inputs and prior records, even if defaults or later digests changed. Pause if approval cannot be established. Reconcile running tasks before relaunching. Rebuild missing registry entries from verified lane results, then check files against identities, passes, decisions and paths. Adopt verified writes that landed before an interruption. Retry only unfinished work under the same inputs. Reconcile Mode B's pending steps by digest path, preserving existing closers and README entries. Stop on ambiguous ownership or corrupt state. Never guess that an interrupted operation succeeded.
- **Retry a search** using the exact lane query, dates and categories before ranking. Preserve previous attempts in diagnostics. Keep a last usable result in `queries.json` until its replacement validates. Track a pending retry separately in diagnostics. A failed retry leaves the original result and a visible coverage warning. Recompute deduplication and matches from accepted results. Wait for any in-flight extraction of a displaced record. Quarantine stale paths in diagnostics and exclude them from the active selection. Never reuse a pass for a different version. If a recovered inspection or new search changes an already ranked set, use a new linked run and rank afresh. Changed inputs, new searches beyond approval and completed-run revisions also need fresh IDs and applicable approval.
- **Re-synthesize** under a fresh ID with `parent_run_id` pointing to the source. Use `approved_queries: []` and `queries.json` set to `{}` for no-search routes. Preserve source coverage and evidence links. For a style-only change, reuse the verified decisions and dropped list. For changed criteria, rank the original full candidate set with the original prior history and verified Pass 1 notes. Reuse compatible Pass 2 notes for the new KEEPs. Copy verified source notes to the new extraction paths before writing or reusing a pass. Leave required additional retrieval paused until authorized. Rebuild summaries in the new directory. Never treat legacy summaries as search results or assume a raw response cache exists. If evidence is missing, identify the gap before requesting any new retrieval.
- **Deep read** only the requested paper. Use `pass_3 → complete` and `coverage: "not_applicable"` for this no-search route. Copy a verified prior or legacy extraction into the expected run-local path. For a new record, supply the verified normalized record to the extractor. Complete missing earlier passes in order, then finish at paper status `pass_3` without a digest. Set unrelated fields to null when unavailable and keep append_to_recent_digests false. For a legacy source without a run ID, store its verified relative path in diagnostics.
