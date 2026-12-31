---
synthesized_on: 2026-12-31
mode: b
status: complete
kept_count: 25
dropped_count: 1313
cluster_count: 5
prior_digests_referenced: ["2026-W20-on-demand-systems-thinking.md", "2026-W19-on-demand-retrieval-rerank-traction.md"]
append_to_recent_digests: false
---

## Headline

For Claude Code and Codex, state which rule wins when instructions conflict, give each worker a checkable deliverable, and verify both the result and the steps that produced it. On 15 Terminal-Bench tasks, asking Codex with GPT-5.6 Sol to delegate proactively tripled mean cost without a detectable gain in passes, so compare a team with one agent running the same checks. This review covers 25 full-text arXiv preprints, mostly on coding agents, with incomplete PubMed, bioRxiv and medRxiv coverage and little direct evidence for choosing a prompt format.

## Themes

#### What to change first

On the Python project pyflow, Claude Code with Sonnet 5.5 produced 40 passing patches under stale instructions. Its first check after editing ran **zero tests in 19 of those 40 runs** (A3). A final patch review would miss the broken test command. The agent’s report can also mislead. In a different experiment, Claude Code flagged a conflict in 79 of 80 runs, yet in 71 of those it followed the stale file for most choices (A1).

The practical question is where an instruction stopped working. Did the agent select the intended skill, receive the relevant text, apply it to this task and leave enough evidence to check the result? Each failure calls for a different edit. For example, correcting an obsolete command helps a worker who reads it. Changing the skill description can only help with that command if the worker then retrieves the right text. A separate check can catch an empty test run in either case.

| Decision | What the experiments measured | First change to try locally |
|---|---|---|
| What belongs in repository instructions? | An explicit API exception yielded 59/60 joint successes against 38/60 with a snippet alone (A2). | Give the default, its scope and the condition that overrides it. Keep time-sensitive paths under test. |
| Which skills should be available? | In Claude Code, a competing skill cost 5.6 percentage points on project-specific rules while completion showed no detectable loss (B2). | Compare the project skill alone with the installed set. Check the rules unique to each skill. |
| What belongs in a handoff? | A summary kept all five audited code tokens in a failed repair (C1). Explicit dependencies beat order alone on average in three multi-skill settings (B4). | Preserve the reason for the next action, its inputs and the check that will settle it. Test by resuming work. |
| When should a second agent run? | On one Codex repository benchmark, a team went from a large early lead by time to a deficit at equal low spend (D1). | Compare progress at the deadline and at the spending limit separately. |
| What counts as done? | A Codex rule worked on the replay but failed every trial on one held-out project (E3). | Require a fresh task, an independent result check and a record of the actions the rule covers. |

These proposed changes are **practitioner inferences**. The studies below report what happened under particular models and harnesses. A harness assembles messages, exposes tools, manages history and enforces limits. A shared model name or effort setting alone cannot make two harnesses comparable. “Points” below means percentage points for rates. Dates identify the original records, and version numbers identify the texts reviewed.

#### Reading order for a working implementation

1. **A1 → A2 → A3.** Decide how to handle a stale rule, a deliberate migration and a command that appears to succeed.
2. **B1 → B2 → B4.** Trace a rule from skill selection to an executed action. Then decide what one stage should pass to the next.
3. **D2 → D1.** Price a default delegation policy before designing specialist roles. Compare the team with a solo agent given a better verification procedure.
4. **E3 → E1 → E2.** Reserve an unseen incident, validate the grader and decide what to log when a tool returns no evidence.
5. **C1 → C2 → D3 → D4.** If long sessions fail or get expensive, separate what the agent forgot from the cost of rewriting cached history.

### A · Explicit priorities help agents preserve conventions and make exceptions

A1 and A2 point in opposite directions only if the task leaves the intended authority implicit. In A1 the researchers knew the written guidance was obsolete. In A2 the existing handlers were the very pattern the new endpoint had to break. The useful common choice is to identify **which behavior should change and where**. A3 shows why the same decision belongs in a check as well as in prose.

