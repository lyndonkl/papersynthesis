# Paper synthesis

Use Claude Code or local Codex to turn a research question into a digest with
links back to individual papers and extraction notes. The main conversation
coordinates three registered workers through [Markdown](orchestrator.md).
You approve the search before it contacts any sources.

## Set up once

Open **this repository** as your working folder. In the Codex desktop app
choose Codex on this computer and make this the primary folder for a new chat.
Adding it as a secondary folder does not automatically load its project
instructions. See [OpenAI's project guide](https://learn.chatgpt.com/docs/projects?surface=app).

Use the [shared worker library](https://github.com/lyndonkl/claude) at plugin
version **6.8.1** or a compatible later revision. Pick the setup for your app.

### Claude Code

Install the library in Claude Code, or [refresh an existing installation](https://github.com/lyndonkl/claude/blob/main/docs/compatibility-and-upgrades.md#updating-an-installed-plugin).

```text
/plugin marketplace add lyndonkl/claude
/plugin install thinking-frameworks-skills@thinking-frameworks-marketplace
```

Start a fresh session here. [CLAUDE.md](CLAUDE.md) uses the registered
plugin names. Direct installations use the bare names. If you prefer a manual
install, use the library's [installation instructions](https://github.com/lyndonkl/claude#installation)
and keep each skill's resources with it.

### Codex

Enable the library's skills in the parent chat. If the plugin already provides
them, keep that installation. Install or refresh the three **native TOML files**
from the [library's Codex agents](https://github.com/lyndonkl/claude/tree/main/.codex/agents)
in `~/.codex/agents/` for personal use or `.codex/agents/` here for this project.
Check existing same-name files for customizations before replacing them.
A skills plugin update alone does not refresh copied TOMLs.

| Worker | Codex file | Assignment |
| --- | --- | --- |
| `literature-scan-coach` | `literature-scan-coach.toml` | One approved query and date span across bioRxiv, medRxiv, PubMed and arXiv |
| `paper-extractor` | `paper-extractor.toml` | One paper through its requested reading pass |
| `paper-synthesizer` | `paper-synthesizer.toml` | One summary (Mode A) or a combined digest (Mode B) |

Open a fresh chat so [AGENTS.md](AGENTS.md) applies. See the
[native installation guide](https://github.com/lyndonkl/claude/blob/main/docs/codex-agents.md#installation)
and [role and skill checklist](orchestration/capabilities.md). Both apps keep
coordination in the main chat. No fourth agent or scheduler is required.

For the underlying formats, see [Codex custom agents](https://learn.chatgpt.com/docs/agent-configuration/subagents?surface=app),
[Codex skills](https://learn.chatgpt.com/docs/build-skills),
[Claude subagents](https://code.claude.com/docs/en/sub-agents)
and [Claude skills](https://code.claude.com/docs/en/skills).

## First run

To check setup without contacting providers, ask “Check the registered paper
roles and skill availability in this chat. Don't start a search or write files.”
If instructions were not loaded, use the [kickoff](prompts/kickoff.md).

Try “Compare library catalog search interfaces over the last six weeks.
Tell me which approaches have been evaluated with readers.” Review the exact
terms, dates and sources before you approve. The coordinator splits long
searches into smaller windows, deduplicates papers and ranks the complete
candidate set. The default budget is 25 selected papers. You can see what was
held for review, excluded or affected by incomplete coverage.

For recurring requests, add terms under `## keywords` in the
[watchlist](shared-context/watchlist.md). The commented examples are inactive.
Review the [categories](shared-context/source-registry.md),
[criteria](shared-context/relevance-criteria.md) and
[style](shared-context/synthesis-style.md) when you want to change defaults.
Runs start on request. See [other requests](prompts/README.md) and
[how the five routes differ](orchestration/run-types.md).

## Find or resume a run

- Read the digest at `ops/paper-synthesizer/digests/<run-id>.md`.
- Look under `ops/runs/<run-id>/` for `papers.md`, `per-paper/` summaries,
  `extractions/<week_tag>/` notes, topic and style snapshots, and
  [local JSON checkpoints](orchestration/run-state.md).
- Ask “Resume <run-id> from the last verified step” or “Re-synthesize <run-id>
  using the revised criteria.” A changed selection gets a new run ID.
- Older week folders stay readable. A historical digest alone cannot recreate
  every candidate or source failure. Keep the run folder on the machine where
  you plan to resume. Git ignores checkpoints, snapshots and PDF caches.
  Review the remaining files before sharing them.

Read the [design decisions](design-decisions.md) or walk through the
[acceptance scenarios](validation.md) in a separate test folder.

## Recent digests

<!-- Keep one entry per regular digest, newest first. On-demand reports stay out of this list. -->
