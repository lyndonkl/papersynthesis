# papersynthesis

A weekly literature-scan project that produces a tight, layered digest of new biology + clinical + CS / ML research scoped to a keyword watchlist you control.

A typical weekly run produces 1 digest, up to five supported themes, ≤25 papers worth your attention, direct links to the originals, plus per-paper structured extraction notes you can drill into. Filtered against bioRxiv, medRxiv, PubMed, and arXiv for the prior 7 days. Synthesized using layered reasoning (30K → 3K → 300 ft).

## Architecture (at a glance)

The main conversation follows [orchestrator.md](orchestrator.md). It confirms
intent, obtains search approval, coordinates three workers, ranks the complete
candidate set with `paper-relevance-filter` and verifies results at every handoff.

| Worker | Output |
| --- | --- |
| `literature-scan-coach` | One query and window, four sources, one JSON response with records and diagnostics |
| `paper-extractor` | One paper and requested reading pass, returning the verified notes path |
| `paper-synthesizer` | One selected summary (Mode A) or the combined digest (Mode B) |

## Run this yourself

These steps assume you're starting from scratch on a new machine.

### 1. Prerequisites

- **Claude Code** installed and signed in. ([install instructions](https://docs.claude.com/en/docs/claude-code))
- Git, with a GitHub account if you plan to clone over HTTPS.

### 2. Install the agents and skills

The pipeline depends on three agents and 13 skills that live in [`lyndonkl/claude`](https://github.com/lyndonkl/claude). Pick one of the three install paths.

**Option A — Plugin install (recommended).** Provides the namespaced agents and skills in Claude Code:

```bash
# Inside any Claude Code session
/plugin marketplace add lyndonkl/claude
/plugin install thinking-frameworks-skills
```

**Option B — Symlink (always-current with the source repo).** Useful if you want updates the moment you `git pull`:

```bash
git clone https://github.com/lyndonkl/claude.git ~/Documents/Projects/claude
mkdir -p ~/.claude/agents ~/.claude/skills

# Agents
for a in literature-scan-coach paper-extractor paper-synthesizer; do
  ln -sf ~/Documents/Projects/claude/agents/$a.md ~/.claude/agents/$a.md
done

# Skills (symlink the whole skills directory in one shot, or pick a subset)
ln -sf ~/Documents/Projects/claude/skills/* ~/.claude/skills/
```

**Option C — Copy (manual).** Simplest, but you'll need to re-copy after upstream changes:

```bash
git clone https://github.com/lyndonkl/claude.git
cd claude
cp -rf agents/* ~/.claude/agents/
cp -rf skills/* ~/.claude/skills/
```

For a plugin install, check the namespaced roles and skills in a fresh Claude Code session. For a direct installation, verify the files with:

```bash
ls ~/.claude/agents/ | grep -E "literature-scan-coach|paper-extractor|paper-synthesizer"
ls ~/.claude/skills/ | grep -E "paper-three-pass-extraction|fetch-arxiv-recent"
```

You should see all three agents and the two named skills.

### 3. Clone this project

```bash
git clone https://github.com/lyndonkl/papersynthesis.git
cd papersynthesis
```

### 4. Configure

Four files live under `shared-context/`. You **must** edit at least the watchlist; the others have sensible defaults you can tune later.

```
shared-context/watchlist.md          # required: your keyword watchlist
shared-context/source-registry.md     # the four source endpoints + arXiv category list
shared-context/relevance-criteria.md  # keep / drop rules
shared-context/synthesis-style.md     # how the layered digest is rendered
```

Open `shared-context/watchlist.md` and replace the placeholder keywords with topics you actually want to track. Single keywords match with word boundaries; multi-word phrases match as contiguous substrings; weights are optional (`keyword :: 0.8`).

If your interests are CS / ML-leaning, skim the arXiv category list in `source-registry.md` (default is `cs.LG, cs.CL, cs.CV, cs.AI, cs.NE, stat.ML`) and adjust if your watchlist drifts (e.g., add `q-bio.QM` for computational biology).

### 5. Run the weekly digest

Always start Claude Code from inside the project root so the working directory matches the orchestrator's relative paths:

```bash
cd papersynthesis    # from wherever you cloned it
claude
```

Give the main conversation [the kickoff](prompts/kickoff.md) with your
request. Review the queries before search. Inspect the resulting digest at
`ops/paper-synthesizer/digests/<run-id>.md` and the notes, per-paper summaries
and kept/dropped list under `ops/runs/<run-id>/`. Older week folders remain intact.

### 6. Other run types

The kickoff prompt is the only one you need. After it hands the session over to the orchestrator contract, describe what you want in plain English:

- "Run the weekly paper digest." → WEEKLY
- "Catch me up on the last 3 weeks." → CATCH_UP (oldest-first; non-negotiable)
- "What's new on diffusion models in the last 14 days?" → ON_DEMAND
- "Re-run last week from saved records. I just edited the relevance criteria." → RE_SYNTHESIZE
- "Deep-read the Smith et al. paper from week 19." → DEEP_READ

The orchestrator detects intent and routes the pipeline accordingly.

---

## Where to learn more

- `orchestrator.md` — workflow, decisions and project paths
- `design-decisions.md` — why this project is shaped the way it is (sources, cadence and workload limits)
- `prompts/README.md` — the prompt menu + how to use them
- `shared-context/synthesis-style.md` — the rendering rules the synthesizer follows; edit this to change the digest's voice
- [`lyndonkl/claude`](https://github.com/lyndonkl/claude) — the agents + skills source repo; agent files document each pipeline stage in detail

---

## Recent digests

<!-- the agent appends one line here per run, newest first -->

_(none yet)_