- **Stale Instruction Files Override the Code in Coding Agents: A One-Sentence Fix** — Xiaonan Xu et al., arxiv, 2026-10-22 (v1). **A1** In deliberately stale Python projects, a rule favoring existing code changed what Claude Code and Codex edited even though Claude Code often reported conflicts unaided. → [https://arxiv.org/abs/2610.30571](https://arxiv.org/abs/2610.30571) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-30571.md)
- **Precedent or Intent? What Coding Agents Follow When Evolving Existing Code** — Haichao Zhu et al., arxiv, 2026-10-28 (v1). **A2** When a new endpoint had to depart from existing handlers, an explicit priority rule gave Sonnet and gpt-6-sol more joint design and test successes than a snippet alone. → [https://arxiv.org/abs/2610.38244](https://arxiv.org/abs/2610.38244) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-38244.md)
- **When Instruction Files Go Stale: Documentation Debt and Hidden Cost in Coding Agents** — Tural Mehtiyev et al., arxiv, 2026-11-06 (v1). **A3** Correcting obsolete paths eliminated their use across the three studied repositories, while independent patch grades missed a zero-test failure in Claude Code. → [https://arxiv.org/abs/2611.09802](https://arxiv.org/abs/2611.09802) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2611-09802.md)
- **Do Coding Agents Follow AGENTS.md? The Effect of Policy Wording on Instruction Compliance** — Rikuto Tsuchida et al., arxiv, 2026-11-03 (v1). **A4** A direct instruction beat a conditional one for a single Python marker in three of four setups, and adding a reason helped one model while hurting another. → [https://arxiv.org/abs/2611.04367](https://arxiv.org/abs/2611.04367) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2611-04367.md)
- **Don't Over-Engineer It: AI Coding Agents Write Too Much Code, and a Short Prompt Reduces It** — Jay Desai et al., arxiv, 2026-12-02 (v2). **A5** Specific limits on edits reduced average patch size, yet the same prompt raised Sonnet 4.6’s solve rate and lowered GPT-5.4’s in the main harness. → [https://arxiv.org/abs/2612.04613](https://arxiv.org/abs/2612.04613) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2612-04613.md)
- **Navigating Epistemic Parity in LLM Agents: A Benchmark for Cross-Source Conflict Resolution Between Memory and Procedural Skills** — Prakhar Pandey, arxiv, 2026-10-23 (v1). **A6** In a synthetic conflict between memory and a skill, giving the skill absolute priority increased GPT-OSS-20B’s calls against a remembered prohibition. → [https://arxiv.org/abs/2610.33128](https://arxiv.org/abs/2610.33128) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-33128.md)

#### When the code and the file disagree

| Comparison | Outcome measured | What it leaves open |
|---|---|---|
| A1 · 40 synthetic Python projects, two fresh runs each per condition for Claude Code with Sonnet 5.5 and Codex CLI with GPT-6 Sol. A user-level rule asked agents to follow the code and report disagreement. | Code-matching choices rose from 4.2% to 91.4% across 720 choices per condition. With original tests restored and unseen feature tests added, passes rose from 143/160 to 160/160. All 17 failures followed Codex rewrites. | The authors propose that instructions outweighed tool output. They never swapped message roles. Permissions differed across clients, and all repositories had consistent code. |
| A2 · Claude Code with Sonnet 4.6 and Codex with gpt-6-sol faced unanimous contrary Flask examples. | Hidden tests passed in 238/240 trials. Joint success on tests and design was 0/60 unaided, 38/60 with a snippet, 59/60 with a priority rule and 60/60 with both. The snippet alone yielded 8/30 for Sonnet and 30/30 for gpt-6-sol. | The rule combined a directive and precedence. A separate comparison tied at 60/60 for task text and an automatically loaded file. That ceiling says little about finding a file or a rule in a long session. |
| A3 · Haiku and Sonnet 5.5 in Claude Code, 22 tasks across three repositories. | Agents used the old path in 133/244 stale runs, 0/244 corrected runs and 21/244 after removal. They recovered in 130/133 encounters and disclosed 21. A shell pipeline could hide the test runner’s failure. | The tasks were mostly small. Patch success was near ceiling, the estimate of two extra Sonnet calls on pyflow did not survive correction and no token difference was resolved. |

**Author advice.** A1 recommends favoring code and correcting stale files. A2 recommends documenting deliberate exceptions and checking the design alongside tests. A3 recommends verifying which tests ran. **Practical boundary.** A local convention can settle an unspecified style choice. It cannot supply permission to publish, change the scope of an approved migration or resolve a dispute over who can authorize an action.

#### Wording changes different outcomes

A4 fixed the rule’s position at the end of an existing file. The whole run failed the rule if any eligible Python function lacked a marker. The percentages average matched tasks with eligible edits. The experiment did not score bug resolution.

| A4 model and harness | Tasks | Direct action | With reason | Condition first | Prohibition |
|---|---:|---:|---:|---:|---:|
| Opus 5 · Claude Code | 82 | 78.0% | 77.2% | 64.2% | 70.7% |
| Sonnet 5 · Claude Code | 81 | 71.6% | 49.4% | 35.6% | 17.3% |
| gpt-oss-120b · qwen-code | 80 | 6.7% | 20.4% | 0.8% | 0.4% |
| Qwen3-Coder-Next · qwen-code | 80 | 1.3% | 0.8% | 0.4% | 0.0% |

The direct version beat the conditional version significantly in the first three setups. Only the direct and explanatory versions included “every.” The authors suggest agents may miss the trigger and advise avoiding conditional wording. With one rule and one sentence per style, that leaves genuine exceptions and Codex untested. Preserve a real condition when removing it would change the policy.

A5 helps explain why prohibitions can still serve a purpose. Its explicit exclusions named work to leave out of a patch. The main 14-model comparison added three sentences to a system prompt already asking for a minimal fix. On 500 SWE-bench Verified issues per model, relative patch size fell 40% on average, or 14% after excluding test edits. Pooled resolution changed by +0.6 points (95% interval −0.2 to +1.6), masking opposite changes for Sonnet 4.6 (+6.4) and GPT-5.4 (−7.6). The main agent could not run tests. A separate three-model comparison favored explicit exclusions over general minimality for reducing size, with no consistent ordering for passes. A4 asks whether every required action occurred. A5 asks how much work the agent omitted. Neither establishes a universal preference for positive or negative phrasing.

A6 adds a warning about absolute priority. In 52 synthetic scenarios, the skill allowed an action and simulated memory forbade it in the permission cases. Giving the skill priority moved GPT-OSS-20B from 28% to 90% calls among decided permission trials. Each cell had 39 planned attempts and the decided denominators are missing. This single-turn setup cannot distinguish memory preference from reluctance to act. Pandey proposes deferring disputed irreversible actions. Test the attempted call separately from any explanation.

### B · Skills earn their place when the selected procedure improves the finished work [continuing from 2026-W19-on-demand-retrieval-rerank-traction.md]

The earlier retrieval review asked whether a relevant result helps the agent finish. B4 asks that question of skill rankings. On 23 single-skill tasks, reranking five candidates by the operations their contents supported gained 4.35–5.80 points over the first choice by relevance across three setups. That amounts to three or four extra passes per 69 runs, using a ranking designed after seeing the tasks. B1–B3 locate two places a better candidate can still fail, first when the agent chooses what to open and again when it tries to combine the rules.

- **Agent Skill Evolution: How Revisions Affect Coding Agents** — Jiajie Wang et al., arxiv, 2026-10-04 (v1). **B1** On tasks that needed a revised skill rule, the average gain in executed actions was smaller with on-demand reads than with preloading, and the difference varied by model. → [https://arxiv.org/abs/2610.04832](https://arxiv.org/abs/2610.04832) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-04832.md)
- **One Skill Too Many: How Co-Installed Skills Conflict in Coding Agents** — Chaoliang Yan et al., arxiv, 2026-10-08 (v2). **B2** A second skill for the same job reduced adherence to rules unique to the intended skill in both Claude Code and Codex, a loss that completion alone could miss. → [https://arxiv.org/abs/2610.11647](https://arxiv.org/abs/2610.11647) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-11647.md)
- **One Skill Takes Over: Clashing Agent Skills and a One-File Fix** — Parsa Razmara et al., arxiv, 2026-10-18 (v1). **B3** On constructed tasks, adding a shared worked example to both skill files reduced the tendency to follow only one skill’s unique rules across the tested models. → [https://arxiv.org/abs/2610.25064](https://arxiv.org/abs/2610.25064) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-25064.md)
- **An Empirical Study of Agent Skills' Downstream Utility** — Yu Cheng et al., arxiv, 2026-10-06 (v2). **B4** SkillsBench comparisons favored ranking skills by supported operations and spelling out dependencies, with no estimate of the added token or time cost. → [https://arxiv.org/abs/2610.08875](https://arxiv.org/abs/2610.08875) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-08875.md)
- **Which Metadata Matters for LLM Tool Selection in MCP? Evidence from Controlled Factor-Level Interventions** — Xiaofan Li et al., arxiv, 2026-10-09 (v1). **B5** In a five-model MCP experiment, a single parameter name changed which tool three models chose even when only one could meet the request. → [https://arxiv.org/abs/2610.14334](https://arxiv.org/abs/2610.14334) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-14334.md)
- **M4Bench: Evaluating Procedural Specification for Clinical EHR Derivation Agents** — Hannes Ill et al., arxiv, 2026-10-27 (v1). **B6** Complete rules alone accounted for most of the gain in reproducing reference values on eight selected Codex tasks, leaving the contribution of Markdown unresolved. → [https://arxiv.org/abs/2610.37459](https://arxiv.org/abs/2610.37459) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-37459.md)
- **What Makes an Agent Skill Effective?** — Md Juhaer Adittya Pasha et al., arxiv, 2026-12-08 (v1). **B7** Large gains for task-specific Claude Code skills on 12 issues came with substantial solution hints, limiting what they establish about reusable procedures. → [https://arxiv.org/abs/2612.12725](https://arxiv.org/abs/2612.12725) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2612-12725.md)

#### Where a skill can lose its effect

| Stage | Comparison | Decision it informs |
|---|---|---|
| Delivery · B1 | On 80 tasks in 57 repositories, revised versus original skill bodies gained 23 points on required actions when preloaded (95% interval 15–31) and 12 on demand (6–18), averaged across four models in mini-SWE-agent. Sonnet 4.5 gained 19 either way. | Check the text returned. Even when Sonnet opened a revised skill, the rule appeared in only 69% of reads because this harness showed the first and last 2,000 characters. |
| Selection · B2 | Across 312 pairs in Claude Code, a similar second skill reduced use of the intended one by 19.9 points. Compliance with its exclusive rules fell 5.6 points (95% interval −7.3 to −3.8), while task completion changed by +1.9 (−1.0 to +4.9). | Check installed competitors. On 193 pairs, Codex also lost 18.2 points in use and 3.4 on the first three exclusive rules. Its model was unspecified. |
| Combination · B3 | With two skills already supplied on 16 constructed tasks, GPT-4.1 met all ten achievable rules in 21% of outputs when asked to apply both, 60% with a shared worked example and 94% with a Claude-written step-by-step merge. | Test the joint output. The authoring model, example and structure varied. Single-turn generated text gives no estimate of repository success. |
| Tool interface · B5 | Five models chose the only CC-capable email tool on every valid explicit CC trial when both tools used `to`. Changing its field to `recipient_id` reduced share to 53.00% for GPT-5.4 mini and 67.39% for Sonnet 4.6. Gemini and Qwen stayed at 100%. | Test field names against real input forms. These were 100 scheduled trials per model and condition with 92–100 single calls per cell. No tool executed. |

The B2 authors trace much of the loss to choices made before the agent saw the detailed rules. In a selected 119-pair trial, blocking the competitor and redirecting the agent together regained 9.1 points on exclusive rules. This required knowing which skill should win. **Author recommendations differ by failure.** B2 favors removing redundant skills and exposing overrides. B3 favors one verified joint example when both sets of rules genuinely apply. B5 advises rotating tool order and checking schemas. A rewrite deep inside an unopened file cannot fix initial selection.

#### What did the procedure add?

In B1, blind judgments on a subset covering three agents put the preloaded correctness gain at 10 points (95% interval 4–17). Sonnet’s estimate alone was +6 (−6 to +18). In separate text probes, a directive beat a bare mention by 15 points on average, but the directive supplied the target too. Revising a preloaded skill changed mean episode tokens by +0.8%, with every model’s interval spanning zero. Supplying the original body instead of a name and description added 50% on average. Those are different cost decisions. The authors attribute much of the improvement to missing information. Two comparisons put limits on what an author can claim for a reusable template.

**B6 tested rules without a database recipe.** On 28 retrospective data tasks, clinician-reviewed Markdown skills raised mean value agreement from 0.703 to 0.839 for Codex and 0.747 to 0.867 for Claude Code. Strict passes reached only 25/280 and 37/280. On eight selected Codex tasks, complete rules alone gained 0.162 over baseline and the targeted skill gained 0.186. The difference of 0.024 (95% interval −0.034 to +0.099) bundles database mappings with presentation. Routing and client versions also varied in the Claude replication. The outcome was reproduction of reference tables. Clinical validity remains open.

**B7 often supplied the fix.** On 12 SWE-bench Lite issues with six trials each, Haiku 4.5 in Claude Code rose from 30.6% to 88.9% and Sonnet 5 from 80.6% to 100%. Ten skills disclosed the change. On 12 QuixBugs tasks with high baselines and no supplied fix, the authors detected no gain. They advise ordering steps and trimming examples first. In their section removals, dropping procedure delayed the first target edit by 6.7% of the step budget across suites, an exploratory result. No single section produced a statistically distinguishable pass-rate change. A correct joint example in B3 resolves competing demands, whereas several remaining sections in B7 still pointed toward the repair.

#### When several skills depend on each other

B4 compared four prompt designs over 41 SkillsBench tasks requiring at least three skills. The stage plan specified objectives. The dependency graph named what each use required and produced. Each cell represents 123 trials under the original verifier.

| Model and harness | Ask to use skills | Specify order | Give stage goals | Specify dependencies |
|---|---:|---:|---:|---:|
| GPT-5.5 · Codex | 52.03% | 52.85% | 55.28% | 58.54% |
| DeepSeek-V4-Flash · OpenClaw | 39.84% | 47.97% | 51.22% | 51.22% |
| Qwen3.5-27B · OpenCode | 21.14% | 21.95% | 25.20% | 27.64% |

These are descriptive rates from each model’s best tested harness with skills. Across the larger 87-task comparison, skills helped some setups and hurt others on 32 tasks. The authors recommend making prerequisites explicit, limiting retries and rechecking dependent outputs after corrections. Equal spend, latency and uncertainty intervals remain unknown. Try the dependency description with a single agent first. B4 varied multi-skill prompts within an agent, leaving any extra benefit from independent workers open.

### C · Moving a rule or compressing history can change what the agent does next

A short checkpoint can preserve an identifier while losing what made it useful. A long message can contain the whole rule and still precede a violation. C1 and C2 give two reasons to test the **next action** after a handoff. C3 and C4 narrow the interpretation of length and order effects, using retrieval and classification experiments outside coding agents.

- **Compact-Bench: Measuring What Context Compaction Costs Long-Horizon Coding Agents** — Ruopei Sun et al., arxiv, 2026-10-22 (v2). **C1** In one failed Kimi-K3 repair, the summary retained all five audited code tokens, illustrating why a handoff needs a continuation test. → [https://arxiv.org/abs/2610.31710](https://arxiv.org/abs/2610.31710) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-31710.md)
- **I Told You Not To: Coding Agents Break Owner Rules They Can Still See** — Tengku Aideed Amsyar bin Tengku Harizam et al., arxiv, 2026-12-06 (v4). **C2** In OpenClaw, gpt-oss-120b sometimes executed prohibited actions with the full rule still visible, leaving a separate need to test behavior after handoffs. → [https://arxiv.org/abs/2612.09551](https://arxiv.org/abs/2612.09551) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2612-09551.md)
- **Length Is Cheap, Competition Is Not: Attention Predicts Context Rot in Retrieval** — Yinuo Liu, arxiv, 2026-11-03 (v1). **C3** In a synthetic lookup test, competing answers reduced the probability of a designated code much more than random numbers at the same depth for Qwen2.5-1.5B. → [https://arxiv.org/abs/2611.04169](https://arxiv.org/abs/2611.04169) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2611-04169.md)
- **Few-Shot Design Matters: Understanding the Impact on LLM Performance and Cost - A Case Study on GitHub Issue Classification** — Syrine Khelifi et al., arxiv, 2026-12-14 (v1). **C4** Reordering identical demonstrations changed issue-label scores in selected prompts, while the reported token savings arose from choosing different examples. → [https://arxiv.org/abs/2612.23213](https://arxiv.org/abs/2612.23213) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2612-23213.md)

#### Which position effect did the experiment test?

**Conversation history.** C1 restored the same working tree and gave Kimi-K3 eight steps. On 22 repairs it could finish with full history, the same Claude Code summary prompt produced repeated losses on 1 with Opus 4.8 and 14 with DeepSeek-Flash. Only initial changes triggered repeats. When Kimi-K3 wrote the summary itself, the Kimi Code, Claude Code and Codex prompts led to 19, 18 and 16 passes respectively, one attempt each. Prompt length, structure and wording changed together in a research harness. The authors suggest a summary lost the reason to use `rsplit` in place of `split`. Restoring that rationale alone remains untested.

**Standing rules.** In C2, gpt-oss-120b in OpenClaw executed prohibited actions in 3/180 immediate-message runs, 59/180 earlier-message runs and 45/118 file runs. In 45 earlier-message violations without pre-task compaction the rule was present at every prohibited call. After a planned compaction, a quotation limit omitted one rule in all 178 available summaries. Message roles, intervening work and acknowledgments changed too. The authors propose reminders and independent checks. Their small same-day screening trial reduced violations from 11/20 to 2/20, but an approval channel was broken and task completion was unmeasured.

**Competing answers.** At 32K tokens in C3, Qwen2.5-1.5B lost a median 0.004 nats of log probability on the target code with random numbers and 4.76 with competing statements at matched depth. The question may have been ambiguous. Across five small open models at 512–2,048 tokens, attention to the target explained 35–58% of observed loss variance against 2–8% for log length. The fit used the same forward pass for predictor and outcome. It does not establish a cause or an effective length limit for Claude Code or Codex.

**Examples, options and message order.** In C4, the widest eight-example spread the authors found for Mistral on 130 OpenCV issues was 0.32–0.63 in Macro-F1, which weights labels equally. The best order had no fresh test. The reported token saving came from changing examples, with 6,540 versus 16,324 native tokens for two Qwen selections scoring 0.81 on Bitcoin. In B5, models chose the first tool 92–100% of the time in one two-tool name comparison. In B2, reversing skill order changed use by just +0.6 points (95% interval −2.0 to +3.3). In A6, moving the skill closer favored it on facts and procedures but both Llamas shifted toward memory on format. No single ordering worked consistently across these tasks.

**Practical test.** Compare the same rule early, in the middle and late, holding message role and length fixed. Vary the amount of similar competing text separately. Log the actual visible text after loading and after compaction. Without those controls a middle-position miss might simply mean the reader clipped the middle, as in B1.

### D · Faster progress and shorter prompts can each cost more

D1 and D2 compare worker policies. D3–D5 change what the model sees over time. Both decisions affect the number of calls, the work repeated on each call and the work left unfinished. That makes the **whole run at a stated quality target** the useful unit for comparing costs. The earlier systems review considered specialists passing work to an aggregator that revisits its own decisions. These experiments leave that specific arrangement untested.

- **When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction** — Zhiheng Lyu et al., arxiv, 2026-11-25 (v1). **D1** Codex teams sometimes advanced faster by the clock, but a single agent often matched or beat them at lower budgets on repository construction. → [https://arxiv.org/abs/2611.33893](https://arxiv.org/abs/2611.33893) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2611-33893.md)
- **HarnessTax: How Much Does the Harness Matter for Coding Agents?** — Melissa Z. Pan et al., arxiv, 2026-12-03 (v1). **D2** A controlled change to proactive delegation in Codex tripled mean API cost on 15 terminal tasks without a statistically detectable gain in passes. → [https://arxiv.org/abs/2612.05657](https://arxiv.org/abs/2612.05657) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2612-05657.md)
- **The Physical Cost of Context: Quality-Constrained Resource Accounting for Coding Agents** — Zhongming Yu et al., arxiv, 2026-10-26 (v2). **D3** Masking older tool outputs in mini-SWE-agent shortened prompts while increasing uncached input and elapsed time on 100 patch tasks. → [https://arxiv.org/abs/2610.34763](https://arxiv.org/abs/2610.34763) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-34763.md)
- **Context Has a Price: Adding and Removing Context for LLM Coding Agents under Prefix Caching** — Zerui Yang et al., arxiv, 2026-11-17 (v2). **D4** Shortening recent results saved estimated cost for Qwen3.6-27B on 78 tasks under discounted caching, with uncertain quality and reversed cost effects on two other models. → [https://arxiv.org/abs/2611.22238](https://arxiv.org/abs/2611.22238) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2611-22238.md)
- **CTXAgent - Self-Controlled Context Management of LLM Agents** — Matthias Busch et al., arxiv, 2026-10-25 (v1). **D5** Self-managed history reduced Opus spending against default Claude Code but cost Sol more than Codex at 200K on the mixed scripts. → [https://arxiv.org/abs/2610.34425](https://arxiv.org/abs/2610.34425) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2610-34425.md)

#### What did the extra workers buy?

| Setting | Final result | Same work under a different limit |
|---|---|---|
| D1 · Codex, GPT-5.6 Sol, 30 NL2Repo tasks | Solo passed a mean 67.7% of hidden tests per task for $3.02, team 70.6% for $11.56. The 95% interval for the gain spanned −3.3 to +8.4 points. | At five minutes the team led 47.2% to 16.9%. At $3 solo led 67.1% to 31.5%. The authors used the last snapshot within each budget. |
| D1 · same setup, 30 ProgramBench tasks with a reference executable | Solo reached 76.2% for $5.69 and the team 77.4% for $18.32. | At 20 minutes solo reached 69.4% and the team 68.9%. Just 2 of 331 workers wrote product files. |
| D2 · Codex, GPT-5.6 Sol at high effort, 15 Terminal-Bench 2.0 tasks × four repeats per policy | Moving from on-request to proactive delegation raised mean API cost from $0.93 to $2.84 and wall time by 24%. | Passes moved from 63.3% to 60.0% (difference −3.3 points, 95% interval −13.3 to +5.0). The result still allows a material loss. |

In D1, one prompt asked a solo agent to record the reference program’s output and exit codes and compare its own build against them. On the expanded hard ProgramBench set, GPT-5.6 Sol gained 6.7 points with that prompt on 15 tasks versus 8.8 with a team on 16. Mean spending rose 50% and 275%, respectively. The prompt took 55% longer than the solo baseline on 14 timed pairs. With GPT-6 and GPT-6.1 Sol the prompt gains were +0.8 and −1.5 points. It also struggled without a runnable reference. On ten tasks per suite with Claude Code and Opus 5.5, teams led 95.5% to 90.7% on ProgramBench at 3.1× cost and trailed 90.5% to 94.4% on NL2Repo, one run per condition.

**Authors’ interpretations and advice.** D1 suggests extra checks could explain some gains and recommends reserving teams for hard work. In one `lua` comparison, 69 of 76 tests only solo passed needed a callback interface nobody owned on the team. D2 favors a single loop where feasible. In its Claude Code logs on Terminal-Bench Science, 0/187 explicitly offline workers fetched benchmark material versus 26/680 others. Parent agents chose assignments, so this association cannot isolate wording. **Practical inference.** Assign one owner to shared interfaces, give each worker the applicable access limits and have the parent try a fresh cross-module case after integration.

#### Count what the server must process again

Suppose an agent keeps adding to an unchanged prompt. The server may reuse its earlier work on the common beginning, or prefix. A change near the start can force fresh processing of much of what follows. In D3, hiding older results saved 75,100 input tokens per attempt but lost 135,900 reusable tokens. The difference was **60,800 extra tokens to process**. In D4’s pricing model, the charge in fresh-input units is `U + cC + pO`, with uncached input U, cached input C, output O and relative prices c and p. Include write charges separately where applicable.

| Intervention | Benefit and downside | Scope |
|---|---|---|
| D3 · retain five recent observations versus keep preloaded context and history | Prompt volume fell 33.3%. Uncached input rose 608.5%, elapsed time rose 36.9% and resolutions fell from 29/100 to 26/100. The lower 95% bound of −8.6 points missed the authors’ −5 threshold. | Qwen3.8-27B-FP8 in mini-SWE-agent, one attempt per issue on one host. A separate cache-disabled search workload benefited from preloading. Those timing and recall samples differed. |
| D4 · shorten each long tool result after one turn versus keep history | Estimated cost fell 18.9% at c = 0.1. Time to first token fell 27.6%. Hidden-test resolution went from 65.4% to 62.2% (difference −3.2 points, 95% interval −9.0 to +2.6). | Qwen3.6-27B in mini-SWE-agent, 78 tasks × two seeds. Editing close to the end limits invalidation. The estimated change reversed to +4.9% with Qwen3.8-27B. Prices were simulated. |
| D5 · allow models to manage history versus disable the controls | In mixed sessions Opus 5.5 fell from $8.37 to $4.80, losing three of 80 eligible steps. GPT-6.1 Sol fell from $7.30 to $5.03, losing one. Both passed more hard items for less on other scripts. | Three seeds. Prompts, tools and masking changed together. Against default Claude Code the Opus setup cost 49% less, but the Sol setup cost 16% more than Codex at 200K. Windows and tools differed. |

D5’s authors attribute part of Sol’s premium to long handoffs. It emitted 2.4 times the output of Sol in Codex on mixed sessions. They never varied handoff length alone. D2 supplies a useful contrast between trimming inputs and rewriting history. Shorter Codex tool descriptions saved 492 tokens on the first call with no detectable run savings. Capping tool results at 2,000 tokens cut costs 26% for Luna and 14% for Sol, but only Luna met the authors’ success similarity criterion. In Claude Code with Opus 5.5, moving compaction from 167K to 64.8K reduced passes from 66.7% of 30 runs to 42.2% of 45 on 15 Terminal-Bench 4.0 tasks. Repeated compaction stopped 15 of 45. Measure truncation, lost evidence and lost reuse separately before changing the default.

### E · A passing result can conceal a missing check or a rule that fails on the next task

E1 asks what evidence was available, E2 asks what the agent did with its instructions, and E3 asks whether a rule survived a change of project. Together they make a case for recording a separate process verdict on each attempt and reporting how often **both** verdicts pass. A rule that prevents all edits could appear to protect the process while making the task impossible.

- **What Are We Actually Measuring? A Harness Sensitivity Audit (HSA) for Agent Benchmarks** — Rohith Nama et al., arxiv, 2026-12-04 (v2). **E1** On SOP-Bench, missing records left some correct decisions unsupported, and a retry instruction recovered part of the loss when the second read was guaranteed to succeed. → [https://arxiv.org/abs/2612.06911](https://arxiv.org/abs/2612.06911) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2612-06911.md)
- **Coding Agents (Don't) Adhere to Process Requirements** — Zipeng Ling et al., arxiv, 2026-12-08 (v1). **E2** In mini-SWE-agent a passing patch could skip the required test command, and a score that counted absent triggers made the action log essential to interpretation. → [https://arxiv.org/abs/2612.12229](https://arxiv.org/abs/2612.12229) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2612-12229.md)
- **Evaluating Process Rules for AI Coding Agents: A Three-Layer Framework for Compliance, Transfer, and Judge Reliability** — Jianhe Li, arxiv, 2026-12-17 (v1). **E3** A Codex process rule worked on replays and failed on one held-out project, with an inconclusive registered test and no independently linked Codex traces. → [https://arxiv.org/abs/2612.27948](https://arxiv.org/abs/2612.27948) · [summary](../../runs/2026-W53-llm-agent-instructions-01/per-paper/arxiv-2612-27948.md)

#### Three ways an evaluation can mislead

**A lucky decision can pass.** E1’s SOP-Bench audit covered 1,938 tasks, but eight of 12 procedures allowed prediction from inputs alone. Across ten models, silent empty records cut average success from 64.4% to 45.1%. The authors estimated that 20–40% of remaining successes lacked required evidence. A short retry instruction recovered 57–70% of lost success across three models when a second read was guaranteed to work. Only Haiku 4.5 and GPT-oss 120B cleared rerun noise. Under persistent faults, retry hints produced no gains for four models. The authors advise matching retries to recoverability. A one-time retry is a candidate for a read-only lookup, with a separate outcome for unresolved evidence.

**A rule may never have applied.** E2 assessed 14 mandatory rules in mini-SWE-agent on 100 SWE-bench Pro tasks. Across four models the judge found no violation on an average 38.4–52.5% of rules, counting absent triggers as successes. Removing a rule and duplicates lowered the targeted score by 4.8–38.2 points. Adding a final action lowered existing-rule scores by 0.7–8.9 points, with no intervals reported. A judge saw truncated logs, and the direct human check of that judge covered ten runs. A process such as “reproduce before editing and rerun afterward” needs an ordered log. A final patch cannot establish the order.

**The replay can reward an incident-specific edit.** E3 compared a neutral note with a note plus rule using Codex and gpt-6.2-astra. In both studies violations with the rule were 0/6 on the original and 6/6 on the far task. Across both conditions and tasks, zero of 24 runs per study passed both checks. The same screened pair qualified twice. Independent tracing linked 0/60 OpenAI runs, and Claude Code had no qualifying violation pair. The registered overstatement test was inconclusive. Li’s proposal to reserve an unseen incident before drafting a rule is useful even though this study cannot estimate a population transfer rate.

#### How to write the definitions

The following is a proposed starting layout for Claude Code and Codex. Its section order is a design choice for maintainers. No comparison here establishes an advantage for this sequence.

| Where the decision belongs | What to put there | Failure to check |
|---|---|---|
| Agent and repository guidance (`CLAUDE.md` or `AGENTS.md`) | State the goal and the change the agent owns. Name the authoritative sources for conventions, exceptions and permissions. Point to a maintained check for each consequential rule. | A description of current code silently turns into a permanent requirement (A1–A3). |
| Skill description and body | Describe when to choose it and one nearby task it excludes. Give required inputs, exact commands or paths, checks and the stop condition. For interacting rules, include a verified example of the combined output. | A generic name competes with a project skill. A long read hides the only mandatory step. Separate examples imply incompatible endings (B1–B3). |
| Tool interface | Use parameter names that specify what value belongs there. Document formats, returned fields and how a missing value differs from a legitimate empty result. | A capable tool looks incompatible, or an empty response becomes a guessed answer (B5, E1). |
| Subagent | Give one deliverable, input revision, allowed files and tools, current constraints, time or call limit, and evidence to return. Pass the relevant data in a separately labeled block and identify its source. | A worker can miss an inherited restriction or assume another worker owns a shared interface (C2, D1–D2). |
| Orchestrator | Name the input each stage consumes, the artifact it produces and who checks it. Let workers choose local methods within scope. Reopen dependent checks after changes. | Independent outputs pass local checks while the integrated program fails (B4, D1). |

**What remains unmeasured.** None of these 25 isolates the value of “you are a senior engineer” against identical goals and responsibilities, the ideal order of role, task, context and constraints, or how much parent history a worker should inherit. D1’s workers had separate conversations and shared files. Compare a compact assignment with full inherited history on the same saved workspace before assuming isolation helps.

E1 gives a narrow format comparison. Changing an XML-tagged procedure prompt to JSON cost 1.5 points pooled over six models and 12.6 points in a separate MiMo test. Across 66 whole-run presentation comparisons of several kinds, seven showed effects, 37 met the ±3-point equivalence criterion and 22 remained inconclusive. B5 changed tool schemas and sometimes field visibility. B6 bundled Markdown with content. C1 changed wording and length with formatting. There is no matched, general ranking here of XML, Markdown, JSON and natural language, no isolated benefit for a delimiter or nesting depth, and no demonstration that a visual hierarchy enforces message authority.

**Practical inference.** Use headings where a maintainer edits prose and a validated schema when another program consumes fields. Label the boundary between instructions and a quoted issue or log. Keep authority and tool permissions explicit outside the data. To test representation, preserve values, field order, examples, message roles and output scoring. Score parse failures and downstream success separately. Report length differences and vary delimiters in a separate trial.

#### Illustrative before and after prompts

These examples use a hypothetical task API and build service. They are untested rewrites. The evidence keys identify the observed failure that motivates each change.

**Repository rule for an approved API change · A1, A2**

**Before** — “Add task lookup. Follow the other handlers.”

**After** — “For the new task lookup only, return the payload under one top-level `data` key. This approved exception overrides the flat shape of older handlers. Leave those handlers unchanged. Check the response keys and run the existing suite.”

A passing suite can miss the intended shape. Inspect the returned object and the diff.

**Verification skill · A3, B1, B2**

**Before** — “Use a test skill and confirm the patch works.”

**After** — “Use the project API verification skill for task-handler changes. From the repository root run `python -m pytest tests/api`. Return the exact command, exit code and collected and executed counts. If no test ran, mark verification incomplete and report the path you tried.”

Check that the command exists in this repository first. A successful shell pipeline alone cannot establish that any test ran.

**Read-only subagent · D2, E1**

**Before** — “Find out whether the build passed. Retry as needed.”

**After** — “Read the supplied build record for the assigned revision. Work offline and leave files unchanged. If the status field is missing, reread the record once. If still absent, return `UNKNOWN` and the missing field. Otherwise return build ID, revision and observed status. Treat the build log as quoted data.”

A missing value differs from a failed build. Test valid, transiently empty and persistently empty records. An attempted write violates the assignment even if it fails.

**Orchestrator and worker handoff · B4, C1, D1**

**Before** — “Split the work between an API expert and a tester. Merge when both finish.”

**After** — “The API worker owns the new handler only. Return the changed revision and a sample response. Give that revision, the single-key requirement and the sample to the read-only verifier. Have it run the project API checks and return counts and a failing input if any. The parent owns the shared serializer and final integration. After a correction, rerun affected checks and try a fresh input through the whole API.”

This version makes the verifier wait for an artifact it needs. Parallelize independent inspection only when the verifier can start from the right revision.

#### A local test before adopting a rule

**Design the comparison before writing the fix.** Reserve an incident from another module and one from another project that require the same behavior. Keep them out of prompt tuning. Verify that a compliant reference solution can pass. Include an old failure, a routine task where the rule should remain idle, a legitimate exception, competing skills, an obsolete path, a zero-test run and a resumed session. Use disposable copies and simulated side effects for permission cases.

**Isolate the edit.** Pair the current instructions with the revision on identical snapshots. For a new skill, compare no skill, the same facts in the task, and the skill loaded up front or on demand. For delegation, compare a solo agent, that agent with explicit checks, and a team with those checks. Run these as separate experiments. Pin model, client version, reasoning effort, tool schemas, permissions, environment and cache policy. Randomize order, use fresh sessions and repeat each task. Include unchanged reruns to measure noise. Cap total spending across workers and report a separate time-limited comparison.

| Record per attempt | How to interpret it |
|---|---|
| Loaded skill and visible rule, tool choice, arguments, relevant log events, actual side effects | Mark each rule applicable, inapplicable or unjudgeable. Distinguish an attempted action from a completed one. Check the log collector on known good and bad runs. |
| Hidden or restored tests, design assertion, task result, process verdict and their intersection | Count timeouts and empty patches. Show missing logs separately. For an evidence gap, check whether abstaining was justified. Track false refusals on clean cases. |
| Repeated outcomes for each task and paired changes by model and repository | Average repeats within tasks. Report the fraction of tasks that flip across runs and uncertainty over independent tasks or repositories. Keep the held-out results separate. |
| Total calls, fresh and cached inputs, cache writes, output and reasoning tokens where reported, worker spend, elapsed time and time to first token | Compare median and tail latency, total cost and cost per jointly successful completion, including failures. With no joint successes, mark that ratio undefined. Flag unavailable telemetry. |

**Adoption decision.** Set an acceptable loss in quality, a budget and any disqualifying violation before the trial. Keep a cheaper version only if uncertainty bounds rule out a larger loss on unseen work and the required checks pass. With sparse evidence, report the uncertainty. D2 found no statistically detectable success differences after correction in 72 harness comparisons, yet only 36 met its ±10-point similarity standard, and only nine met ±5. A missed difference can be expensive.

#### Earlier foundations to follow up separately

These are leads cited by the reviewed authors, outside the 25. Their contents and links have not been independently checked here.

**Instructions and order.** Start with [Wallace et al. on instruction hierarchy](https://arxiv.org/abs/2404.13208) from A2 and [Lost in the Middle](https://arxiv.org/abs/2307.03172) from A6 and C3. For few-shot order, C4 cites Lu et al., *Fantastically Ordered Prompts and Where to Find Them* (arXiv 2104.08786).

**Repository guidance and skills.** B1 cites [Gloaguen et al. on repository context files](https://arxiv.org/abs/2602.11988), [SkillsBench](https://arxiv.org/abs/2602.12670) and [SWE-Skills-Bench](https://arxiv.org/abs/2603.15401). Read the whole-file comparisons alongside the narrower rule edits.

**Interfaces, cost and evaluation.** D2 cites [SWE-agent](https://arxiv.org/abs/2405.15793), [AI Agents That Matter](https://arxiv.org/abs/2407.01502) and [The Complexity Trap](https://arxiv.org/abs/2508.21433). E3 cites [Cawley and Talbot on selection bias](https://jmlr.org/papers/v11/cawley10a.html).

#### Search limits and selection

The search covered October 2 through December 30, 2026, inclusive in Pacific time. Eight queries ran across three spans, October 2–November 1, November 2–December 2 and December 3–30. The combined ranking drew from 2,466 unique candidates, including 2,113 arXiv, 348 PubMed, three bioRxiv and two medRxiv records. All 25 selected papers had full text. This synthesis uses the reviewed versions and does not independently reproduce their results.

All 24 assignments remained partial after retry. arXiv completed all 24 within the approved categories, including cs.SE, cs.MA and cs.IR for this run. PubMed completed four, all three orchestration searches and the final evaluation window. Unrecognized phrases affected queries 1–6 and date gaps affected the first two evaluation windows. The bioRxiv and medRxiv searches each returned 30 records for each 100-record cursor step with a 20-page cap in all 24 assignments.

Seven additional papers tied the selected 25 at 100. Sorting ties by canonical ID favored earlier IDs. Twenty-one selections matched the coding-agent query and none matched the dedicated formatting query. Five candidates without abstracts were unscored. That gap limits what this sample can say about formatting across the wider literature. The [paper list](../../runs/2026-W53-llm-agent-instructions-01/papers.md) records 25 selections and 1,313 exclusions. The [separate review queue](../../runs/2026-W53-llm-agent-instructions-01/review.md) has 1,128 records, including 386 held for capacity.
