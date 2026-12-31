# Preflight by assignment

Check only the dependencies of the route being run. Identify the registered
role in the active session and confirm enabled methods and their bundled
resources. A role file visible on disk is insufficient. Do not change tool
permissions or install dependencies during a run.

| Owner | Method and trigger | Access needed |
| --- | --- | --- |
| `literature-scan-coach` | `fetch-preprint-recent` once for each preprint server, `fetch-pubmed-recent` and `fetch-arxiv-recent` for each approved query span. `slop-detector` only for the worker's own diagnostic prose. | Read method resources, access provider endpoints, parse data and respect retry limits. No project reads or writes. |
| `paper-extractor` | `paper-three-pass-extraction` governs all passes. Use `inspectional-reading` for first inspection, `structural-analysis` and `component-extraction` for Pass 2, and `scientific-clarity-checker` to audit claims against evidence in Passes 2 and 3. | Assigned source, extraction, safe PDF acquisition and its cache only. |
| Main conversation | Apply `paper-relevance-filter` once the candidate set is ready to rank. Use the fetch schema for response checks. | Reader decisions, project context, registry, approved outputs and verification. |
| `paper-synthesizer` | Use `layered-reasoning` in both modes. Apply `translation-reframing-audience-shift` to one summary, `paper-cluster-by-theme` to the selected set and `slop-detector` to authored prose as directed by the role. | Local inputs and assigned output files. No network. Only Mode B can update shared entries. |

In Codex, each worker reads the relevant enabled `SKILL.md` and its referenced
resources from the actual catalog location. In Claude Code, workers use declared
preloaded instructions and the main conversation uses the registered relevance
skill. Neither client runs a method simply because its name appears in a prompt.

Use the worker's own detailed instructions for exact tool calls and pass sequencing.
Check project read access, destination permissions and required provider access
before dispatch. When capability is uncertain, describe it as unverified. Do not
fetch a paper as a preflight test or bypass a denial. Surface a missing dependency
and the affected stage. A failed source during an authorized search uses the
[coverage rules](search-and-extraction.md).
