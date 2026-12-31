# Why the pipeline works this way

## The main conversation coordinates three workers

A reader approves the scope and can inspect failures in one place. A search worker
handles one query and date range. An extractor handles one paper at the requested
depth. A synthesizer translates one paper or combines the selection. Each receives
only the instructions and evidence it needs. The project owns the paths. The
[workflow](orchestrator.md) and shared workers travel across machines without
machine-specific paths.

## Source coverage

bioRxiv and medRxiv surface preprints. PubMed adds indexed literature and arXiv
covers computing and adjacent fields. Indexing alone does not establish quality.
A paper can appear in multiple places. Preserve version links and coverage gaps
so the reader can judge which evidence was available.

The [source registry](shared-context/source-registry.md) holds the reader's arXiv
categories. A standing [watchlist](shared-context/watchlist.md) keeps intent
consistent while per-run topics avoid changing future searches. A seven-day
lookback suits a Monday review, but runs start on request.

## Where work can overlap

Independent papers can be inspected while other searches finish. The 25-paper
default is a reading budget for a single digest. A single ranking across the full
set prevents fast sources from filling it. Excess candidates remain reviewable.
Use the four preceding eligible digests for continuity and version checks.

Pass 2 tries to obtain full text and records limits on access. An abstract can
support a narrower summary. Metadata alone cannot establish methods or results.
Pass 3 is reserved for a reader's explicit request.

## What readers get

A digest should answer three questions. What changed? Which papers support each
theme? Where can I inspect each source? The headline, themes, per-paper details
and links support those reading depths. A sparse week can have independent
findings or no matches. Do not force an argument across unrelated work.

Search, extraction and writing can fail independently. Check the returned data
and files before consuming them. A failed source or missing note is never an
exclusion. Preserve prior runs so a change in topic or criteria can be audited.

This workflow starts on demand and produces local artifacts. Scheduling,
publication and delivery to external services are outside the workflow.
