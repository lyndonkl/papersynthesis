# Papers held for review

These 1,128 candidates received individual first readings. The digest draws only on the 25 selected papers. Of the candidates listed here, 386 met the selection threshold but fell outside the cap. Seven of those tied at 100 with all 25 selected papers. The canonical ID broke those ties, favoring earlier arXiv identifiers. Five records lacked an abstract and have no score.

Scores reflect literal term match (45%), alignment with the research questions and evidence criteria (45%) and prior coverage (10%). A score measures fit for this review. Validity requires a separate assessment. Evidence requirements apply before the threshold. A paper can match more than one query.

Each title links to the source. The ID links to its first reading. Match codes refer to the [approved queries](#approved-searches). The letters a, b and c correspond to October 2–November 1, November 2–December 2 and December 3–30, 2026. The local file `queries.json` records coverage limits for each assignment.

[Papers selected and excluded](papers.md) · The complete decision record stays local in `papers.json`.

## Approved searches

- **q1** · `"prompt engineering" OR "system prompt" OR "role prompting" OR "prompt structure" OR "prompt design" OR "instruction ordering"`
- **q2** · `"prompt format" OR "prompt formatting" OR "structured prompting" OR "prompt delimiters" OR "XML prompting" OR "JSON prompting" OR "Markdown prompting"`
- **q3** · `"lost in the middle" OR "positional bias" OR "context utilization" OR "long-context retrieval" OR "irrelevant context" OR "effective context length" OR "context rot"`
- **q4** · `"context engineering" OR "context management" OR "context compression" OR "context selection" OR "progressive disclosure" OR "agent memory"`
- **q5** · `"instruction hierarchy" OR "conflicting instructions" OR "negative instructions" OR "instruction specificity" OR "few-shot prompting" OR "demonstration selection"`
- **q6** · `"coding agents" OR "agent skills" OR "tool selection" OR "tool descriptions" OR "AGENTS.md" OR "CLAUDE.md" OR "Claude Code" OR "OpenAI Codex"`
- **q7** · `"agent orchestration" OR "agent delegation" OR "subagents" OR "sub-agents" OR "multi-agent collaboration" OR "agent communication" OR "agentic workflows"`
- **q8** · `"prompt sensitivity" OR "prompt robustness" OR "prompt evaluation" OR "agent evaluation" OR "agent benchmarks" OR "agent reliability"`

[Research digest and search limits](../../paper-synthesizer/digests/2026-W53-llm-agent-instructions-01.md#search-limits-and-selection)

## Held for capacity at the top score

- **100** · [arxiv:2612.30161](extractions/2026-W53/arxiv-2612-30161.md) · [GateTree: Gated Context Sharing for Adaptive Multi-Agent Collaboration](https://arxiv.org/abs/2612.30161) · q4c, q7c  
  Outside the top 25 after score and ID sorting. Explicit sharing ablation, context density and verification targets on SWE-bench Pro, HLE and GAIA2.

- **100** · [arxiv:2612.31933](extractions/2026-W53/arxiv-2612-31933.md) · [The Verification-Stopping Asymmetry in Long-Horizon Coding Agents: A Longitudinal Single-Practitioner Multi-Agent Field Study and Controlled Multi-Repository Agent Ablation](https://arxiv.org/abs/2612.31933) · q6c  
  Outside the top 25 after score and ID sorting. Controlled runs investigate persistent constraints and stopping versus verification behavior.

- **100** · [arxiv:2612.33345](extractions/2026-W53/arxiv-2612-33345.md) · [Same Code, Different Behavior: A Controlled Mutation Study of Code--Documentation Inconsistency in Coding Agents](https://arxiv.org/abs/2612.33345) · q6c  
  Outside the top 25 after score and ID sorting. Controlled changes to documentation while holding code fixed, measuring action and outcome differences.

- **100** · [arxiv:2612.33355](extractions/2026-W53/arxiv-2612-33355.md) · [Same Stale Fact, Different Carrier: Where Outdated Repository Context Misleads Coding Agents](https://arxiv.org/abs/2612.33355) · q1c, q6c  
  Outside the top 25 after score and ID sorting. A stale fact in different repository locations, with accurate and absent controls and three models.

- **100** · [arxiv:2612.34047](extractions/2026-W53/arxiv-2612-34047.md) · [Do LLMs and Coding Agents Know What to Ignore? An Empirical Study of Restricted and Outdated Information](https://arxiv.org/abs/2612.34047) · q6c  
  Outside the top 25 after score and ID sorting. Explicit exclusion of otherwise available test evidence tested across agents and contexts.

- **100** · [arxiv:2612.36177](extractions/2026-W53/arxiv-2612-36177.md) · [Rewriting Their Own Rules: Verifier Signals and Specification Violations in Self-Improving LLM Agents](https://arxiv.org/abs/2612.36177) · q1c, q6c  
  Outside the top 25 after score and ID sorting. Verifier swaps and deletion of a prohibition with held-out behavior and cross-model checks.

- **100** · [arxiv:2612.41716](extractions/2026-W53/arxiv-2612-41716.md) · [Solo or Spawn: Do Coding Agents Delegate When It Pays Off?](https://arxiv.org/abs/2612.41716) · q6c, q7c  
  Outside the top 25 after score and ID sorting. Same-model comparison of autonomous delegation, a fixed split and solo execution on 15 CI repairs.

## Held for capacity below the top score

- **86.5** · [PMID:42037078](extractions/2026-W53/pmid-42037078.md) · [Prognostic Prediction of Avulsed Permanent Teeth Using Conversational AI Models Versus Expert Dentists: Influence of Prompt Structure and Temporal Stability.](https://pubmed.ncbi.nlm.nih.gov/42037078/) · q1b, q2b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Formatting identical dental cases differently changed how closely model prognoses matched expert assessments.

- **86.5** · [PMID:42349677](extractions/2026-W53/pmid-42349677.md) · [Generative artificial intelligence and prompt engineering in asthma-related settings.](https://pubmed.ncbi.nlm.nih.gov/42349677/) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The overview maps prompt components and question formats to documentation, education and reasoning tasks in asthma care.

- **86.5** · [PMID:42706372](extractions/2026-W53/pmid-42706372.md) · [Atherosclerosis prediction with large language models via prompt engineering.](https://pubmed.ncbi.nlm.nih.gov/42706372/) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Selecting similar cases improved one model’s prediction of a vascular risk indicator compared with randomly chosen examples.

- **86.5** · [PMID:42784931](extractions/2026-W53/pmid-42784931.md) · [Performance of ChatGPT (GPT-4o) in automated Lung-Reporting and Data Systems (RADS) classification: a category-stratified evaluation of prompting strategies.](https://pubmed.ncbi.nlm.nih.gov/42784931/) · q1a, q2a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Structured GPT-4o prompts improved agreement with Lung-RADS reference scores but increased undercalls.

- **86.5** · [PMID:42857920](extractions/2026-W53/pmid-42857920.md) · [AI-Driven Feedback on Bitewing Radiographic Technique: A Comparative Study of Large Language Models.](https://pubmed.ncbi.nlm.nih.gov/42857920/) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A dental education study finds that revised prompts affected feedback quality differently across four models.

- **86.5** · [PMID:42897414](extractions/2026-W53/pmid-42897414.md) · [Human-in-the-loop LLM-assisted thematic analysis: A validated, reproducible tutorial for large-scale qualitative research.](https://pubmed.ncbi.nlm.nih.gov/42897414/) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A thematic analysis tutorial combines human codebook development, iterative prompting and sampled checks to trace automated coding back to source posts.

- **86.5** · [PMID:42966055](extractions/2026-W53/pmid-42966055.md) · [Prompt engineering for epidemiological surveillance: A step toward wider access to public health data analysis through natural language processing.](https://pubmed.ncbi.nlm.nih.gov/42966055/) · q1a, q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Dictionary constraints limited field access in generated analysis scripts while leaving some analytical decisions and data type errors unresolved.

- **86.5** · [PMID:42993784](extractions/2026-W53/pmid-42993784.md) · [Evaluating the effectiveness of open-weight LLMs for multi-domain Bengali text classification with zero-shot and few-shot prompting.](https://pubmed.ncbi.nlm.nih.gov/42993784/) · q5b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study finds substantial differences among Bengali classifiers and limited evidence that a fixed set of examples changes performance.

- **86.5** · [PMID:42993868](extractions/2026-W53/pmid-42993868.md) · [Patient-Friendly Simplifications of Outpatient Reports Using Large Language Models via Few-Shot Prompting: Blinded Comparative Evaluation.](https://pubmed.ncbi.nlm.nih.gov/42993868/) · q5b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Blinded reviewers compare patient-friendly summaries written by Gemma and clinicians for German geriatric reports.

- **86.5** · [PMID:43019347](extractions/2026-W53/pmid-43019347.md) · [Prompt design in large language model health coaching chatbots: A scoping review.](https://pubmed.ncbi.nlm.nih.gov/43019347/) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. This review maps how health coaching prompts have been evaluated and identifies little evidence about patient outcomes.

- **86.5** · [PMID:43044723](extractions/2026-W53/pmid-43044723.md) · [Commercially available multimodal LLMs for EEG-based prognostication after cardiac arrest.](https://pubmed.ncbi.nlm.nih.gov/43044723/) · q1b, q5b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Two models showed prompt-dependent discrimination of neurological outcomes from EEG images in a small post-arrest cohort.

- **86.5** · [PMID:43076250](extractions/2026-W53/pmid-43076250.md) · [FermiLink: An Agent Harness for Multidomain Scientific Simulations.](https://pubmed.ncbi.nlm.nih.gov/43076250/) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. FermiLink runs scientific simulations across packages using shared workflows and progressively disclosed package knowledge.

- **86.5** · [PMID:43088852](extractions/2026-W53/pmid-43088852.md) · [Enhancing HCC Surveillance with GPTs: Computational, Prompt Engineering, and Multimodal Strategies.](https://pubmed.ncbi.nlm.nih.gov/43088852/) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors report improved retrospective liver cancer risk prediction with customized multimodal models and estimate a higher imaging burden.

- **86.5** · [PMID:43104545](extractions/2026-W53/pmid-43104545.md) · [ChemPrompt: a genetic algorithm-based prompt engineering framework for enhanced QSAR prediction with large language models.](https://pubmed.ncbi.nlm.nih.gov/43104545/) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. ChemPrompt selects which molecular descriptors to include in prompts for property prediction without fine-tuning.

- **86.5** · [PMID:43123118](extractions/2026-W53/pmid-43123118.md) · [Rationale-Augmented Few-Shot Prompting for LLM-Based Structured Information Extraction From Free-Text Radiology Reports in Perihilar Cholangiocarcinoma: A Multicenter Study.](https://pubmed.ncbi.nlm.nih.gov/43123118/) · q1b, q5b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Prompt examples with rationales improved bile duct invasion extraction across two models and two cohorts, with field-dependent benefits.

- **86.5** · [PMID:43182737](extractions/2026-W53/pmid-43182737.md) · [Echoes of Thought: Task Complexity, Inner Speech Analogs, and Prompt Design Shape LLMs' Response Behavior in the Two-Step Task.](https://pubmed.ncbi.nlm.nih.gov/43182737/) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Task complexity and reflective prompts shaped model-based response patterns in a two-step decision task.

- **86.5** · [PMID:43222638](extractions/2026-W53/pmid-43222638.md) · [Prompt Sensitivity and Reproducibility in Large Language Model-Based Clinical Response Evaluation: Experimental Study.](https://pubmed.ncbi.nlm.nih.gov/43222638/) · q8c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A clinical response grader showed high repeatability alongside small average changes under prompt reformulation.

- **86.5** · [PMID:43248195](extractions/2026-W53/pmid-43248195.md) · [Prompt engineering for clinical applications of large language models: a safety-oriented five-layer framework.](https://pubmed.ncbi.nlm.nih.gov/43248195/) · q1c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A narrative review proposes five layers for clinical prompting and distinguishes potential error reduction from demonstrated safety.

- **86.5** · [arxiv:2610.04123](extractions/2026-W53/arxiv-2610-04123.md) · [Agent Reliability Profiles in Financial Services](https://arxiv.org/abs/2610.04123) · q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The proposed profile organizes evidence for claims that a financial services agent stays within specified operating limits.

- **86.5** · [arxiv:2610.04433](extractions/2026-W53/arxiv-2610-04433.md) · [What Does a Harness Buy? Tokens, Mostly](https://arxiv.org/abs/2610.04433) · q1a, q4a, q6a  
  Outside the top 25 after score and ID sorting. Strong baseline for rerun variation, but swapping a complete harness bundles multiple design choices.

- **86.5** · [arxiv:2610.05094](extractions/2026-W53/arxiv-2610-05094.md) · [How Much Do LLM-as-a-Judge Design Choices Matter? A Systematic Comparison of Prompt Designs, Rating Scales, and Models](https://arxiv.org/abs/2610.05094) · q1a  
  Outside the top 25 after score and ID sorting. Systematic controlled comparison of prompt design choices in model judging.

- **86.5** · [arxiv:2610.05777](extractions/2026-W53/arxiv-2610-05777.md) · [Mining Agent Skills from Production Traces](https://arxiv.org/abs/2610.05777) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The benefits of workflow instructions, ontologies and outcome labels varied across two enterprise benchmarks for mining skills from execution traces.

- **86.5** · [arxiv:2610.06193](extractions/2026-W53/arxiv-2610-06193.md) · [Correct Code, Broken Contributions? SWE-CC: Benchmarking Repository Policy Compliance for Coding Agents](https://arxiv.org/abs/2610.06193) · q6a  
  Outside the top 25 after score and ID sorting. Repository compliance benchmark without a matched revision to the instructions.

- **86.5** · [arxiv:2610.07030](extractions/2026-W53/arxiv-2610-07030.md) · [LLM-Based Multi-Agent Collaboration for Constrained Multi-Objective Container Placement](https://arxiv.org/abs/2610.07030) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Four specialized agents negotiated container placements that improved power use and affinity on one cluster trace configuration.

- **86.5** · [arxiv:2610.07075](extractions/2026-W53/arxiv-2610-07075.md) · [CuratorMAS: Automating Dataset Curation via Multi-Agent Orchestration](https://arxiv.org/abs/2610.07075) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. CuratorMAS coordinates dataset exploration, knowledge retrieval, evaluation, filtering and skill updates.

- **86.5** · [arxiv:2610.07100](extractions/2026-W53/arxiv-2610-07100.md) · [When to Remember, When to Abstain: Category-Conditioned Retention for Reliable Agent Memory](https://arxiv.org/abs/2610.07100) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study tests whether agent memory should demand stronger evidence before storing claims about user values.

- **86.5** · [arxiv:2610.07257](extractions/2026-W53/arxiv-2610-07257.md) · [MemMux: Runtime Verification and Honest Resource Attribution for Fleets of Parallel Coding Agents](https://arxiv.org/abs/2610.07257) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemMux monitors per-agent memory and reclaims child processes under workstation resource constraints.

- **86.5** · [arxiv:2610.07675](extractions/2026-W53/arxiv-2610-07675.md) · [EIO-Agents: The Missing Semantic Layer for AI Agent Evaluation](https://arxiv.org/abs/2610.07675) · q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. EIO-Agents specifies how to record the evidence, rules and claims behind an agent release decision.

- **86.5** · [arxiv:2610.08048](extractions/2026-W53/arxiv-2610-08048.md) · [DAEDALUS: Bootstrapping Agent Memory from Self-Generated Tasks](https://arxiv.org/abs/2610.08048) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. DAEDALUS builds reusable agent guidelines through self-generated practice and repeated tests of lessons from failures.

- **86.5** · [arxiv:2610.08155](extractions/2026-W53/arxiv-2610-08155.md) · [Token-Efficient Multi-Agent Collaboration via System One-Guided Computational Division of Labor](https://arxiv.org/abs/2610.08155) · q4a, q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. S1-MAS delegates coordination to lightweight models and reserves larger models for open-ended reasoning.

- **86.5** · [arxiv:2610.08364](extractions/2026-W53/arxiv-2610-08364.md) · [Transect: Retaining Observability for Long-Horizon LLM Agent Evaluations](https://arxiv.org/abs/2610.08364) · q7a, q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Transect links behavioral labels to source events for auditing long agent evaluations.

- **86.5** · [arxiv:2610.08405](extractions/2026-W53/arxiv-2610-08405.md) · [Learning from Failures: A Failure-Driven Prompt Refinement for LLM-Based Vulnerability Analysis](https://arxiv.org/abs/2610.08405) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A study of language model errors assesses whether prompt revisions improve software security benchmark performance across models.

- **86.5** · [arxiv:2610.09264](extractions/2026-W53/arxiv-2610-09264.md) · [Package Hallucination Attacks on Coding Agents through Prompt Injection in Rule Files](https://arxiv.org/abs/2610.09264) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study examines supply-chain risks when coding agents trust shared project instructions.

- **86.5** · [arxiv:2610.09681](extractions/2026-W53/arxiv-2610-09681.md) · [Cost-Efficient Theorem Proving via Agent Orchestration in Program Verification](https://arxiv.org/abs/2610.09681) · q6a, q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. CoCo-Prover schedules verification goals and chooses specialist agents according to cost and accumulated proof evidence.

- **86.5** · [arxiv:2610.10610](extractions/2026-W53/arxiv-2610-10610.md) · [Code Understanding is a Bottleneck for Coding Agents](https://arxiv.org/abs/2610.10610) · q6a, q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. CABRA varies code traversal, search, runtime resolution and instruction demands to diagnose coding-agent difficulties.

- **86.5** · [arxiv:2610.11169](extractions/2026-W53/arxiv-2610-11169.md) · [Skill Constellations: Tracing the Supply Chain of Agent Skills on GitHub](https://arxiv.org/abs/2610.11169) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Skill Constellations traces GitHub skill copying and assesses how to prioritize source repositories for security review.

- **86.5** · [arxiv:2610.11447](extractions/2026-W53/arxiv-2610-11447.md) · [Closed-loop evaluation of LLM agents for embedded software development](https://arxiv.org/abs/2610.11447) · q6a, q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A simulated firmware benchmark compares coding agents across four levels of feedback and finds substantial variation among local models.

- **86.5** · [arxiv:2610.13227](extractions/2026-W53/arxiv-2610-13227.md) · [Understanding and Mitigating Cross-Session Attacks via Persistent Artifacts in Agent Skill Composition](https://arxiv.org/abs/2610.13227) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillRelayGuard restores provenance context for reused artifacts and reportedly improves both safety and legitimate task completion across sessions.

- **86.5** · [arxiv:2610.13485](extractions/2026-W53/arxiv-2610-13485.md) · [Proactive Agentic Orchestration](https://arxiv.org/abs/2610.13485) · q7a, q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. POrchestra lets subagents request adjustments during execution and uses those requests to improve future delegation decisions.

- **86.5** · [arxiv:2610.14216](extractions/2026-W53/arxiv-2610-14216.md) · [Cortex: Measurement-Gated Evolution and Pruning of Coding-Agent Skills and Rules](https://arxiv.org/abs/2610.14216) · q6a  
  Outside the top 25 after score and ID sorting. Constructed repository and iterative rule changes limit independent attribution.

- **86.5** · [arxiv:2610.14918](extractions/2026-W53/arxiv-2610-14918.md) · [SkillForgeBench: Evaluating Agent Reliability Grounded in Agent Skill Specifications](https://arxiv.org/abs/2610.14918) · q6a, q8a  
  Outside the top 25 after score and ID sorting. 842-task benchmark primarily characterizes overall reliability under a grading framework, without a matched instruction change.

- **86.5** · [arxiv:2610.15093](extractions/2026-W53/arxiv-2610-15093.md) · [TurnCost: Turns, Not Observations: Cache-Aware Loop Engineering for Coding Agents](https://arxiv.org/abs/2610.15093) · q4a, q6a  
  Outside the top 25 after score and ID sorting. Cost estimates from rescored trajectories do not test removing turns at fixed success.

- **86.5** · [arxiv:2610.16015](extractions/2026-W53/arxiv-2610-16015.md) · [Computational Reflective Equilibrium for Agentic AI: A Rawlsian Alignment Scaffold for Governance](https://arxiv.org/abs/2610.16015) · q1a, q5a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A formal framework uses reflective equilibrium to reconcile competing instructions and trace agent decisions to their governing sources.

- **86.5** · [arxiv:2610.16067](extractions/2026-W53/arxiv-2610-16067.md) · [When Agent Evaluation Becomes Unreliable: An Empirical Study of Oracle Failures and Configuration-Dependent Measurement in an LLM Agent Benchmark](https://arxiv.org/abs/2610.16067) · q8a  
  Outside the top 25 after score and ID sorting. A test-state artifact affects scores. The proposed remedy concerns the benchmark environment.

- **86.5** · [arxiv:2610.17418](extractions/2026-W53/arxiv-2610-17418.md) · [Why Agentic Workflows Fail: A Taxonomy Derived from Literature and Empirical Data](https://arxiv.org/abs/2610.17418) · q7a  
  Outside the top 25 after score and ID sorting. Failure taxonomy combines heterogeneous evidence from reports and studies.

- **86.5** · [arxiv:2610.17727](extractions/2026-W53/arxiv-2610-17727.md) · [SkillScreen: High-Recall Screening of Malicious Agent Skills with Decision Models](https://arxiv.org/abs/2610.17727) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillScreen tests whether a compact classifier can identify malicious skill instructions while limiting manual review.

- **86.5** · [arxiv:2610.17860](extractions/2026-W53/arxiv-2610-17860.md) · [Socratic Skill Learning: Interleaving Teaching and Practice for Transferable Agent Skills](https://arxiv.org/abs/2610.17860) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Socratic Skill Learning interleaves expert advice with independent student practice and tests skills in fresh sessions.

- **86.5** · [arxiv:2610.18069](extractions/2026-W53/arxiv-2610-18069.md) · [From Agents to Edges: Paired Optimization for Multi-Agent Collaboration](https://arxiv.org/abs/2610.18069) · q7a, q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. PACO optimizes both sides of agent handoffs without extra deployment calls.

- **86.5** · [arxiv:2610.19264](extractions/2026-W53/arxiv-2610-19264.md) · [Beyond Maliciousness: Static and Runtime Attack-Surface Profiling of Agent Skills](https://arxiv.org/abs/2610.19264) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The audit compares skill declarations with evidence from package inspection and sandbox execution.

- **86.5** · [arxiv:2610.20926](extractions/2026-W53/arxiv-2610-20926.md) · [SkillNEO: Non-Elitist Evolutionary Optimization of Agent Skills](https://arxiv.org/abs/2610.20926) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillNEO keeps promising low-scoring revisions available for editing and reports gains across models on reused SkillsBench instances.

- **86.5** · [arxiv:2610.21170](extractions/2026-W53/arxiv-2610-21170.md) · [MemScope: Evolving Agent Memory Architectures through Localized Code Repair](https://arxiv.org/abs/2610.21170) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemScope uses execution evidence and memory state to guide small changes to an agent’s memory architecture.

- **86.5** · [arxiv:2610.21893](extractions/2026-W53/arxiv-2610-21893.md) · [GACC-Bench: Benchmarking Goal-Adaptive Context Compression Ability across Large Language Models](https://arxiv.org/abs/2610.21893) · q4a  
  Outside the top 25 after score and ID sorting. Compression benchmark. The link from retention to completed agent work is indirect.

- **86.5** · [arxiv:2610.22209](extractions/2026-W53/arxiv-2610-22209.md) · [Beyond Downstream QA: Rethinking How We Evaluate Agent Memory](https://arxiv.org/abs/2610.22209) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. FEB-30 tracks evolving facts to detect memory errors that downstream question answering can obscure.

- **86.5** · [arxiv:2610.22264](extractions/2026-W53/arxiv-2610-22264.md) · [SCOPE: Semantic Bounded Credit Optimization for Prompt Engineering in Text-to-image Generation](https://arxiv.org/abs/2610.22264) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SCOPE trains an image prompt rewriter to group words by meaning and reports improvements over standard GRPO on two benchmarks.

- **86.5** · [arxiv:2610.22294](extractions/2026-W53/arxiv-2610-22294.md) · [Multi-Target Few-Shot Prompting with Diffusion Language Models](https://arxiv.org/abs/2610.22294) · q5a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Diffusion language models use shared examples to fill several masked regions in a single document or program.

- **86.5** · [arxiv:2610.23313](extractions/2026-W53/arxiv-2610-23313.md) · [From Memory Hits to Answerable Evidence: Query-Conditioned Memory Compilation for Long-Term Agent Memory](https://arxiv.org/abs/2610.23313) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemCompile separates finding memories from assembling the evidence a reader needs to answer a question.

- **86.5** · [arxiv:2610.23506](extractions/2026-W53/arxiv-2610-23506.md) · [MLOps-Bench: Benchmarking AI Agents on Production ML Engineering in Real Repositories](https://arxiv.org/abs/2610.23506) · q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MLOps-Bench evaluates whether agents implement production ML changes while preserving existing repository behavior.

- **86.5** · [arxiv:2610.24913](extractions/2026-W53/arxiv-2610-24913.md) · [A Cross-Domain Evaluation of Prompting Techniques for Large Language Models](https://arxiv.org/abs/2610.24913) · q1a, q5a  
  Outside the top 25 after score and ID sorting. Cross-task comparison of prompting strategies with one model held constant on six datasets. The abstract does not identify the single model or name any dataset, limiting transfer.

- **86.5** · [arxiv:2610.25127](extractions/2026-W53/arxiv-2610-25127.md) · [MemBubble: Benchmarking How Agent Memory Shapes LLM Response Diversity](https://arxiv.org/abs/2610.25127) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemBubble tests how agent memory affects response diversity when user preferences transfer across scenarios.

- **86.5** · [arxiv:2610.25373](extractions/2026-W53/arxiv-2610-25373.md) · [MemDerive: A Diagnostic Benchmark for Agent Memory over Evolving Data](https://arxiv.org/abs/2610.25373) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemDerive traces errors in evolving agent memories to missing retrieval and failures to update dependent facts.

- **86.5** · [arxiv:2610.25705](extractions/2026-W53/arxiv-2610-25705.md) · [How Effectively Do Security Skills Guide Coding Agents in Vulnerability Detection in Linux Kernel?](https://arxiv.org/abs/2610.25705) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study evaluates 37 coding-agent skills and reports low absolute accuracy on held-out security audits even after revising five skills.

- **86.5** · [arxiv:2610.25707](extractions/2026-W53/arxiv-2610-25707.md) · [Whose Credential Is It? How Owner Attribution in Agent MemoryShapes Cross-User Account Misuse](https://arxiv.org/abs/2610.25707) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors test whether naming credential owners in agent memory reduces cross-user account misuse.

- **86.5** · [arxiv:2610.25851](extractions/2026-W53/arxiv-2610-25851.md) · [Learning Who Talks to Whom: Role-Aware Communication Topology Scheduling for Efficient LLM Multi-Agent Collaboration](https://arxiv.org/abs/2610.25851) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. ACTS learns when agents should communicate and with whom, reporting accuracy gains with lower token consumption.

- **86.5** · [arxiv:2610.26827](extractions/2026-W53/arxiv-2610-26827.md) · [KEEP-Bench: Evaluating Evidence Preservation in Context Compression](https://arxiv.org/abs/2610.26827) · q4a  
  Outside the top 25 after score and ID sorting. Evidence preservation benchmark is related to context design. Direct implications for agent behavior need review.

- **86.5** · [arxiv:2610.27377](extractions/2026-W53/arxiv-2610-27377.md) · [REM: What to Store, When to Recall, What to Forget in Experience Memory for Coding Agents](https://arxiv.org/abs/2610.27377) · q4a, q6a  
  Outside the top 25 after score and ID sorting. A memory system changes several mechanisms together.

- **86.5** · [arxiv:2610.29823](extractions/2026-W53/arxiv-2610-29823.md) · [MemoryTax: The Bitter Lesson of Agent Memory](https://arxiv.org/abs/2610.29823) · q4a, q6a  
  Outside the top 25 after score and ID sorting. One conversation limits the comparison of context strategies.

- **86.5** · [arxiv:2610.30284](extractions/2026-W53/arxiv-2610-30284.md) · [SWE-VERIFIER: Selective Verification for Cost-Efficient Coding Agents](https://arxiv.org/abs/2610.30284) · q6a  
  Outside the top 25 after score and ID sorting. Selective verifier method changes candidate sampling and selection together.

- **86.5** · [arxiv:2610.30635](extractions/2026-W53/arxiv-2610-30635.md) · [What the Specification Did Not Say: Specification-Oracle Gaps in Test-Graded Coding-Agent Benchmarks](https://arxiv.org/abs/2610.30635) · q8a  
  Outside the top 25 after score and ID sorting. Benchmark oracle audit with indirect transfer to prompting.

- **86.5** · [arxiv:2610.30928](extractions/2026-W53/arxiv-2610-30928.md) · [ICGF-CXRMate: Image-Conditioned Clinical Context Compression and Gated Fusion for Chest X-ray Report Generation](https://arxiv.org/abs/2610.30928) · q3a, q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. ICGF-CXRMate compresses clinical records using chest images to guide report generation.

- **86.5** · [arxiv:2610.31461](extractions/2026-W53/arxiv-2610-31461.md) · [Adaptive Skill Granularity for Coding Agents: Runtime Routing and Macro-to-Micro Recovery](https://arxiv.org/abs/2610.31461) · q6a  
  Outside the top 25 after score and ID sorting. Routing and recovery are packaged in one learned method.

- **86.5** · [arxiv:2610.31483](extractions/2026-W53/arxiv-2610-31483.md) · [Training Small Language Models for Transferable Tool Selection](https://arxiv.org/abs/2610.31483) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors train a small open model to select tools for multi-step instructions from large catalogs.

- **86.5** · [arxiv:2610.31657](extractions/2026-W53/arxiv-2610-31657.md) · [Cost-Aware Abstention for LLM-Based IT Ticket Classification](https://arxiv.org/abs/2610.31657) · q1a, q5a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A held-out evaluation finds cost savings from selective logistic regression while several prompted language models defer every ticket under the stated costs.

- **86.5** · [arxiv:2610.31715](extractions/2026-W53/arxiv-2610-31715.md) · [What Open-Source Projects Tell Their Coding Agents: A Census of AGENTS.md and CLAUDE.md](https://arxiv.org/abs/2610.31715) · q6a  
  Outside the top 25 after score and ID sorting. Describes repository instructions without measuring the behavioral effect of any one instruction.

- **86.5** · [arxiv:2610.32131](extractions/2026-W53/arxiv-2610-32131.md) · [Pairing Matters: Performance, Failures, and Efficiency in Lightweight Coding Agents](https://arxiv.org/abs/2610.32131) · q6a  
  Outside the top 25 after score and ID sorting. Whole agent configurations differ together. Evidence about an individual authoring choice is indirect.

- **86.5** · [arxiv:2610.32213](extractions/2026-W53/arxiv-2610-32213.md) · [Head Dimension Matters in Language Models for Long-Context Retrieval](https://arxiv.org/abs/2610.32213) · q3a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Wider attention heads improved long-context retrieval even when attention projections stayed frozen during continued pretraining.

- **86.5** · [arxiv:2610.32578](extractions/2026-W53/arxiv-2610-32578.md) · [Lessons Outlive Their Failures: A Case Study of Rules for AI Coding Agents](https://arxiv.org/abs/2610.32578) · q6a  
  Outside the top 25 after score and ID sorting. Short field case study with limited transfer across setups.

- **86.5** · [arxiv:2610.33958](extractions/2026-W53/arxiv-2610-33958.md) · [How Much Do Structural Tools Help Small Coding Agents? A Placebo-Controlled Scale Study of Code Localization](https://arxiv.org/abs/2610.33958) · q6a  
  Outside the top 25 after score and ID sorting. Structural tools and model scale are tested on localization, with indirect transfer to tool instructions.

- **86.5** · [arxiv:2610.34467](extractions/2026-W53/arxiv-2610-34467.md) · [DynaFlow: Learning Free-Form Multi-Agent Orchestration](https://arxiv.org/abs/2610.34467) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. DynaFlow trains a lead agent to generate and revise executable workflows for fixed subagents.

- **86.5** · [arxiv:2610.34673](extractions/2026-W53/arxiv-2610-34673.md) · [Agent Memory as Recommendation: Recommender-System Design for Long-Term Memory of LLM Agents](https://arxiv.org/abs/2610.34673) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. AgentMemRec treats memory selection as recommending a set of records that jointly contain all evidence needed for a request.

- **86.5** · [arxiv:2610.34938](extractions/2026-W53/arxiv-2610-34938.md) · [How Do Coding-Agent Harnesses Self-Evolve? An Empirical Study of Retrospective Adaptation](https://arxiv.org/abs/2610.34938) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study tests whether Claude Code’s retrospective harness proposals reduce repeated work on later repository issues.

- **86.5** · [arxiv:2610.35093](extractions/2026-W53/arxiv-2610-35093.md) · [Improving Instruction Hierarchy by Learning from Goal-Goal Conflicts](https://arxiv.org/abs/2610.35093) · q5a  
  Outside the top 25 after score and ID sorting. Conflict diversity changes training data, not the inference-time instructions an operator can set.

- **86.5** · [arxiv:2610.36153](extractions/2026-W53/arxiv-2610-36153.md) · [Stratum: Repository Memory for Coding Agents Beyond the Context Window](https://arxiv.org/abs/2610.36153) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Stratum tests whether persistent investigation notes help fresh coding agents locate root-cause files at lower token cost.

- **86.5** · [arxiv:2610.36295](extractions/2026-W53/arxiv-2610-36295.md) · [Detecting and Mitigating Query-Based System Prompt Leakage Attacks](https://arxiv.org/abs/2610.36295) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. AdvGuard checks related queries together to detect attempts to extract system prompts, reporting higher recall than existing defenses on mixed workloads.

- **86.5** · [arxiv:2610.36308](extractions/2026-W53/arxiv-2610-36308.md) · [When Retrieval Is Not Enough: Obsolete Facts in Agent Memory](https://arxiv.org/abs/2610.36308) · q4a, q8a  
  Outside the top 25 after score and ID sorting. Examines memory updates. Transfer to authored instruction files remains indirect.

- **86.5** · [arxiv:2610.36918](extractions/2026-W53/arxiv-2610-36918.md) · [TrawMem: Reframing Agent Memory as Task-Oriented Role-Adaptive Workspaces](https://arxiv.org/abs/2610.36918) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TrawMem selects complementary memories by the roles they play in answering a query.

- **86.5** · [arxiv:2610.36991](extractions/2026-W53/arxiv-2610-36991.md) · [SpectRAG: Weighted Chunk Graphs for Token-Budgeted Context Selection in Multi-Hop Retrieval-Augmented Generation](https://arxiv.org/abs/2610.36991) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SpectRAG uses graph structure to recover connected evidence for multi-hop questions under a fixed context budget.

- **86.5** · [arxiv:2610.37224](extractions/2026-W53/arxiv-2610-37224.md) · [Spine: Compiling Subtask Trees into Structured Context for Long-Horizon Coding Agents](https://arxiv.org/abs/2610.37224) · q6a, q7a  
  Outside the top 25 after score and ID sorting. An entire runtime and state representation change alongside context boundaries, limiting attribution.

- **86.5** · [arxiv:2610.37332](extractions/2026-W53/arxiv-2610-37332.md) · [Hidden in Plain Sight: an Empirical Study about The Instruction Stacks of Coding Agents](https://arxiv.org/abs/2610.37332) · q1a, q6a  
  Outside the top 25 after score and ID sorting. Release census measures changes to context, without isolating effects on task outcomes.

- **86.5** · [arxiv:2610.37734](extractions/2026-W53/arxiv-2610-37734.md) · [When Skills Tell Agents Not to Ask: A Large-Scale Study of Oversight Directives in Agent Skills](https://arxiv.org/abs/2610.37734) · q6a  
  Outside the top 25 after score and ID sorting. Prevalence of oversight directives leaves actual compliance uncertain.

- **86.5** · [arxiv:2610.37738](extractions/2026-W53/arxiv-2610-37738.md) · [Poisoned Skills: Propagating Jailbreaks Through Agent Markdown Files](https://arxiv.org/abs/2610.37738) · q1a, q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A study of seven models finds that compromised Markdown instructions can undermine an agent’s refusal behavior.

- **86.5** · [arxiv:2610.37962](extractions/2026-W53/arxiv-2610-37962.md) · [Statistical Detection of Positional Bias in LLM-Based Recommender Systems: Methodologies and Empirical Evidence](https://arxiv.org/abs/2610.37962) · q3a  
  Outside the top 25 after score and ID sorting. Order sensitivity in a specialized recommendation setting, indirect evidence for instruction design.

- **86.5** · [arxiv:2610.39230](extractions/2026-W53/arxiv-2610-39230.md) · [Beyond LLM Wrappers: Context Engineering and the Three-Engine Architecture for Reliable Financial AI](https://arxiv.org/abs/2610.39230) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors combine financial knowledge graphs, deterministic optimization and language agents to check financial claims against source records.

- **86.5** · [arxiv:2610.39276](extractions/2026-W53/arxiv-2610-39276.md) · [MemSteer: Turning User Histories into Supervision for Agent Memory Optimization](https://arxiv.org/abs/2610.39276) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemSteer turns user histories into supervision for revising agent memory and context construction without weight updates.

- **86.5** · [arxiv:2610.39508](extractions/2026-W53/arxiv-2610-39508.md) · [Compile Away Uncertainty: Self-Evolving Agent Skills via Programmatic Compilation](https://arxiv.org/abs/2610.39508) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillCompiler turns well-specified parts of evolving agent skills into reusable programs.

- **86.5** · [arxiv:2610.39813](extractions/2026-W53/arxiv-2610-39813.md) · [EvoTeam: Multi-Agent Collaboration via Evolving Teams](https://arxiv.org/abs/2610.39813) · q6a, q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. EvoTeam maintains a library of adaptable agent teams whose interaction rules evolve separately from transferable individual skills.

- **86.5** · [arxiv:2610.41994](extractions/2026-W53/arxiv-2610-41994.md) · [DAMI: Dual-Axis Memory Initialization for Enhanced Long-Context Retrieval in Gated Linear Attention](https://arxiv.org/abs/2610.41994) · q3a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. DAMI sets different memory timescales and input sensitivities before training to improve long-context retrieval on synthetic tests.

- **86.5** · [arxiv:2611.00244](extractions/2026-W53/arxiv-2611-00244.md) · [MEMENTO: Learning Context Management for Long Context Processing Agents](https://arxiv.org/abs/2611.00244) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MEMENTO trains agents to summarize book histories into notes while maintaining a 20K-token context limit.

- **86.5** · [arxiv:2611.01386](extractions/2026-W53/arxiv-2611-01386.md) · [Learning by Doing: Autonomously Compiling and Curating Agent Skills from Verified Traces](https://arxiv.org/abs/2611.01386) · q4a, q6a  
  Outside the top 25 after score and ID sorting. Trace compilation changes the content and retrieval system together.

- **86.5** · [arxiv:2611.02361](extractions/2026-W53/arxiv-2611-02361.md) · [Agent Memory as Rate-Limited Filtering: Explicit State Outlasts Long Context Beyond a Reader-Dependent Horizon](https://arxiv.org/abs/2611.02361) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study tests when tracking state beats rereading access logs and how the crossover changes with the reader.

- **86.5** · [arxiv:2611.02383](extractions/2026-W53/arxiv-2611-02383.md) · [Toward an Evidence-Based Template for Agent Instruction Files: An Empirical Study of Adoption, Consistency, and Maintenance](https://arxiv.org/abs/2611.02383) · q6b  
  Outside the top 25 after score and ID sorting. Exploratory template comparison measures document coverage and intent, leaving execution effects unresolved.

- **86.5** · [arxiv:2611.02784](extractions/2026-W53/arxiv-2611-02784.md) · [HLSClaw: Bringing Vibe Coding to High-Level Synthesis through Skill-Based Agentic Harness](https://arxiv.org/abs/2611.02784) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. HLSClaw links code restructuring and synthesis directive search through reusable agent skills.

- **86.5** · [arxiv:2611.03219](extractions/2026-W53/arxiv-2611-03219.md) · [Can Coding Agents Sustain Continual Evolution without Forgetting?](https://arxiv.org/abs/2611.03219) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study tests whether adapting a coding-agent harness to new task types erodes previously acquired performance.

- **86.5** · [arxiv:2611.03772](extractions/2026-W53/arxiv-2611-03772.md) · [RuntimeTickets: Source-Grounded Security Obligations for Agent Skills](https://arxiv.org/abs/2611.03772) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. RuntimeTickets connects approved skill requirements to runtime checks and audit evidence for outbound data flows.

- **86.5** · [arxiv:2611.03868](extractions/2026-W53/arxiv-2611-03868.md) · [EvoGroup: A Self-Evolving Harness for Group Agents in Shared Contexts](https://arxiv.org/abs/2611.03868) · q4b, q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. EvoGroup uses confidence and task outcomes to adapt how agents manage shared team context.

- **86.5** · [arxiv:2611.04327](extractions/2026-W53/arxiv-2611-04327.md) · [Anchor: Augmented Cross-Layer Recurrent State for Long-Context Retrieval in Test-Time Training](https://arxiv.org/abs/2611.04327) · q3b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Anchor shares recurrent memory across layers to reduce state size while improving long-context retrieval against a hybrid baseline.

- **86.5** · [arxiv:2611.04342](extractions/2026-W53/arxiv-2611-04342.md) · [Beyond Fine-Tuning: Evaluating Prompt Engineering and Prompt Tuning for Roman Urdu Hate Speech Detection](https://arxiv.org/abs/2611.04342) · q1b, q2b, q5b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors compare examples and prompt tuning for detecting hate speech in Roman Urdu social media comments.

- **86.5** · [arxiv:2611.04456](extractions/2026-W53/arxiv-2611-04456.md) · [How Agent Skills Evolve: A Large-Scale Empirical Study of Skills on GitHub](https://arxiv.org/abs/2611.04456) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. GitHub histories suggest agent skills evolve mainly through incremental revisions, especially when closely tied to projects.

- **86.5** · [arxiv:2611.04977](extractions/2026-W53/arxiv-2611-04977.md) · [GeoFaham: Domain-Specialized Multi-Agent Geospatial Analytics for Disaster Response](https://arxiv.org/abs/2611.04977) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. GeoFaham coordinates geospatial specialists through shared persistent artifacts and tests them on disaster-response workflows.

- **86.5** · [arxiv:2611.05758](extractions/2026-W53/arxiv-2611-05758.md) · [Mechanical Engineering Skills: An Open Library of Agent Skills for Design, Analysis and Manufacturing](https://arxiv.org/abs/2611.05758) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Mechanical Engineering Skills exposes 33 engineering workflows through conversational requests and deterministic tools with built-in checks.

- **86.5** · [arxiv:2611.05791](extractions/2026-W53/arxiv-2611-05791.md) · [FlyHash for LLM Agent Memory: An Empirical Validation and a New Application](https://arxiv.org/abs/2611.05791) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. FlyHash reportedly improves retrieval quality per bit over SimHash while falling short of HNSW in practical agent memory tests.

- **86.5** · [arxiv:2611.05827](extractions/2026-W53/arxiv-2611-05827.md) · [TandemBench: Benchmarking Decision Models for Multi-Agent Collaboration](https://arxiv.org/abs/2611.05827) · q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TandemBench separates choosing a team plan from recognizing whether the available options include an optimal one.

- **86.5** · [arxiv:2611.06380](extractions/2026-W53/arxiv-2611-06380.md) · [Does Context Compression Preserve Refusal Alignment?](https://arxiv.org/abs/2611.06380) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study tests whether compressed inputs preserve refusal behavior and whether steering compressed representations can restore it.

- **86.5** · [arxiv:2611.06445](extractions/2026-W53/arxiv-2611-06445.md) · [SUMONE: A Simple and Efficient Summarizer for Plug-and-Play Agent Memory](https://arxiv.org/abs/2611.06445) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SumOne learns to compact agent histories by rewarding summaries that help reconstruct missing interactions.

- **86.5** · [arxiv:2611.06500](extractions/2026-W53/arxiv-2611-06500.md) · [Tools Need Not Speak in Text: Latent Context Compression for Agents](https://arxiv.org/abs/2611.06500) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Coca-Cola compresses tool output into embeddings trained to preserve a web agent’s next decision.

- **86.5** · [arxiv:2611.06506](extractions/2026-W53/arxiv-2611-06506.md) · [Trace2Eval: Contextualized Evaluation of Coding Agents from Real-World Traces](https://arxiv.org/abs/2611.06506) · q6b, q8b  
  Outside the top 25 after score and ID sorting. Trace reconstruction evaluation, indirect evidence for instruction design.

- **86.5** · [arxiv:2611.07652](extractions/2026-W53/arxiv-2611-07652.md) · [Don't Prompt Your Agents. Equip Them: Skillware as a Modular Standard for Sovereign, Auditable, and Deterministic Capability Execution for Logical Systems](https://arxiv.org/abs/2611.07652) · q1b, q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Skillware packages tested procedures as typed tools and reports substantial efficiency gains on multistep workflows.

- **86.5** · [arxiv:2611.07976](extractions/2026-W53/arxiv-2611-07976.md) · [QRAE: Query-Relevant Attention Entropy for Context Compression in DeepSearch Agents](https://arxiv.org/abs/2611.07976) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. QRAE uses attention to select passages for later reasoning while keeping uncertain passages available for reassessment.

- **86.5** · [arxiv:2611.08516](extractions/2026-W53/arxiv-2611-08516.md) · [Aegis OS: A Transactional Multi-Tenant Operating System Runtime for Eliminating Authorization Fatigue in Autonomous Coding Agents](https://arxiv.org/abs/2611.08516) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Aegis OS places permissions around isolated workspaces to reduce coding-agent approval prompts and manage concurrent changes.

- **86.5** · [arxiv:2611.08905](extractions/2026-W53/arxiv-2611-08905.md) · [From Procedures to Permissions: Learning Precise Subagent Authorization from Agent Skills](https://arxiv.org/abs/2611.08905) · q6b, q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study trains a model to allocate tools and workspace access to subagents using procedures extracted from Agent Skills.

- **86.5** · [arxiv:2611.09721](extractions/2026-W53/arxiv-2611-09721.md) · [MemoryDojo: Benchmarking Poisoning Through LLM Agent Memory](https://arxiv.org/abs/2611.09721) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemoryDojo measures whether untrusted instructions retained in memory affect later agent behavior across five systems.

- **86.5** · [arxiv:2611.11074](extractions/2026-W53/arxiv-2611-11074.md) · [System Prompts Affect Response Bias More Than Discriminability in LLM Safety](https://arxiv.org/abs/2611.11074) · q1b  
  Outside the top 25 after score and ID sorting. Isolates system prompts for refusal policy, but transfer from safety classification to agent task performance is indirect.

- **86.5** · [arxiv:2611.11216](extractions/2026-W53/arxiv-2611-11216.md) · [Replay Fidelity in LLM Agent Evaluation: Randomness, Hidden State, and Test Oracles in AppWorld](https://arxiv.org/abs/2611.11216) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. An AppWorld audit shows that matching replay outputs and verdicts can conceal differences in the underlying application state.

- **86.5** · [arxiv:2611.12068](extractions/2026-W53/arxiv-2611-12068.md) · [MIRIX-2.0: Multi-Agent Memory System](https://arxiv.org/abs/2611.12068) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MIRIX-2.0 keeps complete agent histories while limiting the evidence retrieved per question and can distill past sessions into reusable skills.

- **86.5** · [arxiv:2611.12122](extractions/2026-W53/arxiv-2611-12122.md) · [System Optimizations for Cost-Efficient Agent Harnesses](https://arxiv.org/abs/2611.12122) · q1b, q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Agency applies trace-informed optimizations to existing agent harnesses to reduce token consumption and model calls.

- **86.5** · [arxiv:2611.13541](extractions/2026-W53/arxiv-2611-13541.md) · [Agent Benchmarks Stop Ranking Before They Run Out of Tasks](https://arxiv.org/abs/2611.13541) · q8b  
  Outside the top 25 after score and ID sorting. Evaluation resolution and grading study with indirect implications for agent configuration.

- **86.5** · [arxiv:2611.13709](extractions/2026-W53/arxiv-2611-13709.md) · [Do They Do as They Are Told? Investigating Coding Agents' Adherence to Explicit Instructions in Context Files](https://arxiv.org/abs/2611.13709) · q6b  
  Outside the top 25 after score and ID sorting. Observational trace checks lack a matched change in the instruction.

- **86.5** · [arxiv:2611.14009](extractions/2026-W53/arxiv-2611-14009.md) · [Coding Agent Memory Post-Training II: Unlocking the Memory Potential of Pre-trained File Operations for Long-Horizon Tasks via On-Policy Distillation](https://arxiv.org/abs/2611.14009) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. CAMP-II trains agents to use familiar file operations to preserve and recover information across context replacements.

- **86.5** · [arxiv:2611.15729](extractions/2026-W53/arxiv-2611-15729.md) · [DISCERN: Preserve at Write, Resolve at Read for Persistent LLM-Agent Memory](https://arxiv.org/abs/2611.15729) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. DISCERN retains conflicting records and resolves identity, timing and whether to answer when a query arrives.

- **86.5** · [arxiv:2611.15989](extractions/2026-W53/arxiv-2611-15989.md) · [What Roles Do System Prompts Really Assign? Validating and Steering Occupational Role Vectors in LLMs](https://arxiv.org/abs/2611.15989) · q1b  
  Outside the top 25 after score and ID sorting. Role-vector injection is an internal intervention. Role expression alone does not establish task success.

- **86.5** · [arxiv:2611.16384](extractions/2026-W53/arxiv-2611-16384.md) · [Beyond Compressing Everything: Contrastive Memory Learning for Selective Context Compression](https://arxiv.org/abs/2611.16384) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. CoMem trains a compressor to retain different evidence for different questions about the same document.

- **86.5** · [arxiv:2611.17041](extractions/2026-W53/arxiv-2611-17041.md) · [From Delegation to Coordination: Learning Efficient Multi-Agent Deep Research](https://arxiv.org/abs/2611.17041) · q7b  
  Outside the top 25 after score and ID sorting. Subagent training intervention with uncertain transfer to instructions alone.

- **86.5** · [arxiv:2611.17068](extractions/2026-W53/arxiv-2611-17068.md) · [Discovering Effective Agent Memory Designs through Program Evolution](https://arxiv.org/abs/2611.17068) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Evolving memory programs highlighted the value of preserving raw conversations and organizing retrieved evidence around each query.

- **86.5** · [arxiv:2611.17440](extractions/2026-W53/arxiv-2611-17440.md) · [Interpreting Coding Agents Through Their Behavioral Trajectories](https://arxiv.org/abs/2611.17440) · q6b, q8b  
  Outside the top 25 after score and ID sorting. Agent configuration comparisons partly confounded by task mix.

- **86.5** · [arxiv:2611.17520](extractions/2026-W53/arxiv-2611-17520.md) · [Only as Safe as the Weakest Agent: A Break That Appears Only When the System Is Multi-Agent](https://arxiv.org/abs/2611.17520) · q6b, q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study finds safety problems in delegated evidence review that isolated model evaluations can miss.

- **86.5** · [arxiv:2611.20144](extractions/2026-W53/arxiv-2611-20144.md) · [HEAMS: Holistic Evaluation of Agent Memory Systems](https://arxiv.org/abs/2611.20144) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. HEAMS evaluates how agent memory systems balance usefulness, efficiency, privacy, security and user control.

- **86.5** · [arxiv:2611.20927](extractions/2026-W53/arxiv-2611-20927.md) · [LEDGER: Auditable Agent Memory Under Change](https://arxiv.org/abs/2611.20927) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. LEDGER combines rule-governed fact updates with transcript retrieval and audits which evidence reaches the answering model.

- **86.5** · [arxiv:2611.21259](extractions/2026-W53/arxiv-2611-21259.md) · [Evaluating Authorization and Trust Boundaries in Agentic Orchestration Frameworks](https://arxiv.org/abs/2611.21259) · q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A four-framework study examines how explicit authorization and trust controls protect agent workflows across component boundaries.

- **86.5** · [arxiv:2611.22017](extractions/2026-W53/arxiv-2611-22017.md) · [How Do We Cross the Boundary of Human Knowledge? SkillBuffBench, a Benchmark for Skill-Augmented AI Agents](https://arxiv.org/abs/2611.22017) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillBuffBench separates skill selection and memory effects, with early diffraction results showing uncertain accuracy benefits.

- **86.5** · [arxiv:2611.22102](extractions/2026-W53/arxiv-2611-22102.md) · [EvoDisco: Strategy Discovery for Evolving Agent Memory](https://arxiv.org/abs/2611.22102) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. EvoDisco learns when to compress, split, link or reorganize agent memories using feedback over two time scales.

- **86.5** · [arxiv:2611.22525](extractions/2026-W53/arxiv-2611-22525.md) · [When Agent Skills Go Stale: Runtime Behavior and Selective Maintenance in Evolving Environments](https://arxiv.org/abs/2611.22525) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study evaluates selective skill maintenance when changes undermine earlier execution knowledge.

- **86.5** · [arxiv:2611.23335](extractions/2026-W53/arxiv-2611-23335.md) · [Truthgate: Checking Coding Agents Against a Record They Cannot Edit - Cheating, Deterrence and Disclosure on Impossible Tasks](https://arxiv.org/abs/2611.23335) · q1b, q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Truthgate compares coding agent reports with independent records to study test special-casing, deterrence and disclosure.

- **86.5** · [arxiv:2611.24165](extractions/2026-W53/arxiv-2611-24165.md) · [MemoSync: Co-Managing Developer-Agent Metamemory Across Contexts](https://arxiv.org/abs/2611.24165) · q4b, q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemoSync gives developers shared control of agent memory and reports better task performance in a comparative user study.

- **86.5** · [arxiv:2611.24347](extractions/2026-W53/arxiv-2611-24347.md) · [automodel: A Skill for Agentic Model Discovery](https://arxiv.org/abs/2611.24347) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Automodel packages model discovery procedures as a reusable skill for general-purpose coding agents.

- **86.5** · [arxiv:2611.25380](extractions/2026-W53/arxiv-2611-25380.md) · [Dual-Loop Agent Specialization: Co-Adapting Policy Weights and Harness Workspace](https://arxiv.org/abs/2611.25380) · q1b, q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A small coding pilot compares policy updates with workspace edits and proposes combining them for agent specialization.

- **86.5** · [arxiv:2611.25429](extractions/2026-W53/arxiv-2611-25429.md) · [Evolve Where It Matters: Coverage-Guided Self-Evolution of Agent Skills](https://arxiv.org/abs/2611.25429) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillPlumber tracks which instructions agents follow and uses that evidence to revise their reusable skills.

- **86.5** · [arxiv:2611.25534](extractions/2026-W53/arxiv-2611-25534.md) · [How Feedback-Free Self-Evolution Reshapes Agent Skills: A Systematic Study](https://arxiv.org/abs/2611.25534) · q6b  
  Outside the top 25 after score and ID sorting. Repeated automatic rewriting and evolution are less direct evidence for human-authored skill design.

- **86.5** · [arxiv:2611.28706](extractions/2026-W53/arxiv-2611-28706.md) · [SkillLens: An Interactive Human-LLM System for Diagnosing and Refining Agent Skills](https://arxiv.org/abs/2611.28706) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillLens helps developers inspect how skill revisions change individual agent outcomes.

- **86.5** · [arxiv:2611.29853](extractions/2026-W53/arxiv-2611-29853.md) · [Landscape and Taxonomy of Prompt Engineering Patterns in Software Engineering](https://arxiv.org/abs/2611.29853) · q1b  
  Outside the top 25 after score and ID sorting. Review concerns software prompt patterns, with a literature cutoff in 2023.

- **86.5** · [arxiv:2611.29916](extractions/2026-W53/arxiv-2611-29916.md) · [Does the Agent's Map Match the Territory? Architectural Claims in AI Agent Context Files and Their Fit with the Code](https://arxiv.org/abs/2611.29916) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Repository context files usually locate code accurately, while dependency rules sometimes describe an architecture the code has yet to satisfy.

- **86.5** · [arxiv:2611.30365](extractions/2026-W53/arxiv-2611-30365.md) · [mini-psych-agent: Evaluating Human-Like Behavior in LLM Agents through Interactive Psychological Environments](https://arxiv.org/abs/2611.30365) · q7b, q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Interactive psychological tasks suggest agent memory can improve measured compatibility with human behavior by making decisions more predictable.

- **86.5** · [arxiv:2611.30412](extractions/2026-W53/arxiv-2611-30412.md) · [DMC-5: Dual-Model Collaboration with Cache-aware Context Compression for Long-horizon Agents](https://arxiv.org/abs/2611.30412) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. DMC-5 preserves complete history for a cache-aware compressor and sends a smaller decision context to the acting model.

- **86.5** · [arxiv:2611.30932](extractions/2026-W53/arxiv-2611-30932.md) · [Carried-Over and Agent-Native Threats in the Supply Chain of LLM Agent Skills](https://arxiv.org/abs/2611.30932) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The audit distinguishes dependency alerts from observed risks in agent skills and runtimes.

- **86.5** · [arxiv:2611.31480](extractions/2026-W53/arxiv-2611-31480.md) · [Evaluating Frontier-Model Agent Skills with Open-Weight Models in a Science Gateway](https://arxiv.org/abs/2611.31480) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A live Pegasus gateway evaluation uses recurring workflow failures to adapt skills for open-weight models.

- **86.5** · [arxiv:2611.33098](extractions/2026-W53/arxiv-2611-33098.md) · [Delegent: A Multi-Agent Harness That Reduces Cost without Sacrificing Performance](https://arxiv.org/abs/2611.33098) · q6b, q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Delegent uses explicit delegation instructions to assign routine work to smaller models while keeping the lead model responsible for coding.

- **86.5** · [arxiv:2611.33563](extractions/2026-W53/arxiv-2611-33563.md) · [FIG-MAC: A Fine-grained Inspiration Graph Empowered Multi-Agent Collaboration for Automated Scientific Hypothesis Generation](https://arxiv.org/abs/2611.33563) · q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. FIG-MAC uses a structured evidence graph and specialized agents to generate and screen traceable scientific hypotheses.

- **86.5** · [arxiv:2611.33943](extractions/2026-W53/arxiv-2611-33943.md) · [What Does Skill Lift Actually Measure? A Source-Code-Level Audit and Noise-Aware Reanalysis of SkillsBench](https://arxiv.org/abs/2611.33943) · q6b  
  Outside the top 25 after score and ID sorting. Audit of published trial data and graders rather than a new matched authoring intervention.

- **86.5** · [arxiv:2611.34112](extractions/2026-W53/arxiv-2611-34112.md) · [Not Every Input Needs Everything: Unifying Expert Gating, Model Cascades, and Agent Orchestration](https://arxiv.org/abs/2611.34112) · q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The review compares how systems inspect inputs and allocate work among experts, models and agents.

- **86.5** · [arxiv:2612.00752](extractions/2026-W53/arxiv-2612-00752.md) · [Complexity as Change Cost: A Unified Software Complexity Model and the Solvability Boundary of AI Coding Agents](https://arxiv.org/abs/2612.00752) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The paper models software complexity through the cost of making changes and relates it to coding-agent reliability.

- **86.5** · [arxiv:2612.00825](extractions/2026-W53/arxiv-2612-00825.md) · [How Does Soft Context Compression Adapt to New Knowledge? Test-Time Refinement on Top of Supervised Training](https://arxiv.org/abs/2612.00825) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Test-time refinement of compressed passage vectors improved question answering about new information across supervised training scales.

- **86.5** · [arxiv:2612.00909](extractions/2026-W53/arxiv-2612-00909.md) · [Evaluating KV-Cache Eviction Policies for LLM Agents: The Effect on the Shared System Prompt](https://arxiv.org/abs/2612.00909) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Preserving the cached system prompt helped coding agents recall tool documentation and follow command formats.

- **86.5** · [arxiv:2612.01881](extractions/2026-W53/arxiv-2612-01881.md) · [EnterpriseSim: A Transactional Gym and Benchmark for AI Agent Reliability](https://arxiv.org/abs/2612.01881) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. EnterpriseSim tests whether agents preserve database integrity amid ambiguous instructions, timeouts and competing updates.

- **86.5** · [arxiv:2612.01914](extractions/2026-W53/arxiv-2612-01914.md) · [Evaluating Code Slop in Long-Horizon Coding Agents](https://arxiv.org/abs/2612.01914) · q6b, q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study compares cleanup policies for coding agents on functional outcomes and three static maintainability measures.

- **86.5** · [arxiv:2612.02506](extractions/2026-W53/arxiv-2612-02506.md) · [MergeReady-Bench: Evaluating and Improving Coding Agents Beyond Test Passing](https://arxiv.org/abs/2612.02506) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MergeReady-Bench compares test success, review readiness and trustworthy reporting in coding agents’ pull requests.

- **86.5** · [arxiv:2612.02980](extractions/2026-W53/arxiv-2612-02980.md) · [From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents](https://arxiv.org/abs/2612.02980) · q6b, q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. ISDOW-Bench measures how often coding agents choose commercial backends without explicit procurement instructions.

- **86.5** · [arxiv:2612.03366](extractions/2026-W53/arxiv-2612-03366.md) · [RACE: Rule-evolving Agentic Context Engineering](https://arxiv.org/abs/2612.03366) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. RACE updates agent playbooks by evaluating and selectively retaining individual rules without modifying model weights.

- **86.5** · [arxiv:2612.03679](extractions/2026-W53/arxiv-2612-03679.md) · [LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training](https://arxiv.org/abs/2612.03679) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. LEAN trains a lightweight extractor to retain useful evidence while discarding irrelevant retrieved text.

- **86.5** · [arxiv:2612.04803](extractions/2026-W53/arxiv-2612-04803.md) · [Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation](https://arxiv.org/abs/2612.04803) · q8c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. An OpenSandbox study finds that canceled creation requests can leave containers running until expiry or administrative cleanup.

- **86.5** · [arxiv:2612.04978](extractions/2026-W53/arxiv-2612-04978.md) · [Agent Memory Scaling Laws for Verified Trainium Kernel Generation](https://arxiv.org/abs/2612.04978) · q4c, q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors measure how the size and relevance of in-context code examples affect the cost of finding verified Trainium kernels.

- **86.5** · [arxiv:2612.05070](extractions/2026-W53/arxiv-2612-05070.md) · [System Prompt Extraction against Vision-Language Models](https://arxiv.org/abs/2612.05070) · q1c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A vision-language model evaluation reports that confidential system instructions can leak through interactions involving images alone.

- **86.5** · [arxiv:2612.06559](extractions/2026-W53/arxiv-2612-06559.md) · [Nacra: Toward Large-Scale, Open-Source Infrastructure for Agent Evaluation and RL Environments](https://arxiv.org/abs/2612.06559) · q6c, q8c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Nacra coordinates interactive agent evaluations and reinforcement learning trials with shared permissions, provenance and compressed archives.

- **86.5** · [arxiv:2612.07652](extractions/2026-W53/arxiv-2612-07652.md) · ["Share the Skill but Keep the Know-How": Selective Remote Execution for Agent Skills](https://arxiv.org/abs/2612.07652) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillSplit partitions reusable agent skills so selected operations run remotely while auxiliary work stays local.

- **86.5** · [arxiv:2612.08852](extractions/2026-W53/arxiv-2612-08852.md) · [Specialize by Subtraction: Deployment-Specific Configuration of Coding Agents](https://arxiv.org/abs/2612.08852) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Selecting fewer tools for a deployment may lower coding-agent costs, with savings varying by workload.

- **86.5** · [arxiv:2612.09027](extractions/2026-W53/arxiv-2612-09027.md) · [Sentinel: Vetting Agent Skills at the NLIP Tool Boundary](https://arxiv.org/abs/2612.09027) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Sentinel evaluates skill scanners at the NLIP tool boundary and documents tradeoffs in detection, false blocks and latency.

- **86.5** · [arxiv:2612.10424](extractions/2026-W53/arxiv-2612-10424.md) · [ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration](https://arxiv.org/abs/2612.10424) · q7c  
  Outside the top 25 after score and ID sorting. Specialized multimedia study with combined training and orchestration changes.

- **86.5** · [arxiv:2612.10899](extractions/2026-W53/arxiv-2612-10899.md) · [Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction](https://arxiv.org/abs/2612.10899) · q6c, q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Mathes combines specialized 3D subagents and reusable repair strategies to reconstruct scenes from one image.

- **86.5** · [arxiv:2612.11660](extractions/2026-W53/arxiv-2612-11660.md) · [Customizing Agents from Past Trajectories: An Interaction Design Space and Self-Grounded Probe](https://arxiv.org/abs/2612.11660) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. An interactive tool uses developers’ own session logs to compare ways of turning agent history into reusable instructions.

- **86.5** · [arxiv:2612.11838](extractions/2026-W53/arxiv-2612-11838.md) · [Right Tool, Wrong Task: Stopping Malicious Agent Skills Before They Act](https://arxiv.org/abs/2612.11838) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillMediator checks whether sensitive skill actions fit both the user’s current request and the skill’s declared purpose.

- **86.5** · [arxiv:2612.11982](extractions/2026-W53/arxiv-2612-11982.md) · [FlashMEM: Bridging Agent Memory and Efficient LLM Inference](https://arxiv.org/abs/2612.11982) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. FlashMem retrieves original evidence when needed and reuses cached computation across differently assembled prompts.

- **86.5** · [arxiv:2612.12523](extractions/2026-W53/arxiv-2612-12523.md) · [Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing for AI Agents](https://arxiv.org/abs/2612.12523) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Tool-Prune filters tool descriptions and routes high-confidence requests directly to reduce context and inference costs.

- **86.5** · [arxiv:2612.13150](extractions/2026-W53/arxiv-2612-13150.md) · [Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization](https://arxiv.org/abs/2612.13150) · q3c, q4c, q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Agentic-Grep learns which code matches to show next from agents’ subsequent views, edits, tests and patches.

- **86.5** · [arxiv:2612.14093](extractions/2026-W53/arxiv-2612-14093.md) · [Living, Governed Agent Memory in PostgreSQL (post-graph-rag) - Continuous-Time Decaying Signals, Concept Overlays, and Self-Auditing Ontologies](https://arxiv.org/abs/2612.14093) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study tests PostgreSQL mechanisms for updating agent memory while preserving historical evidence, shared entities and provenance.

- **86.5** · [arxiv:2612.14628](extractions/2026-W53/arxiv-2612-14628.md) · [Which Rules Govern Which Actions: Specification Modeling of Agent Skills](https://arxiv.org/abs/2612.14628) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Remit maps when agent skill rules apply and improves answers to source-based compliance questions.

- **86.5** · [arxiv:2612.14993](extractions/2026-W53/arxiv-2612-14993.md) · [OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision](https://arxiv.org/abs/2612.14993) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. OPSDM uses a privileged teacher and replay to train personalized memory decisions one dialogue chunk at a time.

- **86.5** · [arxiv:2612.18117](extractions/2026-W53/arxiv-2612-18117.md) · [Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents](https://arxiv.org/abs/2612.18117) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Beyond Recall tests whether agents can retrieve and combine visual and document evidence across sessions.

- **86.5** · [arxiv:2612.19018](extractions/2026-W53/arxiv-2612-19018.md) · [HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering](https://arxiv.org/abs/2612.19018) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. HarnessKG searches over the content and structure of external memory and tests reuse across frozen language models.

- **86.5** · [arxiv:2612.19124](extractions/2026-W53/arxiv-2612-19124.md) · [AgenticST: Rethinking Style Transfer with Multi-Agent Collaboration](https://arxiv.org/abs/2612.19124) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. AgenticST organizes multimodal agents to analyze, plan and revise image stylization for each case.

- **86.5** · [arxiv:2612.19903](extractions/2026-W53/arxiv-2612-19903.md) · [NaCo: Visual Context Compression for Native MLLMs via Atomic Cluster--Singleton Coverage](https://arxiv.org/abs/2612.19903) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. NaCo compresses visual context by preserving distinctive regions and sampling fewer tokens from repetitive ones.

- **86.5** · [arxiv:2612.20740](extractions/2026-W53/arxiv-2612-20740.md) · [Test-Time Training for Pretrained LLMs: An Empirical Study of Limited Fast-Weight Utilization](https://arxiv.org/abs/2612.20740) · q3c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. In-Place test-time training changed how models used context despite limited reliance on inference-time weight updates.

- **86.5** · [arxiv:2612.22542](extractions/2026-W53/arxiv-2612-22542.md) · [Hierarchical LLM-as-a-Judge for Enterprise Model Governance: Risk-Aware ML Release Decisions through Context Engineering](https://arxiv.org/abs/2612.22542) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors evaluate structured evidence preparation and hierarchical model judgments for human-supervised release decisions.

- **86.5** · [arxiv:2612.25039](extractions/2026-W53/arxiv-2612-25039.md) · [Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory](https://arxiv.org/abs/2612.25039) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. An LCM-X audit distinguishes retaining individual messages through retries from scoring well on retrieval benchmarks.

- **86.5** · [arxiv:2612.25183](extractions/2026-W53/arxiv-2612-25183.md) · [CERCL: Offline Context Engineering for Single-Inference Root Cause Localization in Microservices](https://arxiv.org/abs/2612.25183) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. CERCL prepares telemetry and prompts offline for one-call microservice diagnosis, with larger reported gains from evidence representation than reasoning instructions.

- **86.5** · [arxiv:2612.27552](extractions/2026-W53/arxiv-2612-27552.md) · [acumen: optimizing package-specific agentic skills](https://arxiv.org/abs/2612.27552) · q6c, q8c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. On decoupler, iterative instruction optimization improved skill use and task success, with gains varying by optimizer.

- **86.5** · [arxiv:2612.28144](extractions/2026-W53/arxiv-2612-28144.md) · [Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems](https://arxiv.org/abs/2612.28144) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study traces deletion errors in three memory systems to how they record source support for individual claims.

- **86.5** · [arxiv:2612.28888](extractions/2026-W53/arxiv-2612-28888.md) · [History-Aware and Scope-Constrained Skill Evolution for Coding Agents](https://arxiv.org/abs/2612.28888) · q6c  
  Outside the top 25 after score and ID sorting. History and scope controls for skill updates change together.

- **86.5** · [arxiv:2612.30302](extractions/2026-W53/arxiv-2612-30302.md) · [Patch-Bench: Evaluating Data and Privilege Minimization in Skill-Using Agents](https://arxiv.org/abs/2612.30302) · q6c, q8c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Patch-Bench evaluates whether agents complete skill-based coding tasks while limiting access to necessary information and privileges.

- **86.5** · [arxiv:2612.30697](extractions/2026-W53/arxiv-2612-30697.md) · [Canaries in the Harness: Investigating Instruction Compliance in Coding Agents](https://arxiv.org/abs/2612.30697) · q6c  
  Outside the top 25 after score and ID sorting. One planted instruction in one model is a narrow proxy for compliance with other rules.

- **86.5** · [arxiv:2612.31834](extractions/2026-W53/arxiv-2612-31834.md) · [Optimizing Latency and Mitigating Context Rot in Asynchronous Recursive Language Models](https://arxiv.org/abs/2612.31834) · q3c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Asynchronous recursion reduced tail latency, while the evidence for improved long-context reasoning remains indirect.

- **86.5** · [arxiv:2612.32455](extractions/2026-W53/arxiv-2612-32455.md) · [MANTA: Information-Adaptive Context Compression via Matryoshka Tokens and Tolerance-Conditioned Allocation](https://arxiv.org/abs/2612.32455) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MANTA assigns more compressed tokens to information-dense chunks and reports gains across matched compression ratios.

- **86.5** · [arxiv:2612.34056](extractions/2026-W53/arxiv-2612-34056.md) · [Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents](https://arxiv.org/abs/2612.34056) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Super-Mem preserves links between compressed memories and reports stronger answers on two long-term memory benchmarks.

- **86.5** · [arxiv:2612.34253](extractions/2026-W53/arxiv-2612-34253.md) · [RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory](https://arxiv.org/abs/2612.34253) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. RepeatMem uses query conditions and reusable session indexes to retrieve more complete conversational evidence.

- **86.5** · [arxiv:2612.35337](extractions/2026-W53/arxiv-2612-35337.md) · [Verification Loops in Agentic Workflows: When They Help, When They Hurt, and Where to Place Them](https://arxiv.org/abs/2612.35337) · q7c  
  Outside the top 25 after score and ID sorting. Conditional theoretical analysis. The empirical policy comparison is exploratory.

- **86.5** · [arxiv:2612.35818](extractions/2026-W53/arxiv-2612-35818.md) · [DEFT: a Metamodel for Agentic Skills](https://arxiv.org/abs/2612.35818) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. DEFT models how agent skills specialize and compose so teams can check workflow contracts before execution.

- **86.5** · [arxiv:2612.36145](extractions/2026-W53/arxiv-2612-36145.md) · [TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval](https://arxiv.org/abs/2612.36145) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TagGraph makes memory retrieval inspectable and reports accuracy gains over lexical and dense baselines, with uncertain gains over hybrid retrieval.

- **86.5** · [arxiv:2612.36225](extractions/2026-W53/arxiv-2612-36225.md) · [ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution](https://arxiv.org/abs/2612.36225) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. ProcEvo trains an orchestrator to credit individual agent transitions based on verified progress toward the task.

- **86.5** · [arxiv:2612.36540](extractions/2026-W53/arxiv-2612-36540.md) · [How Are Agent Skills Licensed? Prevalence, Consistency, Evolution, and Conflicts](https://arxiv.org/abs/2612.36540) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A large marketplace study reports widespread missing or misplaced license declarations in reusable agent skills.

- **86.5** · [arxiv:2612.36849](extractions/2026-W53/arxiv-2612-36849.md) · [Know-Surgery: An Agent-Ready Workbench for Knowledge Injection, Editing, and Unlearning in LLMs and VLMs](https://arxiv.org/abs/2612.36849) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Know-Surgery unifies model knowledge update experiments and tests whether reusable skills help coding agents complete them.

- **86.5** · [arxiv:2612.37363](extractions/2026-W53/arxiv-2612-37363.md) · [Info-Store: Multimodal Information Stores for Long Context Compression](https://arxiv.org/abs/2612.37363) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Info-store learns compact document memories independently of questions and trains a separate adapter to answer queries.

- **86.5** · [arxiv:2612.38115](extractions/2026-W53/arxiv-2612-38115.md) · [SkillSpector: A Pre-Publication Security Control for Agent Skills](https://arxiv.org/abs/2612.38115) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillSpector supports pre-publication review of agent skills by checking package contents together and separating enforced rules from advisory model findings.

- **86.5** · [arxiv:2612.40575](extractions/2026-W53/arxiv-2612-40575.md) · [Ask2Attack: Manipulating LLM Tool Selection through Self-Reported Preferences](https://arxiv.org/abs/2612.40575) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Ask2Attack reports that apparently neutral wording changes can shift model choices among functionally similar tools.

- **86.5** · [arxiv:2612.41075](extractions/2026-W53/arxiv-2612-41075.md) · [Decomposing the Residue of Deletion Requests in Agent Memory](https://arxiv.org/abs/2612.41075) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Remnant shows how retained clues can reveal a deleted city even after all dependent copies are removed.

- **86.5** · [arxiv:2612.41615](extractions/2026-W53/arxiv-2612-41615.md) · [Security of Subagent Delegation in Coding Agents: Risk Depends on the Model and the Attack](https://arxiv.org/abs/2612.41615) · q6c, q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A two-model study finds that mandatory delegation can increase or reduce harm depending on the scenario.

- **86.5** · [arxiv:2612.42782](extractions/2026-W53/arxiv-2612-42782.md) · [Cyrene: Policy Compliance under Agent Context Compaction via Rule Externalization and Enforcement](https://arxiv.org/abs/2612.42782) · q4c, q6c  
  Outside the top 25 after score and ID sorting. Several enforcement and representation changes are combined. Retention and compliance may differ.

- **86.5** · [arxiv:2612.46785](extractions/2026-W53/arxiv-2612-46785.md) · [REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash](https://arxiv.org/abs/2612.46785) · q6c, q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. REDKNOT-MLA proposes reusing model states across agents that read the same documents under different role prompts.

- **86.5** · [arxiv:2612.47059](extractions/2026-W53/arxiv-2612-47059.md) · [Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding](https://arxiv.org/abs/2612.47059) · q3c, q8c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. BIFOCAL reduces long-context draft memory by borrowing distant states from the target model’s cache.

- **86.5** · [arxiv:2612.48676](extractions/2026-W53/arxiv-2612-48676.md) · [When Does Learning to Edit Agent Skills Pay Off? A Finite-Budget Theory of Recursive Self-Improvement](https://arxiv.org/abs/2612.48676) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The analysis identifies when learning to edit agent skills can outperform a fixed editor under the same finite budget.

- **77.5** · [arxiv:2610.23554](extractions/2026-W53/arxiv-2610-23554.md) · [SkillBrowser: Selective Skill Exposure for Scalable Skill-Using Agents](https://arxiv.org/abs/2610.23554) · q4a  
  Outside the top 25 after score and ID sorting. Conditional skill exposure compared to alternatives for tool use.

- **77.5** · [arxiv:2611.34147](extractions/2026-W53/arxiv-2611-34147.md) · [Letting Models Manage Their Own Context: Where We Stand](https://arxiv.org/abs/2611.34147) · q4b  
  Outside the top 25 after score and ID sorting. Model-controlled context editing compared against automatic summaries.

- **77.5** · [arxiv:2612.44826](extractions/2026-W53/arxiv-2612-44826.md) · [SkillMonitor: Applicability-Driven Dynamic Skill Injection for LLM Agents](https://arxiv.org/abs/2612.44826) · q4c  
  Outside the top 25 after score and ID sorting. Contextual skill injection compared to progressive disclosure across benchmarks.

- **73** · [10.64898/2026.11.16.26368234](extractions/2026-W53/medrxiv-10-64898-2026-11-16-26368234.md) · [MRCAT: A multi-agent framework for reliable Mendelian randomization analysis and causal interpretation](https://www.medrxiv.org/content/10.64898/2026.11.16.26368234v1) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MRCAT coordinates agent skills and review for Mendelian randomization, reporting high procedural completion and agreement with expert interpretations.

- **73** · [PMID:41803522](extractions/2026-W53/pmid-41803522.md) · [Comparative Evaluation of Encoder- and Decoder-Based Models for Actionable Findings in CT Reports.](https://pubmed.ncbi.nlm.nih.gov/41803522/) · q5b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study compares encoder and decoder strategies for detecting actionable head CT reports under class imbalance.

- **73** · [PMID:42441473](extractions/2026-W53/pmid-42441473.md) · [Agentic Designer: Progressive Multi-Agent Collaboration for Structure-Aware Interior Layout Generation.](https://pubmed.ncbi.nlm.nih.gov/42441473/) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Agentic Designer uses three cooperating agents to check and refine furniture placement against architectural constraints.

- **73** · [PMID:42536800](extractions/2026-W53/pmid-42536800.md) · [Harnessing the Potential of LLMs in Hospital Management: Insights Into Medical Data Inquiry.](https://pubmed.ncbi.nlm.nih.gov/42536800/) · q1b, q5b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. This study evaluates fine-tuning and few-shot prompting for hospital SQL queries on a local dataset.

- **73** · [PMID:42832759](extractions/2026-W53/pmid-42832759.md) · [Extracting Quality-of-Life Information of Patients Diagnosed With Breast Cancer From Health Care Online Forum Posts Using Open-Source Large Language Models: Algorithm Development and Evaluation Study.](https://pubmed.ncbi.nlm.nih.gov/42832759/) · q5a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study compares prompting and fine-tuning for detecting quality-of-life information in breast cancer forum posts.

- **73** · [PMID:42875268](extractions/2026-W53/pmid-42875268.md) · [Comparative Evaluation of Open-Weight Large Language Models for Pathological Brain MRI Reports Classification: From Prompts to a Fine-Tuned Model.](https://pubmed.ncbi.nlm.nih.gov/42875268/) · q5a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors compare prompting, majority voting and fine-tuning to categorize brain MRI reports.

- **73** · [PMID:42901873](extractions/2026-W53/pmid-42901873.md) · [Using Artificial Intelligence in Qualitative Lupus Pregnancy Research: The Potential of Large Language Models and Prompting Strategies.](https://pubmed.ncbi.nlm.nih.gov/42901873/) · q5a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors compare prompting strategies for recovering human-identified themes in pregnancy interviews with women living with lupus.

- **73** · [PMID:43014990](extractions/2026-W53/pmid-43014990.md) · [Prompt sensitivity affects large language model decision-making in aortic stenosis: a real-world study of severity classification, treatment recommendation and exploratory prognostic analysis.](https://pubmed.ncbi.nlm.nih.gov/43014990/) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Aortic stenosis classification and intervention concordance varied with model and prompt, with no independent prognostic association after adjustment.

- **73** · [PMID:43105473](extractions/2026-W53/pmid-43105473.md) · [Prompt Structure and Dermatologist-Rated Quality of GPT-Generated Home-Care Education for Hidradenitis Suppurativa: A Source-Blinded Evaluation of 16 Plans.](https://pubmed.ncbi.nlm.nih.gov/43105473/) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Dermatologists rated home-care plans from structured prompts more favorably across eight fictional scenarios.

- **73** · [PMID:43112201](extractions/2026-W53/pmid-43112201.md) · [Recovering clinical detail in AI-generated responses for low back pain through prompt design.](https://pubmed.ncbi.nlm.nih.gov/43112201/) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Clinician-directed rewrites of simplified ChatGPT responses received accuracy ratings statistically indistinguishable from professional prompts in a small study.

- **73** · [PMID:43238877](extractions/2026-W53/pmid-43238877.md) · [Specializing Large Language Models for Low-Evidence Clinical Domains: A Comparative Evaluation of AI Agent CASSIE in Chronic Pelvic Pain.](https://pubmed.ncbi.nlm.nih.gov/43238877/) · q1c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Specialist prompting and retrieval changed citation and language measures without a significant overall score improvement in CASSIE’s vignette evaluation.

- **73** · [PMID:43239755](extractions/2026-W53/pmid-43239755.md) · [On-Device Large Language Models for Predicting Daily Mental Well-Being From Multimodal Smartphone Sensing and Social Media Data: Longitudinal Feasibility Study.](https://pubmed.ncbi.nlm.nih.gov/43239755/) · q5c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A small longitudinal study compares prompts, retrieval and fine-tuning for predicting self-reported daily well-being from smartphone data.

- **73** · [arxiv:2610.04195](extractions/2026-W53/arxiv-2610-04195.md) · [MemLeak: Cross-User Semantic Leakage in Multi-Tenant AI Agent Memory](https://arxiv.org/abs/2610.04195) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemLeak evaluates whether shared agent memories respect ownership and tests safeguards against cross-user disclosure.

- **73** · [arxiv:2610.05437](extractions/2026-W53/arxiv-2610-05437.md) · [TeleTune: Evolving Agent Skills From Offline Telemetry](https://arxiv.org/abs/2610.05437) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TeleTune uses prediction errors in offline activity logs to update reusable computer-use skills.

- **73** · [arxiv:2610.06361](extractions/2026-W53/arxiv-2610-06361.md) · [Capability-Driven Self-Evolution of Agent Memory](https://arxiv.org/abs/2610.06361) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. PrisMem improves memory programs by targeting individual capabilities and combining revisions using paired execution traces.

- **73** · [arxiv:2610.07309](extractions/2026-W53/arxiv-2610-07309.md) · [The Right Memory in the Wrong Context: Verifying Retrieval Admissibility in Long-Term Agent Memory](https://arxiv.org/abs/2610.07309) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors assess whether retrieved memories are permissible and trace which exposed facts appear in answers.

- **73** · [arxiv:2610.10071](extractions/2026-W53/arxiv-2610-10071.md) · [HGP:An on-device personalized agent memory via hybrid graph storage](https://arxiv.org/abs/2610.10071) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. HGP combines a lightweight router, typed memory graphs and state tracking for personalized decisions on devices.

- **73** · [arxiv:2610.11858](extractions/2026-W53/arxiv-2610-11858.md) · [Trajectory-Guided Fault Localization for Agent Skill Evolution](https://arxiv.org/abs/2610.11858) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillMorph connects repeated execution failures to specific passages in coding-agent skills before revising them.

- **73** · [arxiv:2610.13075](extractions/2026-W53/arxiv-2610-13075.md) · [LongHarness: Advancing Agentic Reasoning over 100M-Token Corpora via Stateful Evidence Management](https://arxiv.org/abs/2610.13075) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. LongHarness links evidence to evolving conclusions to guide retrieval across very large document collections.

- **73** · [arxiv:2610.14460](extractions/2026-W53/arxiv-2610-14460.md) · [Re-executing Coding-Agent Evaluations: Unchanged Decisions and Unresolved Policy Risk](https://arxiv.org/abs/2610.14460) · q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Two preregistered reruns preserved selected coding-agent decisions while leaving broader grading risks unresolved.

- **73** · [arxiv:2610.15134](extractions/2026-W53/arxiv-2610-15134.md) · [Lumen-bench: Cross-Lingual Safety Gaps and the Say-Do Problem in Tool-Calling Large Language Models](https://arxiv.org/abs/2610.15134) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Lumen-bench finds that agent actions can contradict verbal refusals and that violation rates vary with language and system instructions.

- **73** · [arxiv:2610.15492](extractions/2026-W53/arxiv-2610-15492.md) · [When Tool Knowledge Remains but Access Fails: Factorized Tool Memory for Continual Tool Learning](https://arxiv.org/abs/2610.15492) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Factorized Tool Memory routes requests to frozen planners and beats Progressive-LoRA on a continual tool-learning benchmark.

- **73** · [arxiv:2610.15642](extractions/2026-W53/arxiv-2610-15642.md) · [Recall What Is Missing: Composing Evidence from Long-Term Agent Memory](https://arxiv.org/abs/2610.15642) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemPursuit progressively selects memories that explain parts of the query still missing from earlier selections.

- **73** · [arxiv:2610.15725](extractions/2026-W53/arxiv-2610-15725.md) · [SkillMarker: A KGW-Based Watermarking Method for Agent Skill Ownership Verification](https://arxiv.org/abs/2610.15725) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillMarker embeds watermarks in agent instructions while aiming to preserve task performance and identify copied passages.

- **73** · [arxiv:2610.16144](extractions/2026-W53/arxiv-2610-16144.md) · [Hashrope: A Persistent Data Structure for Mechanisms of LLM Context Management](https://arxiv.org/abs/2610.16144) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Hashrope combines editing and content matching in one persistent structure for managing language model contexts.

- **73** · [arxiv:2610.16895](extractions/2026-W53/arxiv-2610-16895.md) · [Observe, Share, or Predict? Disentangling Partner Information in Embodied Multi-Agent Collaboration](https://arxiv.org/abs/2610.16895) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Observing partners helped simulated teamwork, while explicitly predicting their next actions usually lowered task success.

- **73** · [arxiv:2610.17893](extractions/2026-W53/arxiv-2610-17893.md) · [Training LLMs for Multi-Agent Collaboration with Verifiable Information Rewards](https://arxiv.org/abs/2610.17893) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. CoSIR rewards informative requests, sharing and evidence use in self-play, with reported transfer to seven unseen collaboration tasks.

- **73** · [arxiv:2610.18216](extractions/2026-W53/arxiv-2610-18216.md) · [TextualRL: Textual Reinforcement Learning for Context Management](https://arxiv.org/abs/2610.18216) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TextualRL revises agent instructions by contrasting multiple attempts and adopting proposed changes based on held-out rewards.

- **73** · [arxiv:2610.19062](extractions/2026-W53/arxiv-2610-19062.md) · [RLPE: Teaching LLMs to Prompt with Reinforcement Learning](https://arxiv.org/abs/2610.19062) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. RLPE learns to diagnose task model failures and write a single reusable prompt with no prompt writer needed during deployment.

- **73** · [arxiv:2610.19474](extractions/2026-W53/arxiv-2610-19474.md) · [When Agent Memory Needs to Compute: Evidence Access and Executable Aggregation](https://arxiv.org/abs/2610.19474) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TallyMem combines original trajectories with a reusable ledger to answer questions requiring event aggregation.

- **73** · [arxiv:2610.19836](extractions/2026-W53/arxiv-2610-19836.md) · [EGCForest: Structured Agent Memory Organization for Enterprise Group Chats](https://arxiv.org/abs/2610.19836) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. EGCForest organizes enterprise chat by channel, actor and artifact to recover distributed evidence.

- **73** · [arxiv:2610.20004](extractions/2026-W53/arxiv-2610-20004.md) · [Provable Transformer Context Compression for In-Context Reinforcement Learning](https://arxiv.org/abs/2610.20004) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The paper derives how much context a Transformer needs to reproduce fixed-policy temporal-difference updates and how accuracy degrades below that threshold.

- **73** · [arxiv:2610.20116](extractions/2026-W53/arxiv-2610-20116.md) · [Transparent Context Compaction Improves Commitment Adherence and Reduces Confident Errors in Coding Agents](https://arxiv.org/abs/2610.20116) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Marking context omissions and allowing recovery reduced confident violations of coding-session commitments across four models.

- **73** · [arxiv:2610.20344](extractions/2026-W53/arxiv-2610-20344.md) · [Doc2Harness: Benchmarking LLMs on Long-Horizon Harness Engineering of Coding Agents](https://arxiv.org/abs/2610.20344) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Doc2Harness finds that even the strongest model passes just over half the tests when building an agent harness from documentation.

- **73** · [arxiv:2610.20959](extractions/2026-W53/arxiv-2610-20959.md) · [Same Context, Different Agents: A Behavioral Study of Semantic Layers, Multi-Agent Orchestration and Memory Compaction in Data Agents](https://arxiv.org/abs/2610.20959) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study links data-agent behavior to the accuracy and cost effects of three context management techniques.

- **73** · [arxiv:2610.21073](extractions/2026-W53/arxiv-2610-21073.md) · [Skip the Compressor: Coding Agents Fix More Issues When They Pick Whole Files](https://arxiv.org/abs/2610.21073) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. At equal token budgets, two coding agents fixed more SWE-rebench issues with selected verbatim files than with compressed context or retrieved chunks.

- **73** · [arxiv:2610.21327](extractions/2026-W53/arxiv-2610-21327.md) · [DocPilot: Interactive Agent Orchestration and Training for Long Visual Document Understanding](https://arxiv.org/abs/2610.21327) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. DocPilot trains document agents to choose where to look and how to combine visual and numerical evidence.

- **73** · [arxiv:2610.22195](extractions/2026-W53/arxiv-2610-22195.md) · [HTN-Orchestrate: A Hierarchical Task Network Framework for Multi-Agent Orchestration](https://arxiv.org/abs/2610.22195) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. HTN-Orchestrate delays subtask planning until dependencies resolve and reports gains over three agent frameworks using the same base model.

- **73** · [arxiv:2610.22561](extractions/2026-W53/arxiv-2610-22561.md) · [FRACTAL: A Self-Similar Multi-Agent Orchestration Architecture with Formal Communication, Convergence, and Depth Bounds](https://arxiv.org/abs/2610.22561) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. FRACTAL formalizes recursive multi-agent coordination and illustrates it through qualitative examples.

- **73** · [arxiv:2610.22740](extractions/2026-W53/arxiv-2610-22740.md) · [R$^2$Orch: Recursive Self-Improvement for Agent Orchestration via Self-Play within a Skill-Internalization Loop](https://arxiv.org/abs/2610.22740) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. R²Orch converts failures into skills during self-play and withdraws skills as the orchestrator learns to perform without them.

- **73** · [arxiv:2610.23186](extractions/2026-W53/arxiv-2610-23186.md) · [Code Skill Server: A Large-Scale Search Engine for Code Generation Skills](https://arxiv.org/abs/2610.23186) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Code Skill Server collects and retrieves public skills for code generation tasks.

- **73** · [arxiv:2610.23234](extractions/2026-W53/arxiv-2610-23234.md) · [MultiAgent-OPD: End-to-End Training of Hierarchical Multi-Agent Systems with On-Policy Distillation](https://arxiv.org/abs/2610.23234) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MultiAgent-OPD trains a shared hierarchical team with local teacher feedback for searchers and outcome feedback for other roles.

- **73** · [arxiv:2610.23598](extractions/2026-W53/arxiv-2610-23598.md) · [RL-Guided Temporal Localization for Dual-Channel Retrieval in Long-Horizon Agent Memory](https://arxiv.org/abs/2610.23598) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TIDER predicts when evidence occurred and uses that window to retrieve and rerank memories alongside semantic matches.

- **73** · [arxiv:2610.26433](extractions/2026-W53/arxiv-2610-26433.md) · [The Geometry of Agent Memory: Forecasting Retrieval-Bound Memory Failures, and Characterizing Its Limits](https://arxiv.org/abs/2610.26433) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study finds limited evidence that embedding geometry improves predictions beyond question difficulty and system identity.

- **73** · [arxiv:2610.26770](extractions/2026-W53/arxiv-2610-26770.md) · [HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-offs](https://arxiv.org/abs/2610.26770) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. HarnessPro uses generated tests and execution feedback to evolve coding-agent harnesses for different performance and cost priorities.

- **73** · [arxiv:2610.26840](extractions/2026-W53/arxiv-2610-26840.md) · [LatComm: Reusable Context Compression for Latent Communication between Large Language Models](https://arxiv.org/abs/2610.26840) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. LatComm lets one frozen model encode context once and another selectively read it across questions.

- **73** · [arxiv:2610.27027](extractions/2026-W53/arxiv-2610-27027.md) · [Does Multi-Agent Collaboration Reduce Hallucination in Clinical Tasks?](https://arxiv.org/abs/2610.27027) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors compare rationale factuality and faithfulness across single-model and collaborative clinical task settings.

- **73** · [arxiv:2610.27574](extractions/2026-W53/arxiv-2610-27574.md) · [The Show-Up Attack: When Subagents Win Over Their Supervisor](https://arxiv.org/abs/2610.27574) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study evaluates whether multi-agent supervisors keep delegation within authorized scopes.

- **73** · [arxiv:2610.27655](extractions/2026-W53/arxiv-2610-27655.md) · [Does Multi-Agent Collaboration Pay When Agents Serve Users? Testing Agent Scaling in Dual-Control Settings](https://arxiv.org/abs/2610.27655) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study tests whether a multi-agent advantage transfers to simulated customer interactions under shared token budgets.

- **73** · [arxiv:2610.28116](extractions/2026-W53/arxiv-2610-28116.md) · [AgenTest: Mining Business Rules to Test LLM Agents for Business Logic Bugs](https://arxiv.org/abs/2610.28116) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. AgenTest reports that final-state evaluation misses many business-rule violations during simulated agent interactions.

- **73** · [arxiv:2610.28914](extractions/2026-W53/arxiv-2610-28914.md) · [D-Skill: Distilling Teacher Knowledge through Agent Skills](https://arxiv.org/abs/2610.28914) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. D-Skill distills teacher behavior into a natural-language skill document for use by smaller models at inference.

- **73** · [arxiv:2610.30485](extractions/2026-W53/arxiv-2610-30485.md) · [Why Bother Me Again? Benchmarking Personal Agent Memory for Interaction Preferences](https://arxiv.org/abs/2610.30485) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemPABench tests whether personal agents remember when to clarify, confirm or act as user preferences change.

- **73** · [arxiv:2610.30491](extractions/2026-W53/arxiv-2610-30491.md) · [What the Trace Shows and What the Label Says: Auditing Behavioral Detectors in Agent Evaluation](https://arxiv.org/abs/2610.30491) · q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Agents sometimes corrected faulty calculator outputs without another tool call, so detectors that counted repeat calls missed those corrections.

- **73** · [arxiv:2610.30780](extractions/2026-W53/arxiv-2610-30780.md) · [ABRA: Agent-Bound UI for Human-Agent Communication beyond Chat with Reusable Views](https://arxiv.org/abs/2610.30780) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. ABRA lets people and agents communicate through shared interactive views with task-specific meanings.

- **73** · [arxiv:2610.31013](extractions/2026-W53/arxiv-2610-31013.md) · [Multi-Tool Selection for Robotic Systems: Comparing Semantic Retrieval and LLM](https://arxiv.org/abs/2610.31013) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study compares three local retrieval strategies with a cloud model for selecting robot tools.

- **73** · [arxiv:2610.31148](extractions/2026-W53/arxiv-2610-31148.md) · [Prompt Sensitivity in Tool-Augmented Model Comparisons](https://arxiv.org/abs/2610.31148) · q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Tools can improve accuracy while increasing sensitivity of model rankings to wording, partly through changes in call frequency.

- **73** · [arxiv:2610.32345](extractions/2026-W53/arxiv-2610-32345.md) · [DeepAVR: Deep Analysis via Multi-Agent Collaboration for Automated Vulnerability Repair](https://arxiv.org/abs/2610.32345) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. DeepAVR uses multi-agent feedback to assess and revise software repairs.

- **73** · [arxiv:2610.33006](extractions/2026-W53/arxiv-2610-33006.md) · [Linear-Time Context Compression with State-Space Encoding](https://arxiv.org/abs/2610.33006) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Boa compresses each query’s context in one linear-time pass before a frozen language model reads it.

- **73** · [arxiv:2610.33015](extractions/2026-W53/arxiv-2610-33015.md) · [SLICE-Mem: Salience-Gated Lightweight Information Curation for Efficient LLM Agent Memory](https://arxiv.org/abs/2610.33015) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SLICE-Mem filters user turns and extracts concise memories without online generative calls.

- **73** · [arxiv:2610.34073](extractions/2026-W53/arxiv-2610-34073.md) · [Memory Tax: Dissecting the Net Value of Agent Memory](https://arxiv.org/abs/2610.34073) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study examines how reorganizing agent histories can conceal evidence and hurt performance relative to raw retrieval.

- **73** · [arxiv:2610.34847](extractions/2026-W53/arxiv-2610-34847.md) · [Ethics by Configuration: AI Ethics Principles in Coding Agent Instructions](https://arxiv.org/abs/2610.34847) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors find that coding-agent ethics instructions focus mainly on developers and maintainers and appear more frequently in task-specific skills.

- **73** · [arxiv:2610.35215](extractions/2026-W53/arxiv-2610-35215.md) · [SkillLifeBench: Benchmarking Security Across the Lifecycle of Agent Skills](https://arxiv.org/abs/2610.35215) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SkillLifeBench evaluates whether web agents can maintain safe task completion as reusable skills change.

- **73** · [arxiv:2610.35426](extractions/2026-W53/arxiv-2610-35426.md) · [Intent-Preserving Adversarial User Simulation for Multi-Turn Agent Evaluation](https://arxiv.org/abs/2610.35426) · q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. StressSim optimizes simulated user behavior to reveal multi-turn agent failures while aiming to preserve the user’s intent.

- **73** · [arxiv:2610.38209](extractions/2026-W53/arxiv-2610-38209.md) · [Is it my preference? Role Grounding Attack against Agent's Memory via Social Interaction](https://arxiv.org/abs/2610.38209) · q6a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study examines whether agents retain the correct owner of preferences learned through social interactions.

- **73** · [arxiv:2610.39109](extractions/2026-W53/arxiv-2610-39109.md) · [PCM: A Proof-Carrying Message Protocol for Verifiable Multi-Agent Communication](https://arxiv.org/abs/2610.39109) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. PCM verifies agent claims and delegated authority against independently attested records.

- **73** · [arxiv:2610.39790](extractions/2026-W53/arxiv-2610-39790.md) · [Long-Term Agent Memory through Complementary Curation and Consolidation](https://arxiv.org/abs/2610.39790) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A dialogue agent consolidates episodes and structured relationships to improve long-term recall on two benchmarks.

- **73** · [arxiv:2610.39927](extractions/2026-W53/arxiv-2610-39927.md) · [Learning Calibrated Confidence for Multi-Agent Collaboration](https://arxiv.org/abs/2610.39927) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MASCAL trains collaborating agents to communicate confidence and use it in verification decisions.

- **73** · [arxiv:2610.40943](extractions/2026-W53/arxiv-2610-40943.md) · [Kernel-based Interpolatory Methods for Context Compression of Attention Mechanisms](https://arxiv.org/abs/2610.40943) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors approximate attention using kernel interpolation to compress cached keys and values.

- **73** · [arxiv:2610.41291](extractions/2026-W53/arxiv-2610-41291.md) · [In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents](https://arxiv.org/abs/2610.41291) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. ASTC compresses context inside hybrid recurrent attention models while preserving exact values as ordinary tokens.

- **73** · [arxiv:2611.00518](extractions/2026-W53/arxiv-2611-00518.md) · [Agentic Context Management for Multi-Turn Human-AI Conversations](https://arxiv.org/abs/2611.00518) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. AC3 rebuilds task requirements from user messages to reduce the influence of earlier assistant errors, with mixed gains across settings.

- **73** · [arxiv:2611.00737](extractions/2026-W53/arxiv-2611-00737.md) · [Can Jev Improve Demonstration Retrieval for In-Context Learning?](https://arxiv.org/abs/2611.00737) · q5a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study tests whether Jev’s probabilistic judgments can train an efficient ranker for in-context examples.

- **73** · [arxiv:2611.00779](extractions/2026-W53/arxiv-2611-00779.md) · [Who Schedules Agent Memory? A Sidecar Approach to Long-Horizon Tasks](https://arxiv.org/abs/2611.00779) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemSidecar moves memory scheduling off the main agent through event triggers or a second agent that anticipates queries.

- **73** · [arxiv:2611.01219](extractions/2026-W53/arxiv-2611-01219.md) · [The Brittle Compass: Navigating LLM Prompt Sensitivity in Slovak Migration Media Discourse](https://arxiv.org/abs/2611.01219) · q8a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A Slovak media study finds stronger sensitivity to task instructions than prompt language, with larger models more robust to changes.

- **73** · [arxiv:2611.01304](extractions/2026-W53/arxiv-2611-01304.md) · [When LLMs Modify Themselves: Convergence, Values, and Stopping in Iterative Self-Improvement](https://arxiv.org/abs/2611.01304) · q1a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Stopping during system prompt revision tracked model identity more closely than the assigned objective in 54 experiments.

- **73** · [arxiv:2611.01563](extractions/2026-W53/arxiv-2611-01563.md) · [CHATDIFY: Automating End-to-End Dify Workflow Synthesis from Natural Language via Multi-Agent Collaboration](https://arxiv.org/abs/2611.01563) · q7a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. ChatDify turns natural-language requests into Dify workflows through coordinated planning, execution and review.

- **73** · [arxiv:2611.01718](extractions/2026-W53/arxiv-2611-01718.md) · [Delivered, Not Used: Evaluating Agent Memory at Its Point of Use](https://arxiv.org/abs/2611.01718) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemUse traces delivered memories through later coding actions and flags benefits and harms hidden by final task outcomes.

- **73** · [arxiv:2611.02676](extractions/2026-W53/arxiv-2611-02676.md) · [Does the Judge See What the Evaluation Requires? Input Assurance for LLM Agent Evaluation](https://arxiv.org/abs/2611.02676) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The audit tests whether model judges actually receive the agent evidence an evaluation requires.

- **73** · [arxiv:2611.02912](extractions/2026-W53/arxiv-2611-02912.md) · [A State Change Is Local, Its Consequences Are Not: Dependency-Aware State Revision for Long-Term Agent Memory](https://arxiv.org/abs/2611.02912) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. StateGraph tracks which beliefs lose support after a fact changes, with preliminary evidence of larger gains for longer dependency chains.

- **73** · [arxiv:2611.03930](extractions/2026-W53/arxiv-2611-03930.md) · [What Is This Memory Useful For? Measuring Task-Conditioned Utility in Long-Term Agent Memory](https://arxiv.org/abs/2611.03930) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Raw memories helped factual recall more than tested summaries, with benefits depending on the task and reader.

- **73** · [arxiv:2611.06389](extractions/2026-W53/arxiv-2611-06389.md) · [MA-Mesh: Resilient Multi-Agent Collaboration via Role-based Self-Healing](https://arxiv.org/abs/2611.06389) · q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MA-Mesh lets agents evaluate peers and reassign work when individual subtasks fail.

- **73** · [arxiv:2611.06803](extractions/2026-W53/arxiv-2611-06803.md) · [Task-Efficient Agent Evaluation Using Cached Traces](https://arxiv.org/abs/2611.06803) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Cached execution summaries help estimate new agents’ benchmark scores from a small number of task runs.

- **73** · [arxiv:2611.08341](extractions/2026-W53/arxiv-2611-08341.md) · [Enhancing Local and Global Structure in Compressed AI Agent Memory](https://arxiv.org/abs/2611.08341) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Penalizing near and far ranking errors during compression reportedly preserves broad memory structure better than reconstruction alone.

- **73** · [arxiv:2611.11840](extractions/2026-W53/arxiv-2611-11840.md) · [Correct Answers from Insufficient Histories: A Controlled Study of Agent Memory Evaluation](https://arxiv.org/abs/2611.11840) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Two models often matched hidden answers even when the device logs they saw could support different answers.

- **73** · [arxiv:2611.13651](extractions/2026-W53/arxiv-2611-13651.md) · [DrugCoding: A Scientific Programming Agent for Drug Discovery](https://arxiv.org/abs/2611.13651) · q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study evaluates DrugCoding against other agents on multi-turn scientific tool use.

- **73** · [arxiv:2611.14493](extractions/2026-W53/arxiv-2611-14493.md) · [Comparative Analysis of Agent Evaluation Frameworks: Stability, Detection, and Discovery in Enterprise Analytics Agents](https://arxiv.org/abs/2611.14493) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A comparison of three evaluation frameworks finds that access to execution traces helped reduce false alarms.

- **73** · [arxiv:2611.15268](extractions/2026-W53/arxiv-2611-15268.md) · [Knowledge in the Harness, Reliability in the Weights: Teacher-Free Co-Evolution of an LLM Agent](https://arxiv.org/abs/2611.15268) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The agent revises its own skill instructions and trains on conversations to improve policy adherence without a stronger teacher model.

- **73** · [arxiv:2611.16485](extractions/2026-W53/arxiv-2611-16485.md) · [Contain, Conform, Compare (Extended Version): A Red-Teamed Evaluation Kit for Small Coding Agents and the Full Record of Its Experiments](https://arxiv.org/abs/2611.16485) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The evaluation kit tests prompt consistency and finds that initial coding-agent gains can disappear on fresh tasks.

- **73** · [arxiv:2611.18471](extractions/2026-W53/arxiv-2611-18471.md) · [Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation](https://arxiv.org/abs/2611.18471) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Verification Transport measures how hiding and restoring execution evidence affects agents’ evaluation verdicts.

- **73** · [arxiv:2611.19614](extractions/2026-W53/arxiv-2611-19614.md) · [A Hierarchical Statistical Framework for Evaluating Agent Reliability](https://arxiv.org/abs/2611.19614) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The paper derives hierarchical uncertainty estimates for agent pass metrics across scenarios, task instances and repeated executions.

- **73** · [arxiv:2611.20031](extractions/2026-W53/arxiv-2611-20031.md) · [Towards Agentic Scientific Discovery in Distributed Systems](https://arxiv.org/abs/2611.20031) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study finds task-dependent benefits from adaptive tool selection when fitting a shared equation across distributed datasets.

- **73** · [arxiv:2611.21019](extractions/2026-W53/arxiv-2611-21019.md) · [MemDoctor: Stage-wise Error Attribution and Repair for MLLM Agent Memory](https://arxiv.org/abs/2611.21019) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemDoctor traces incorrect answers back through memory operations to identify and repair earlier errors.

- **73** · [arxiv:2611.21478](extractions/2026-W53/arxiv-2611-21478.md) · [Jetriever: Shifting Agent Memory Retrieval from Similarity to Utility](https://arxiv.org/abs/2611.21478) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Jetriever improved retrieval of indirectly relevant memories by ranking predicted usefulness across all stored exchanges.

- **73** · [arxiv:2611.21956](extractions/2026-W53/arxiv-2611-21956.md) · [Eight in Ten LLMs Leak System-Prompt Secrets: Nevan, an Agentic Capture-the-Flag Study](https://arxiv.org/abs/2611.21956) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A controlled audit finds that most tested models disclosed a protected synthetic string at least once.

- **73** · [arxiv:2611.23203](extractions/2026-W53/arxiv-2611-23203.md) · [Identifying and Repairing Energy Smells with Agent Skills](https://arxiv.org/abs/2611.23203) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. DR. GREENS guides Python agents to identify energy waste and check whether edits save energy while preserving behavior.

- **73** · [arxiv:2611.26296](extractions/2026-W53/arxiv-2611-26296.md) · [SKILL.PNG: Learning Agent Skills in Pixel Space](https://arxiv.org/abs/2611.26296) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Skill.png encodes agent instructions in optimized image inputs and tests their efficiency and transfer across vision-language models.

- **73** · [arxiv:2611.26427](extractions/2026-W53/arxiv-2611-26427.md) · [MemFolder: Structure-Guided Memory Folding for Efficient Agent Memory Management](https://arxiv.org/abs/2611.26427) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemFolder groups compatible memories and compresses their contents while checking whether key facts remain recoverable.

- **73** · [arxiv:2611.27139](extractions/2026-W53/arxiv-2611-27139.md) · [Do Senior Agents Do Their Job? Measuring Role Integrity in How LLM Agents Use Subordinate Material](https://arxiv.org/abs/2611.27139) · q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. RI-Bench tests how senior agents handle subordinate evidence and whether role instructions improve adherence to assigned duties.

- **73** · [arxiv:2611.27444](extractions/2026-W53/arxiv-2611-27444.md) · [Silent Arbitration: How Large Language Models Resolve Co-Authoritative Conflicting Instructions](https://arxiv.org/abs/2611.27444) · q5b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Models often resolve competing persona instructions without disclosing the conflict, even when they can identify it on request.

- **73** · [arxiv:2611.28173](extractions/2026-W53/arxiv-2611-28173.md) · [Selective Verification in Multi-Agent Orchestration with Large Language Models](https://arxiv.org/abs/2611.28173) · q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A voting model shows how shared failures can reverse the advantage of selectively verifying close agent votes.

- **73** · [arxiv:2611.30130](extractions/2026-W53/arxiv-2611-30130.md) · [When Does Optical Context Compression Pay Off? A Decode-Aware Cost Analysis of Reasoning VLMs](https://arxiv.org/abs/2611.30130) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study accounts for output tokens when estimating whether optical context compression reduces the total cost of document reasoning.

- **73** · [arxiv:2611.30259](extractions/2026-W53/arxiv-2611-30259.md) · [Attributing Security Outcomes in LLM-Agent Evaluations: The Role of Content-Free State](https://arxiv.org/abs/2611.30259) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TARE tests whether reported security effects remain distinguishable from incidental variation in evaluation conditions.

- **73** · [arxiv:2611.30494](extractions/2026-W53/arxiv-2611-30494.md) · [Revisiting LLMs as Context Engineers](https://arxiv.org/abs/2611.30494) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Models struggled to extract reusable instructions when prior reasoning failures varied widely.

- **73** · [arxiv:2611.31539](extractions/2026-W53/arxiv-2611-31539.md) · [Agent Evaluation Without Ground Truth: A Null Proportion Perspective](https://arxiv.org/abs/2611.31539) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A statistical framework bounds agent quality from noisy experimental evidence across adaptively chosen decisions.

- **73** · [arxiv:2611.32710](extractions/2026-W53/arxiv-2611-32710.md) · [Red-Teaming a Sovereign LLM, Its Reasoning and Its Training Stages](https://arxiv.org/abs/2611.32710) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Multilingual tests suggest that confidentiality instructions alone can leave sensitive information exposed in answers and reasoning traces.

- **73** · [arxiv:2611.33005](extractions/2026-W53/arxiv-2611-33005.md) · [Leto: Utility-Centric Agent Memory](https://arxiv.org/abs/2611.33005) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Leto uses observed response outcomes to improve which past information an agent retrieves for future requests.

- **73** · [arxiv:2611.33174](extractions/2026-W53/arxiv-2611-33174.md) · [MGMem: An Efficient, Deterministic, and Provenance-Preserving Framework for Long-Horizon Agent Memory](https://arxiv.org/abs/2611.33174) · q4a  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MGMem retrieves original dialogue through recurring mentions across sessions without generative indexing calls.

- **73** · [arxiv:2611.34432](extractions/2026-W53/arxiv-2611-34432.md) · [Evaluating Aviation Safety Knowledge Extraction with SmolLM2: From Zero-Shot to Retrieval-Grounded Prompting](https://arxiv.org/abs/2611.34432) · q5b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Four prompting strategies expose tradeoffs between grounding, structure and relation extraction in aviation reports.

- **73** · [arxiv:2611.35282](extractions/2026-W53/arxiv-2611-35282.md) · [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282) · q1b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The authors investigate whether editable optimized prompts make reward hacking easier to identify and remove.

- **73** · [arxiv:2611.35443](extractions/2026-W53/arxiv-2611-35443.md) · [When Does a Memory Descendant Need Repair? Structural Lineage vs. Stale State in Persistent Agent Memory](https://arxiv.org/abs/2611.35443) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Selective dependency tracking reached most stale conclusions in controlled agent memories, with smaller potential savings on public lookup chains.

- **73** · [arxiv:2611.35510](extractions/2026-W53/arxiv-2611-35510.md) · [ClawShiftBench: Measuring Cross-Contract Conclusion Portability in Skill-Dependent Agent Evaluation](https://arxiv.org/abs/2611.35510) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. ClawShiftBench tests whether conclusions about agent skills and model choice survive changes in the execution environment.

- **73** · [arxiv:2611.36401](extractions/2026-W53/arxiv-2611-36401.md) · [Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models](https://arxiv.org/abs/2611.36401) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Runtime memory safeguards improved protection in a synthetic office workflow while requiring more user confirmations.

- **73** · [arxiv:2611.39113](extractions/2026-W53/arxiv-2611-39113.md) · [Repairing Model Context Protocol Software: Fix Patterns, Benchmark, and Agent Evaluation](https://arxiv.org/abs/2611.39113) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MCP-RepairBench tests agent repairs against real server bugs, including exact response and configuration requirements.

- **73** · [arxiv:2611.39541](extractions/2026-W53/arxiv-2611-39541.md) · [GateAudit: Exact-Rational Risk-Limiting Audits with Causal Envelopes and Adaptive Re-Anchoring for Executable Agent Evaluation](https://arxiv.org/abs/2611.39541) · q8b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. GateAudit seeks to certify an agent benchmark winner with fewer executions under explicit assumptions about possible outcomes.

- **73** · [arxiv:2611.40323](extractions/2026-W53/arxiv-2611-40323.md) · [When Does Query Expansion Help Agent Memory? A Multi-Seed Study of Selective Expansion and Gate Reliability](https://arxiv.org/abs/2611.40323) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Selective query expansion reduced token use, but the proposed gate showed no reliable benefit over random selection.

- **73** · [arxiv:2611.40848](extractions/2026-W53/arxiv-2611-40848.md) · [ClayBench: Evaluating Text-to-Clay-to-Video Generation](https://arxiv.org/abs/2611.40848) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. ClayBench tracks where staging, motion and timing instructions break down between 3D layouts and rendered videos.

- **73** · [arxiv:2611.41367](extractions/2026-W53/arxiv-2611-41367.md) · [Conflict-Aware Retrieval-Augmented Generation: Knowledge Conflict Detection, Reranking, and Adaptive Context Selection](https://arxiv.org/abs/2611.41367) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A retrieval system flags document conflicts during ingestion and answering, reducing contradictory evidence in revision-heavy tests.

- **73** · [arxiv:2611.41382](extractions/2026-W53/arxiv-2611-41382.md) · [Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems](https://arxiv.org/abs/2611.41382) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Deterministic arbitration preserved disputed memory entries and reduced incorrect overwrites while deciding fewer cases.

- **73** · [arxiv:2612.00411](extractions/2026-W53/arxiv-2612-00411.md) · [FormalClaw: Reliable Agent Communication through Verification-Grounded Protocol](https://arxiv.org/abs/2612.00411) · q7b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. FormalClaw makes specifications and evidence part of agent communication during execution.

- **73** · [arxiv:2612.01503](extractions/2026-W53/arxiv-2612-01503.md) · [DC-Bench: Does Agent Memory Keep What Decisions Depend On?](https://arxiv.org/abs/2612.01503) · q4b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. DC-Bench finds that recovering decision-critical memories is easier than using them to choose the correct next action.

- **73** · [arxiv:2612.03603](extractions/2026-W53/arxiv-2612-03603.md) · [Specification-Driven AI Integration for the Educational Component Lifecycle: Mapping Spec-Driven Development to AI-Agent Skills for Teachers](https://arxiv.org/abs/2612.03603) · q6b  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Edu-spec gives teaching agents course-specific requirements and checks for completing different kinds of materials.

- **73** · [arxiv:2612.08451](extractions/2026-W53/arxiv-2612-08451.md) · [EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization](https://arxiv.org/abs/2612.08451) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. EffiMem adjusts retained visual detail and cache updates according to predicted decision loss and execution cost.

- **73** · [arxiv:2612.09200](extractions/2026-W53/arxiv-2612-09200.md) · [Marginal-Utility Gating: Context Engineering by Answer-Movement, Not Intrinsic Relevance](https://arxiv.org/abs/2612.09200) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MUG uses answer changes to screen retrieved passages, but their usefulness depends on evidence reliability.

- **73** · [arxiv:2612.09314](extractions/2026-W53/arxiv-2612-09314.md) · [Do AI Agent Teams Earn Their Keep? What Recursive Collective Intelligence Can Take Over from Human Oversight](https://arxiv.org/abs/2612.09314) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Delegation correlated with fewer reported failures while developers continued steering the work and solo retries remained competitive.

- **73** · [arxiv:2612.09352](extractions/2026-W53/arxiv-2612-09352.md) · [B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating](https://arxiv.org/abs/2612.09352) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. B-Skill trains a model to generate or revise reusable instructions using evidence from the agent that follows them.

- **73** · [arxiv:2612.11599](extractions/2026-W53/arxiv-2612-11599.md) · [Beyond Error Detection: Uncertainty Reveals Repairability at Tool-Selection Boundaries](https://arxiv.org/abs/2612.11599) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. LoTIS examines whether uncertainty at tool selection predicts the benefit of switching models.

- **73** · [arxiv:2612.12108](extractions/2026-W53/arxiv-2612-12108.md) · [A Write-Path Reconciliation Leak in Shared Agent Memory](https://arxiv.org/abs/2612.12108) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A shared-memory audit finds that enforcing ownership during reconciliation can prevent cross-user disclosure missed by read controls.

- **73** · [arxiv:2612.12621](extractions/2026-W53/arxiv-2612-12621.md) · [MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory](https://arxiv.org/abs/2612.12621) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MADE estimates how selected memories favor declared values and links pre-generation exposure to subsequent response shifts.

- **73** · [arxiv:2612.13022](extractions/2026-W53/arxiv-2612-13022.md) · [Encode Alone, Compose Together: Private Depth and the Composition Gap in Latent Multi-Agent Communication](https://arxiv.org/abs/2612.13022) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Varying when workers share representations reveals a gap between fact recall and successful composition.

- **73** · [arxiv:2612.15697](extractions/2026-W53/arxiv-2612-15697.md) · [Harness/Model Co-Design at the Architectural Level via Programmable Latent Context](https://arxiv.org/abs/2612.15697) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Learned latent inputs let frozen models access compacted trajectories, retrieval results and subagent histories.

- **73** · [arxiv:2612.15908](extractions/2026-W53/arxiv-2612-15908.md) · [Can Weight-Space Programming Misalign LLMs?](https://arxiv.org/abs/2612.15908) · q1c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Direct weight changes induced conflicting rankings and recommendations across three Qwen sizes, with accuracy costs elsewhere.

- **73** · [arxiv:2612.16525](extractions/2026-W53/arxiv-2612-16525.md) · [M-Claw: Synthesizing High-Quality Multilingual Instruction Data through Expert-Guided Multi-Agent Collaboration](https://arxiv.org/abs/2612.16525) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. M-Claw combines language-specific example revision with dataset-wide planning to produce multilingual instruction data.

- **73** · [arxiv:2612.20687](extractions/2026-W53/arxiv-2612-20687.md) · [MSFC: Learning Utility-Aware Context Selection for Tool Calling in Large Language Models](https://arxiv.org/abs/2612.20687) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MSFC selects demonstrations for expected tool-call accuracy and reports gains on a combined ToolACE, Hammer and xLAM benchmark.

- **73** · [arxiv:2612.21429](extractions/2026-W53/arxiv-2612-21429.md) · [LangState: Evaluating What Multilingual Agent Memory Keeps After a Correction](https://arxiv.org/abs/2612.21429) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. LangState checks whether multilingual memory preserves unaffected facts and applies corrections at the right time.

- **73** · [arxiv:2612.22551](extractions/2026-W53/arxiv-2612-22551.md) · [Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark](https://arxiv.org/abs/2612.22551) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. At similar token savings, compression methods preserved different evidence depending on whether facts appeared in logs, records or prose.

- **73** · [arxiv:2612.23566](extractions/2026-W53/arxiv-2612-23566.md) · [TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making](https://arxiv.org/abs/2612.23566) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TradingTeam tests dynamic specialist selection and explicit programmatic aggregation in financial decision benchmarks.

- **73** · [arxiv:2612.25438](extractions/2026-W53/arxiv-2612-25438.md) · [Temporal Accuracy Changes and Prompt Sensitivity in Zero-Shot LLM Classifiers](https://arxiv.org/abs/2612.25438) · q8c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study examines how prompt choice, class support and label interpretation affect estimates of classifier drift.

- **73** · [arxiv:2612.27210](extractions/2026-W53/arxiv-2612-27210.md) · [Image to Code to Image: Bridging the Photorealism Gap with Coding Agent Harness](https://arxiv.org/abs/2612.27210) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A photographic rendering harness improved two image similarity metrics for coding agents, with a realism gap remaining.

- **73** · [arxiv:2612.30917](extractions/2026-W53/arxiv-2612-30917.md) · [Beyond AI for Software Engineering: When Agent Skills Leave the Codebase](https://arxiv.org/abs/2612.30917) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. GitSkills data suggest that agent instructions for professional tasks spread across repositories despite limited recorded evidence of domain review.

- **73** · [arxiv:2612.31936](extractions/2026-W53/arxiv-2612-31936.md) · [Skill2Env: Reinforcing Agents with Collective Skills](https://arxiv.org/abs/2612.31936) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Skill2Env turns public agent skills into executable training environments and evaluates task performance and adherence to source workflows.

- **73** · [arxiv:2612.32876](extractions/2026-W53/arxiv-2612-32876.md) · [Security Challenges and Malicious Skills in AI Agent Ecosystems](https://arxiv.org/abs/2612.32876) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The paper argues that skill integrity reviews need to account for runtime dependencies, remote instructions and persistent state.

- **73** · [arxiv:2612.33864](extractions/2026-W53/arxiv-2612-33864.md) · [S1Skills: Selecting Agent Skills with LLM-Judge Accuracy at Retrieval Speed](https://arxiv.org/abs/2612.33864) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. S1Skills assigns skill retrieval to a fast external model so the main agent can focus on task execution.

- **73** · [arxiv:2612.33988](extractions/2026-W53/arxiv-2612-33988.md) · [Rollout Reuse and Allocation in Two-Stage LLM Agent Evaluation](https://arxiv.org/abs/2612.33988) · q8c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A two-stage estimator reuses early agent evaluations while accounting for adaptive sampling decisions.

- **73** · [arxiv:2612.34037](extractions/2026-W53/arxiv-2612-34037.md) · [T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory](https://arxiv.org/abs/2612.34037) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. T-MEM combines version histories with semantic retrieval to recover current user information and flag inconsistent evidence.

- **73** · [arxiv:2612.34423](extractions/2026-W53/arxiv-2612-34423.md) · [RoboColon: Evidence-Grounded Multi-Agent Collaboration for Trustworthy Polyp Diagnosis](https://arxiv.org/abs/2612.34423) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. RoboColon constrains agent debate to specific diagnostic claims supported by images and guidelines.

- **73** · [arxiv:2612.36217](extractions/2026-W53/arxiv-2612-36217.md) · [BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory](https://arxiv.org/abs/2612.36217) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. BeliefGraph applies team-authored rules to conflicting memories at write time and evaluates lasting repairs separately from answer accuracy.

- **73** · [arxiv:2612.37218](extractions/2026-W53/arxiv-2612-37218.md) · [Mutation Testing for Assessing RAG Pipeline Reliability: The System Prompt as the Primary Grounding Mechanism](https://arxiv.org/abs/2612.37218) · q1c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. In a multilingual rare-book system, removing the grounding instruction increased hallucination while retrieval changes mainly affected relevance.

- **73** · [arxiv:2612.38377](extractions/2026-W53/arxiv-2612-38377.md) · [Trace Bilevel Skills: Learning Reusable Agent Skills from Execution Traces](https://arxiv.org/abs/2612.38377) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TBS uses deployment feedback to decide which execution traces to retain and how they should change reusable agent skills.

- **73** · [arxiv:2612.38409](extractions/2026-W53/arxiv-2612-38409.md) · [When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments](https://arxiv.org/abs/2612.38409) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Selective memory updates helped agents respond to changed rules while retaining still-valid neighboring instructions.

- **73** · [arxiv:2612.39410](extractions/2026-W53/arxiv-2612-39410.md) · [E-LongRAG: Adaptive Post-Retrieval Filtering for Efficient Long-Context Retrieval-Augmented Generation](https://arxiv.org/abs/2612.39410) · q3c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Adaptive paragraph filtering shortened long retrieval prompts while reportedly maintaining exact match on a small HotpotQA evaluation.

- **73** · [arxiv:2612.39604](extractions/2026-W53/arxiv-2612-39604.md) · [Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The method converts video to editable 3D programs and uses visual feedback to refine instruction-guided changes.

- **73** · [arxiv:2612.42034](extractions/2026-W53/arxiv-2612-42034.md) · [From Permission Grants to Agent Delegation: How Users Understand and Manage AI Agent Authorization](https://arxiv.org/abs/2612.42034) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Participants distinguished granting an agent a capability from authorizing its use in a particular context.

- **73** · [arxiv:2612.42692](extractions/2026-W53/arxiv-2612-42692.md) · [SMARTool: Structured Memory-Augmented Retrieval for Realistic Multi-Turn Tool Selection](https://arxiv.org/abs/2612.42692) · q6c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SMARTool learns to retrieve history records that help distinguish similar tools when current requests omit key details.

- **73** · [arxiv:2612.43082](extractions/2026-W53/arxiv-2612-43082.md) · [Cost or Coverage: Agent Orchestration under Access Scopes](https://arxiv.org/abs/2612.43082) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. A controlled benchmark tests how orchestrators select agents under overlapping access rights and unequal costs.

- **73** · [arxiv:2612.43553](extractions/2026-W53/arxiv-2612-43553.md) · [Beyond Oracle Headroom: Evaluating Context Selection in Tabular Foundation Models](https://arxiv.org/abs/2612.43553) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Across TabPFN and TabICL experiments, query-specific context selection offered little clear advantage over simpler alternatives.

- **73** · [arxiv:2612.45072](extractions/2026-W53/arxiv-2612-45072.md) · [TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory](https://arxiv.org/abs/2612.45072) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. The study assesses whether Graphiti memory updates and safeguards reliably correct misinformation.

- **73** · [arxiv:2612.45869](extractions/2026-W53/arxiv-2612-45869.md) · [TeamworkBench: A Paradigm-Agnostic Benchmark for Multi-Agent Collaboration in Minecraft](https://arxiv.org/abs/2612.45869) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. TeamworkBench lets agents organize freely and finds that collaboration rankings change across construction tasks.

- **73** · [arxiv:2612.46553](extractions/2026-W53/arxiv-2612-46553.md) · [The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems](https://arxiv.org/abs/2612.46553) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. Vayl experiments suggest that specifying which memory slots hold lists matters more than supplying names alone.

- **73** · [arxiv:2612.47006](extractions/2026-W53/arxiv-2612-47006.md) · [MemResidue: Measuring Risk Propagation in Evolving Agent Memory](https://arxiv.org/abs/2612.47006) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemResidue tracks how risky information survives memory updates after its original source disappears.

- **73** · [arxiv:2612.47304](extractions/2026-W53/arxiv-2612-47304.md) · [Multi-Hop Memory Propagation Attacks in Multi-Agent Systems](https://arxiv.org/abs/2612.47304) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. MemProp documents a reported risk of persistent memory carrying unsafe instructions across cooperating agents.

- **73** · [arxiv:2612.47959](extractions/2026-W53/arxiv-2612-47959.md) · [SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory](https://arxiv.org/abs/2612.47959) · q4c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. SparseMem retrieves indirect conversational evidence using sparse representations without calling a language model to construct memory.

- **73** · [arxiv:2612.48473](extractions/2026-W53/arxiv-2612-48473.md) · [Task-Bound, Claim-Rich Authentication for Agent-to-Agent Communication](https://arxiv.org/abs/2612.48473) · q7c  
  Outside the top 25 after score and ID sorting. Related design evidence with limits on direct transfer. An A2A authentication proposal combines asynchronous identity checks with context-dependent claims for long-running tasks.

## Evidence or relevance requires review

- **86.5** · [PMID:42479520](extractions/2026-W53/pmid-42479520.md) · [VCF-CLIP: Visual Context-Driven Fine-Grained Prompt Learning for Zero-Shot Anomaly Detection.](https://pubmed.ncbi.nlm.nih.gov/42479520/) · q1b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. VCF-CLIP learns prompts from visual context for zero-shot anomaly detection.

- **86.5** · [arxiv:2610.04672](extractions/2026-W53/arxiv-2610-04672.md) · [MASBench: Benchmarking LLM-based Multi-Agent Collaboration under Partial Observability](https://arxiv.org/abs/2610.04672) · q7a, q8a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. MASBench compares collaboration mechanisms when each agent sees only part of the environment.

- **86.5** · [arxiv:2610.06695](extractions/2026-W53/arxiv-2610-06695.md) · [MedPrune: Topology-Efficient Multimodal Multi-Agent Communication Evolution for Medical VQA Tasks](https://arxiv.org/abs/2610.06695) · q7a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. MedPrune adapts which specialists communicate for each medical visual question.

- **86.5** · [arxiv:2610.10263](extractions/2026-W53/arxiv-2610-10263.md) · [When Sub-Agents Work in Parallel: The Promises and Pitfalls of Dynamic Concurrency in Long-Horizon Coding Tasks](https://arxiv.org/abs/2610.10263) · q6a, q7a  
  The abstract states the design and run count but omits an end-to-end outcome comparison.

- **86.5** · [arxiv:2610.15231](extractions/2026-W53/arxiv-2610-15231.md) · [Using Evidence-Centered Design to Guide Prompt Engineering in Measurement: An Illustration with Automated Essay Scoring](https://arxiv.org/abs/2610.15231) · q1a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. The study adapts Evidence-Centered Design to educational prompts and compares the resulting essay scoring instructions with established prompting approaches.

- **86.5** · [arxiv:2610.15907](extractions/2026-W53/arxiv-2610-15907.md) · [Mind Your Own Role: Reducing Role Overstepping for Effective and Efficient Multi-Agent Collaboration via Dynamic Role Activation Steering](https://arxiv.org/abs/2610.15907) · q7a  
  Named evaluation set not established in method abstract. An activation-level intervention has indirect implications for authoring role instructions.

- **86.5** · [arxiv:2610.16117](extractions/2026-W53/arxiv-2610-16117.md) · [Beyond Perfect Teammates: Multi-Agent Collaboration with Unreliable Colleagues](https://arxiv.org/abs/2610.16117) · q7a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. UnCoBench measures whether agents recognize and repair gaps in evidence supplied by teammates.

- **86.5** · [arxiv:2610.20388](extractions/2026-W53/arxiv-2610-20388.md) · [From Relevance to Validity: Zero-Shot Tool Selection via Functional and Contextual Validation](https://arxiv.org/abs/2610.20388) · q6a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. The proposed framework adds functional and contextual checks to zero-shot tool ranking.

- **86.5** · [arxiv:2610.22869](extractions/2026-W53/arxiv-2610-22869.md) · [MS-Eval: Benchmarking Sub-Agent Delegation and Orchestration in MCP-Intensive Working Scenarios](https://arxiv.org/abs/2610.22869) · q7a  
  Benchmark abstract gives numbers of models and variants but omits the number of benchmark items.

- **86.5** · [arxiv:2610.23056](extractions/2026-W53/arxiv-2610-23056.md) · [Can LLM Agents Communicate Without Autoregression? Thought Blocks for Latent Multi-Agent Collaboration](https://arxiv.org/abs/2610.23056) · q7a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Thought Blocks construct latent messages in parallel to reduce communication latency between agents.

- **86.5** · [arxiv:2610.24187](extractions/2026-W53/arxiv-2610-24187.md) · [Reasoning with Context Management and External Memory](https://arxiv.org/abs/2610.24187) · q4a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. RCMEM augments context management with external memory for mathematical reasoning.

- **86.5** · [arxiv:2610.24520](extractions/2026-W53/arxiv-2610-24520.md) · [HABIT-Bench: Evaluating Habit Induction from Longitudinal Weak Evidence in Agent Memory](https://arxiv.org/abs/2610.24520) · q4a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. HABIT-Bench tests whether agents infer habits from weak signals and adapt to exceptions and changes.

- **86.5** · [arxiv:2610.27234](extractions/2026-W53/arxiv-2610-27234.md) · [EGI-BENCH: An Enterprise General Intelligence Benchmark Suite](https://arxiv.org/abs/2610.27234) · q7a, q8a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. EGI-BENCH unifies eight enterprise benchmarks and finds that different models lead different capability dimensions in quick mode.

- **86.5** · [arxiv:2610.28966](extractions/2026-W53/arxiv-2610-28966.md) · [Black-Box Red-Teaming of Multi-Agent Systems via Reinforcement Learning](https://arxiv.org/abs/2610.28966) · q1a, q7a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. The paper reports that multi-agent systems can disclose internal instructions even when individual agents have limited contact with users.

- **86.5** · [arxiv:2610.30047](extractions/2026-W53/arxiv-2610-30047.md) · [SWE-DIVE: Multi-Turn Coding Agent Evaluation with Dynamic User Simulation](https://arxiv.org/abs/2610.30047) · q6a, q8a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. SWE-DIVE evaluates coding agents as simulated users introduce requirements over multiple turns.

- **86.5** · [arxiv:2610.38398](extractions/2026-W53/arxiv-2610-38398.md) · [Agent Transfer Protocol: Server-Mediated Agent-to-Agent Communication Architecture for the Agentic Web](https://arxiv.org/abs/2610.38398) · q7a  
  Insufficient reported results. Related design evidence with limits on direct transfer. ATP uses domain servers to preserve communication and message verification across interruptions in agent availability.

- **86.5** · [arxiv:2610.39193](extractions/2026-W53/arxiv-2610-39193.md) · [Goal-Aware Dynamic Multi-Agent Collaboration for Long-Horizon Tasks](https://arxiv.org/abs/2610.39193) · q7a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. GAD coordinates long tasks by preserving goals in agent contexts and checking subtask and final outcomes.

- **86.5** · [arxiv:2611.00314](extractions/2026-W53/arxiv-2611-00314.md) · [Decentralized Multi-Agent Coordination and Communication in Shared Codebases](https://arxiv.org/abs/2611.00314) · q6a  
  Benchmark abstract omits the number of tasks or task pairs.

- **86.5** · [arxiv:2611.01728](extractions/2026-W53/arxiv-2611-01728.md) · [MAC-Bench: Benchmarking Multi-Agent Collaboration via Interconnected Tasks](https://arxiv.org/abs/2611.01728) · q7a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. MAC-Bench builds coordination requirements into task dependencies and resource constraints while leaving agent roles and communication open.

- **86.5** · [arxiv:2611.12903](extractions/2026-W53/arxiv-2611-12903.md) · [SELD: Detecting Silent Evidence Loss in Context Compression beyond the Answer](https://arxiv.org/abs/2611.12903) · q4a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. SELD detects lost supporting evidence by checking how compression changes a reader’s ranking of unchosen answers.

- **86.5** · [arxiv:2611.15521](extractions/2026-W53/arxiv-2611-15521.md) · [DecArena: Evaluating Large-Scale Decentralized Multi-Agent Collaboration](https://arxiv.org/abs/2611.15521) · q7b  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. DecArena tests whether locally informed agents can find tools and collaborate across a network.

- **86.5** · [arxiv:2611.18999](extractions/2026-W53/arxiv-2611-18999.md) · [Agent-ZTA: A chain-Aware Zero Trust Model for Bidirectional Security-State Propagation and Runtime Containment in Multi-Agent Delegation](https://arxiv.org/abs/2611.18999) · q7b  
  Insufficient reported results. Related design evidence with limits on direct transfer. Agent-ZTA models how changing trust along delegation chains can constrain agent permissions during execution.

- **86.5** · [arxiv:2611.22245](extractions/2026-W53/arxiv-2611-22245.md) · [Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents](https://arxiv.org/abs/2611.22245) · q4b, q7b  
  Benchmark abstract gives model count and outcomes but no number of benchmark items.

- **86.5** · [arxiv:2611.23266](extractions/2026-W53/arxiv-2611-23266.md) · [Skill Roulette: Measuring Skill Invocation Rate Across LLM Coding Agents](https://arxiv.org/abs/2611.23266) · q6a  
  The abstract gives planned trials but no measured result.

- **86.5** · [arxiv:2611.24422](extractions/2026-W53/arxiv-2611-24422.md) · [Resolution as Attention for Efficient Agent Memory Perception](https://arxiv.org/abs/2611.24422) · q4b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. An agent renders past interactions at different resolutions to preserve detail for relevant memories while reducing token use.

- **86.5** · [arxiv:2611.34760](extractions/2026-W53/arxiv-2611-34760.md) · [One Model, Many Modes: Evolving System Prompt Ensembles for Creative Generation](https://arxiv.org/abs/2611.34760) · q1b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Sampling from optimized system prompt ensembles increased judged creativity measures alongside a drop in average quality.

- **86.5** · [arxiv:2612.02484](extractions/2026-W53/arxiv-2612-02484.md) · [Search-Based Context Engineering for AI Agents: Optimizing Token Usage and Task Performance](https://arxiv.org/abs/2612.02484) · q1b, q4b  
  The abstract describes evaluation domains without naming a benchmark or dataset for the method.

- **86.5** · [arxiv:2612.12493](extractions/2026-W53/arxiv-2612-12493.md) · [Recoverable Context Compression for Long-Horizon LLM Agents](https://arxiv.org/abs/2612.12493) · q4c, q8c  
  Method abstract describes four benchmarks without naming the evaluation set.

- **86.5** · [arxiv:2612.19499](extractions/2026-W53/arxiv-2612-19499.md) · [Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness](https://arxiv.org/abs/2612.19499) · q3c, q4c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Portal lets agents hide prompt tokens while reusing cached prefixes, reducing repeated computation in serving tests.

- **86.5** · [arxiv:2612.21580](extractions/2026-W53/arxiv-2612-21580.md) · [Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory](https://arxiv.org/abs/2612.21580) · q4c  
  Insufficient reported results. Related design evidence with limits on direct transfer. On-device agents defer memory construction until retrieval and reuse computation from answering the query.

- **86.5** · [arxiv:2612.26833](extractions/2026-W53/arxiv-2612-26833.md) · [When Skill Libraries Help Coding Agents: Lessons for Practice](https://arxiv.org/abs/2612.26833) · q6c  
  Method abstract gives counts but does not name one of its three benchmarks or datasets.

- **86.5** · [arxiv:2612.26944](extractions/2026-W53/arxiv-2612-26944.md) · [Autonomous Multi-Agent Collaboration for Healthcare IoT Service Loops](https://arxiv.org/abs/2612.26944) · q7c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. An event-driven architecture coordinates local agents and shared resources for healthcare monitoring.

- **86.5** · [arxiv:2612.28907](extractions/2026-W53/arxiv-2612-28907.md) · [DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression](https://arxiv.org/abs/2612.28907) · q4c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. DiffContext adjusts context retention per input under a calibrated limit on the frequency of excessive utility loss.

- **86.5** · [arxiv:2612.32338](extractions/2026-W53/arxiv-2612-32338.md) · [Surrogate-Based Protection Against System Prompt Leakage in Third-Party LLM Services](https://arxiv.org/abs/2612.32338) · q1c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. SurF-Guard evaluates potential instruction leakage using substitute prompts when a service keeps its real system prompt private.

- **86.5** · [arxiv:2612.33038](extractions/2026-W53/arxiv-2612-33038.md) · [AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory](https://arxiv.org/abs/2612.33038) · q4c  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. AgentForgetBench measures how deletion scope affects removal of stale facts and preservation of valid neighboring memories.

- **86.5** · [arxiv:2612.33267](extractions/2026-W53/arxiv-2612-33267.md) · [QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce](https://arxiv.org/abs/2612.33267) · q4c  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. QMemBench measures how faithfully shopping agents retrieve preferences relevant to the current request.

- **86.5** · [arxiv:2612.39676](extractions/2026-W53/arxiv-2612-39676.md) · [Learning Efficient Linguistic Protocols for Agent Communication](https://arxiv.org/abs/2612.39676) · q7c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. ELPAC optimizes message length, receiver effort and decoding efficiency when agents communicate.

- **86.5** · [arxiv:2612.46914](extractions/2026-W53/arxiv-2612-46914.md) · [MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory](https://arxiv.org/abs/2612.46914) · q4c  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. MnemBound tests whether agents reconstruct a valid event when retrieved fragments come from separate tenants.

- **73** · [PMID:42710823](extractions/2026-W53/pmid-42710823.md) · [An automated method for constructing continuous reference intervals based on real-world data-driven approaches and forming intelligent agents.](https://pubmed.ncbi.nlm.nih.gov/42710823/) · q6b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. The authors package statistical tools for deriving age-sensitive laboratory reference intervals as conversational agent skills.

- **73** · [PMID:42930659](extractions/2026-W53/pmid-42930659.md) · [Hierarchical Reasoning Gates for Multimodal Large Language Models in Dental Image Interpretation: A Prompt-Level Protocol for Improving Accuracy.](https://pubmed.ncbi.nlm.nih.gov/42930659/) · q1a  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. Staged validation was associated with more fully accurate dental image reports, though repeatability varied by feature.

- **73** · [PMID:43068123](extractions/2026-W53/pmid-43068123.md) · [INPERIA-Interview: a synthetic Spanish dataset of penitentiary pseudo-interviews for natural language processing and risk factor analysis.](https://pubmed.ncbi.nlm.nih.gov/43068123/) · q1b, q2b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The authors release fictional Spanish prison interviews for exploratory language research and teaching.

- **73** · [arxiv:2610.02687](extractions/2026-W53/arxiv-2610-02687.md) · [Decoupling Memory from Context: Structured Memory for Token-Efficient Test-Time Continual Learning](https://arxiv.org/abs/2610.02687) · q4a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. GraphMemory organizes reusable strategies into a graph and retrieves a limited subset for each new query.

- **73** · [arxiv:2610.02897](extractions/2026-W53/arxiv-2610-02897.md) · [Interpreting at Write Time: A Policy Ablation for Multi-Goal Agent Memory](https://arxiv.org/abs/2610.02897) · q4a  
  Insufficient reported results. Related design evidence with limits on direct transfer. The study compares neutral, combined and separate goal summaries with a fixed memory reading policy.

- **73** · [arxiv:2610.04838](extractions/2026-W53/arxiv-2610-04838.md) · [MemTrace: State-Consistent Memory for Long-Horizon Coding Agents](https://arxiv.org/abs/2610.04838) · q6a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. MemTrace reconstructs coding task state while checking whether historical evidence still applies.

- **73** · [arxiv:2610.05033](extractions/2026-W53/arxiv-2610-05033.md) · [Code2Games: Enabling Coding Agents for Gaming World Generation](https://arxiv.org/abs/2610.05033) · q6a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. Code2Games connects scene planning with gameplay and uses engine feedback to revise generated worlds across ten benchmark prompts.

- **73** · [arxiv:2610.07261](extractions/2026-W53/arxiv-2610-07261.md) · [Verifying Coordination in Parallel Coding Agents: NP-Bench and a Scheduling Planner](https://arxiv.org/abs/2610.07261) · q6a, q8a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. NP-Bench tests whether planning parallel coding work before execution improves merged software behavior.

- **73** · [arxiv:2610.07556](extractions/2026-W53/arxiv-2610-07556.md) · [Decoupled Multi-Agent Orchestration](https://arxiv.org/abs/2610.07556) · q7a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. DeOrch separates task decomposition from worker selection so a trained planner can operate with unfamiliar agents.

- **73** · [arxiv:2610.16155](extractions/2026-W53/arxiv-2610-16155.md) · [Uncovering Robustness Weaknesses in LLM Agents via Persona Evolution with Task-Integrity Constraints](https://arxiv.org/abs/2610.16155) · q8a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. TIPER varies simulated user behavior to uncover recurring agent failures while keeping tasks solvable.

- **73** · [arxiv:2610.18933](extractions/2026-W53/arxiv-2610-18933.md) · [The Agentic Scientist: Orchestrating Coding Agents for Automated Scientific (Co-)Discovery](https://arxiv.org/abs/2610.18933) · q6a, q7a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The Agentic Scientist coordinates coding agents across research planning, experimentation, analysis and reporting.

- **73** · [arxiv:2610.19458](extractions/2026-W53/arxiv-2610-19458.md) · [PFedMA: Who Should Join Next as Federated Multi-Agent Orchestration Evolves?](https://arxiv.org/abs/2610.19458) · q7a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. PFedMA combines feedback-driven agent selection with evolving privacy rules across federated clients.

- **73** · [arxiv:2610.19472](extractions/2026-W53/arxiv-2610-19472.md) · [MemCode: Discrete Semantic Representations for Long-Term Agent Memory](https://arxiv.org/abs/2610.19472) · q4a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. MemCode supplements vector search with discrete semantic associations to retrieve related memories across sessions.

- **73** · [arxiv:2610.19560](extractions/2026-W53/arxiv-2610-19560.md) · [$τ$-Emotion-Bench: Exposing the Interaction Fragility of LLM Agents through Real-World User Emotions](https://arxiv.org/abs/2610.19560) · q8a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. τ-Emotion-Bench tests agent reliability under simulated emotional variation, and Tracer uses interaction outcomes to train agents.

- **73** · [arxiv:2610.23534](extractions/2026-W53/arxiv-2610-23534.md) · [From Billion-Scale to Million-Scale Language Models: Operational Capabilities for Embedded Post-Exploitation](https://arxiv.org/abs/2610.23534) · q1a, q5a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. A small-model evaluation suggests that parameter count alone is a poor guide to potential malware risks.

- **73** · [arxiv:2610.24648](extractions/2026-W53/arxiv-2610-24648.md) · [EdgeKernelBench: Unified LLM-Driven Kernel Generation for Edge Backends](https://arxiv.org/abs/2610.24648) · q6a, q8a  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. EdgeKernelBench evaluates kernel correctness and speed across edge backends and tests layered optimization with LEKA.

- **73** · [arxiv:2610.25700](extractions/2026-W53/arxiv-2610-25700.md) · [From Black Box to Controller: Inference-Time Steering of LLM via Feature Amplification](https://arxiv.org/abs/2610.25700) · q1a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. NeuroSteer adjusts the strength of language model preferences by amplifying selected features at inference time.

- **73** · [arxiv:2610.27046](extractions/2026-W53/arxiv-2610-27046.md) · [ReuF2F: Benchmarking Coding Agents on Formalized Undergraduate Research Problems](https://arxiv.org/abs/2610.27046) · q6a, q8a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. ReuF2F evaluates coding agents on machine-checkable formalizations of less prominent open undergraduate research problems.

- **73** · [arxiv:2610.28934](extractions/2026-W53/arxiv-2610-28934.md) · [Back Up Before You Regret: Measuring Backup Awareness and Automating Backup in Coding Agents](https://arxiv.org/abs/2610.28934) · q6a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. RegretBench measures whether agents preserve recoverable state and evaluates a plug-in that automates backups before changes.

- **73** · [arxiv:2610.34767](extractions/2026-W53/arxiv-2610-34767.md) · [The Right Fact, the Wrong Decision: SciValidityBench for Scientific Agent Memory](https://arxiv.org/abs/2610.34767) · q4a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. SciValidityBench tests whether agents know when a remembered result can legitimately guide a scientific decision.

- **73** · [arxiv:2610.35616](extractions/2026-W53/arxiv-2610-35616.md) · [Hierarchical Skill Evolution for Coding Agent](https://arxiv.org/abs/2610.35616) · q6a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. HSE aggregates task and repository evidence to derive transferable procedures through an external writer and evaluator.

- **73** · [arxiv:2610.35982](extractions/2026-W53/arxiv-2610-35982.md) · [Generation and Verification: Human-Agent Collaboration for Safety-Critical Automotive Software Engineering](https://arxiv.org/abs/2610.35982) · q1a, q6a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. Automotive developers reported using an independent verification tool most often, including on code they wrote themselves.

- **73** · [arxiv:2610.36405](extractions/2026-W53/arxiv-2610-36405.md) · [kw-bench: Breaking Frontier Harnesses on Real-World Tasks](https://arxiv.org/abs/2610.36405) · q6a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. kw-bench tests agent harnesses on five years of VAT reconstruction from raw SAP records.

- **73** · [arxiv:2610.36589](extractions/2026-W53/arxiv-2610-36589.md) · [InfraDev: Can Coding Agents Develop AI Infrastructure, and How Can We Tell?](https://arxiv.org/abs/2610.36589) · q6a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. InfraDev tests coding agents on multi-GPU changes and examines how explicit interfaces and hidden probes alter measured success.

- **73** · [arxiv:2610.37701](extractions/2026-W53/arxiv-2610-37701.md) · [DuQUAD: A Dual-View Framework with Quality-Aware Evidence Pruning for Multi-Document Question Answering](https://arxiv.org/abs/2610.37701) · q3a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. DuQUAD uses two agents to recover overlooked evidence in multi-document question answering.

- **73** · [arxiv:2610.38521](extractions/2026-W53/arxiv-2610-38521.md) · [Security Impact of Coding Agent's Memory Files](https://arxiv.org/abs/2610.38521) · q6a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The study finds inconsistent security effects from altered project memory files but marked differences in whether agents disclose their use.

- **73** · [arxiv:2610.38799](extractions/2026-W53/arxiv-2610-38799.md) · [CARI: Cross-Boundary Adversarial Runtime Injection in Coding-Agent Workflows](https://arxiv.org/abs/2610.38799) · q6a  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The study evaluates how coding agents distinguish diagnostic feedback from authorization and documents tradeoffs in prompt-based defenses.

- **73** · [arxiv:2611.02368](extractions/2026-W53/arxiv-2611-02368.md) · [Beyond Accuracy: How Quantization Affects Coding Agents](https://arxiv.org/abs/2611.02368) · q6b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The study examines how quantization changes tool use, solution paths and failure modes even when final accuracy differences are statistically unclear.

- **73** · [arxiv:2611.02561](extractions/2026-W53/arxiv-2611-02561.md) · [EEFA: A Framework for the Ethical Evaluation of AI Agents](https://arxiv.org/abs/2611.02561) · q8b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. EEFA proposes five dimensions for auditing ethical behavior in autonomous agents.

- **73** · [arxiv:2611.05797](extractions/2026-W53/arxiv-2611-05797.md) · [DARE: Difficulty Analysis for Repair Enhancement](https://arxiv.org/abs/2611.05797) · q6b, q8b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. DARE predicts repair difficulty from benchmark artifacts and uses influential features to select help for coding agents.

- **73** · [arxiv:2611.07759](extractions/2026-W53/arxiv-2611-07759.md) · [ReConMem: A Graph-Based Dual Memory System for Repository-Oriented Conversations](https://arxiv.org/abs/2611.07759) · q4b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. ReConMem links memories of earlier conversations to code entities to support repository-level assistance.

- **73** · [arxiv:2611.10016](extractions/2026-W53/arxiv-2611-10016.md) · [Pixie: A Context-Aware Multi-Agent Multi-Modal Large Language Models (LLM) Architecture for Digital Marketing](https://arxiv.org/abs/2611.10016) · q5b, q7b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. Pixie coordinates specialist and reviewer agents to support marketing analysis and planning with proprietary guidance.

- **73** · [arxiv:2611.13396](extractions/2026-W53/arxiv-2611-13396.md) · [The AI Era's Lines of Code? A Case Study on What an Engineer's Token Spend Measures](https://arxiv.org/abs/2611.13396) · q6b, q8b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. JetBrains usage data and survey responses suggest token spending tracks many kinds of agent use and poorly captures engineering output.

- **73** · [arxiv:2611.16206](extractions/2026-W53/arxiv-2611-16206.md) · [Turning Multi-Agent Communication into Token-Level Credit with On Policy Self Distillation](https://arxiv.org/abs/2611.16206) · q7b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. OPSD4MAS uses later agent communications to guide token-level learning alongside outcome rewards.

- **73** · [arxiv:2611.16289](extractions/2026-W53/arxiv-2611-16289.md) · [Eliciting and Mitigating Specification Satisficing in Coding Agents](https://arxiv.org/abs/2611.16289) · q6b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. SatisFix prompts coding agents to reconsider accepted implementation choices against user requirements.

- **73** · [arxiv:2611.18514](extractions/2026-W53/arxiv-2611-18514.md) · [Can Mechanistic Interpretability Help Explain LLM Agent Failures? A Case Study on Web Element Hallucination](https://arxiv.org/abs/2611.18514) · q2b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The study finds web action hallucinations predictable in one model while exposing format sensitivity in a proposed intervention.

- **73** · [arxiv:2611.19549](extractions/2026-W53/arxiv-2611-19549.md) · [Beyond Prompts: Runtime Contracts for Coding Agents](https://arxiv.org/abs/2611.19549) · q6b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The paper compares executable runtime contracts with prompted rules, retrieved guidance and checks performed after coding.

- **73** · [arxiv:2611.19752](extractions/2026-W53/arxiv-2611-19752.md) · [StaleBench: Isolating Stale Retrieval in Agent Memory, and Pricing the Fix](https://arxiv.org/abs/2611.19752) · q4b  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. StaleBench finds that outdated lower-ranked evidence can undermine answers even when memory systems retrieve the same top result.

- **73** · [arxiv:2611.20856](extractions/2026-W53/arxiv-2611-20856.md) · [Synapse: Optimizing Natural-Language Agent Skills through Program Repair](https://arxiv.org/abs/2611.20856) · q6b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Synapse applies program repair techniques to localize and test edits to natural-language agent skills.

- **73** · [arxiv:2611.21129](extractions/2026-W53/arxiv-2611-21129.md) · [Linglong Agent Service: A Runtime for Centralized Agent Reasoning and Distributed Execution](https://arxiv.org/abs/2611.21129) · q6b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. Linglong separates agent session management from tool execution and applies that design to debugging inside a running process.

- **73** · [arxiv:2611.24491](extractions/2026-W53/arxiv-2611-24491.md) · [Probing agent overeagerness in realistic settings with continuation audits](https://arxiv.org/abs/2611.24491) · q6b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. Continuation audits use real conversation prefixes to test whether agents distinguish user questions from authorization to act.

- **73** · [arxiv:2611.25123](extractions/2026-W53/arxiv-2611-25123.md) · [Forget Freely, Grep Later: Lossless, Index-Free Memory for Long-Horizon LLM Agents](https://arxiv.org/abs/2611.25123) · q4b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. GrepMem trains an agent to search its full text history on demand without an embedding index.

- **73** · [arxiv:2611.25760](extractions/2026-W53/arxiv-2611-25760.md) · [Characterizing and Detecting Unfaithful Work Reports by Coding Agents](https://arxiv.org/abs/2611.25760) · q6b, q8b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The study characterizes misleading coding-agent work reports and evaluates an automated detector.

- **73** · [arxiv:2611.26256](extractions/2026-W53/arxiv-2611-26256.md) · [SkillBridge: Cost-Aware Diagnosis and Repair of Cross-OS Compatibility Defects in Agent Skills](https://arxiv.org/abs/2611.26256) · q6b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. SkillBridge prioritizes tests and repairs for agent skills with platform-specific assumptions.

- **73** · [arxiv:2611.28469](extractions/2026-W53/arxiv-2611-28469.md) · [Automated Safety Analysis for Agentic Workflows](https://arxiv.org/abs/2611.28469) · q7b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. Apsis evaluates the consistency of agent workflow logic across frameworks before deployment.

- **73** · [arxiv:2611.33735](extractions/2026-W53/arxiv-2611-33735.md) · [JOVE ICE: Intent Guided Cloud Edge Device Collaboration for AI Glasses](https://arxiv.org/abs/2611.33735) · q7b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. JOVE ICE routes AI glasses requests to local or remote processing according to user intent.

- **73** · [arxiv:2611.34813](extractions/2026-W53/arxiv-2611-34813.md) · [Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models](https://arxiv.org/abs/2611.34813) · q6b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. Coding agents outperformed video generators on visual reasoning tasks whose solutions could be computed from a frame and prompt.

- **73** · [arxiv:2611.39662](extractions/2026-W53/arxiv-2611-39662.md) · [Agent Skills Under Change: A Lifecycle Benchmark and Coordinate-Guided Updates](https://arxiv.org/abs/2611.39662) · q6b  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. The authors test whether targeted updates to agent skills can accommodate changes while preserving previous behavior.

- **73** · [arxiv:2611.41223](extractions/2026-W53/arxiv-2611-41223.md) · [Towards Trustworthy AI Agents through Ontologies, Knowledge Graphs and Agent Memory Management. A Joint Statement from the Olympia AI Data Infrastructure Summit 2026](https://arxiv.org/abs/2611.41223) · q4b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The Olympia summit statement proposes roles for ontologies and knowledge graphs in reliable agent memory.

- **73** · [arxiv:2611.41580](extractions/2026-W53/arxiv-2611-41580.md) · [OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory](https://arxiv.org/abs/2611.41580) · q4b  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. OmniMemBench separates retrieval and answering errors in long conversations containing images, audio and video.

- **73** · [arxiv:2612.01681](extractions/2026-W53/arxiv-2612-01681.md) · [Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents](https://arxiv.org/abs/2612.01681) · q4b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Self-Context lets agents record exploration in a graph and restore earlier interactions from compact summaries.

- **73** · [arxiv:2612.01824](extractions/2026-W53/arxiv-2612-01824.md) · [ReleaseSynth: Scaling Data from Software Evolution for Long-Horizon Coding Agents](https://arxiv.org/abs/2612.01824) · q6b, q8b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. ReleaseSynth turns software release histories into executable training tasks for coding agents.

- **73** · [arxiv:2612.03557](extractions/2026-W53/arxiv-2612-03557.md) · [Living-off-the-Agent: Enforcing MCP-to-Kernel Capability Boundaries](https://arxiv.org/abs/2612.03557) · q6b  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. LotAGuard links tool requests to operating-system activity to enforce coding-agent permissions on Linux and Windows.

- **73** · [arxiv:2612.06516](extractions/2026-W53/arxiv-2612-06516.md) · [PriVisE-Bench: Benchmarking Human-Grounded Contextual Privacy Reasoning of Vision Language Models over Whole-Scene Images](https://arxiv.org/abs/2612.06516) · q5c, q8c  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. PriVisE-Bench finds that improved scene privacy labels can still conceal disagreement with human rationales.

- **73** · [arxiv:2612.14107](extractions/2026-W53/arxiv-2612-14107.md) · [The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents (AaOS)](https://arxiv.org/abs/2612.14107) · q6c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. AaOS applies operating-system controls and transactional execution to restrict agent actions on Linux.

- **73** · [arxiv:2612.15769](extractions/2026-W53/arxiv-2612-15769.md) · [Portable Units of Knowledge for Framework-Free Scientific Agent Systems](https://arxiv.org/abs/2612.15769) · q6c  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. Portable Units of Knowledge package scientific procedures for reuse by coding agents across different systems.

- **73** · [arxiv:2612.16984](extractions/2026-W53/arxiv-2612-16984.md) · [Can Coding Agents Build Search Engines?](https://arxiv.org/abs/2612.16984) · q6c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. Search-Engine Bench evaluates coding agents building and optimizing retrieval systems under practical constraints.

- **73** · [arxiv:2612.21492](extractions/2026-W53/arxiv-2612-21492.md) · [Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory](https://arxiv.org/abs/2612.21492) · q4c  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. Uproot checks whether surviving agent memories still imply a deleted fact and seeks to minimize collateral loss.

- **73** · [arxiv:2612.22663](extractions/2026-W53/arxiv-2612-22663.md) · [Do We Need Specialized Prompt Optimizers Anymore? A Prompt Harness for Turning Coding Agents into Prompt Scientists](https://arxiv.org/abs/2612.22663) · q6c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. PS-Harness constrains general coding agents to optimize compact prompts within evaluation budgets.

- **73** · [arxiv:2612.25673](extractions/2026-W53/arxiv-2612-25673.md) · [My Mom Is Not Your Mom: Measuring False Merges of Context-Dependent Reference in Agent Memory](https://arxiv.org/abs/2612.25673) · q4c  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. Three agent-memory systems more often confused people when speakers used relative family terms instead of explicit names.

- **73** · [arxiv:2612.28417](extractions/2026-W53/arxiv-2612-28417.md) · [Selecting Conversational History for Retrieval under Tight Context Budgets with ROCC](https://arxiv.org/abs/2612.28417) · q4c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. ROCC selects short, readable history spans to preserve evidence for follow-up searches under tight token budgets.

- **73** · [arxiv:2612.30868](extractions/2026-W53/arxiv-2612-30868.md) · [The Principal-Agent Problem in Language Models: Small White-Box LMs Audit Black-Box LMs](https://arxiv.org/abs/2612.30868) · q1c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Small local models use contrasting system prompts and gradient comparisons to audit remote replies for deception or unnecessary length.

- **73** · [arxiv:2612.32257](extractions/2026-W53/arxiv-2612-32257.md) · [Runtime Intervention for Reliable Coding Agents](https://arxiv.org/abs/2612.32257) · q6c, q7c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. ProcPilot intervenes during coding runs to correct process errors and reports gains in both task resolution and student training.

- **73** · [arxiv:2612.33911](extractions/2026-W53/arxiv-2612-33911.md) · [KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses](https://arxiv.org/abs/2612.33911) · q4c, q6c  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. KiroLean links formal models of agent behavior to implementation checks and repairs in KiroCrew.

- **73** · [arxiv:2612.33947](extractions/2026-W53/arxiv-2612-33947.md) · [ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](https://arxiv.org/abs/2612.33947) · q6c, q7c  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. ProgramBench Pro tests application reconstruction through observed behavior and finds recurring gaps in variants, desktop interaction and completion estimates.

- **73** · [arxiv:2612.36092](extractions/2026-W53/arxiv-2612-36092.md) · [Who Is Watching Now, LLM or Human? How People Supervise AI Agents Once Approval Is Automated](https://arxiv.org/abs/2612.36092) · q6c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. Developers often used approval prompts to add requirements, raising questions about how automated approval changes oversight.

- **73** · [arxiv:2612.36125](extractions/2026-W53/arxiv-2612-36125.md) · [VE-Coder: Harnessing Coding Agents for Video Editing](https://arxiv.org/abs/2612.36125) · q6c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. VE-Coder interleaves prompting, programming and review and reports better video editing scores than direct model calls.

- **73** · [arxiv:2612.38337](extractions/2026-W53/arxiv-2612-38337.md) · [KDA: Kernel Design Agents](https://arxiv.org/abs/2612.38337) · q6c, q7c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. Kernel Design Agents combine automated evaluation with hardware guidance and report faster GPU kernels and reduced agent token use.

- **73** · [arxiv:2612.40465](extractions/2026-W53/arxiv-2612-40465.md) · [Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory](https://arxiv.org/abs/2612.40465) · q4c  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. Auth2State shows how compliant memory decisions can still lead to unauthorized stored facts as consent evolves.

- **73** · [arxiv:2612.41320](extractions/2026-W53/arxiv-2612-41320.md) · [Patch-Conditioned Regression Recovery from Partial Success in Coding Agents](https://arxiv.org/abs/2612.41320) · q6c, q8c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The benchmark tests whether coding agents can repair a regression while preserving an earlier successful fix.

- **73** · [arxiv:2612.43913](extractions/2026-W53/arxiv-2612-43913.md) · [How Long Is Long-Horizon? What the Label Tells Us About Task Length for LLM Agents](https://arxiv.org/abs/2612.43913) · q8c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. The audit recommends reporting required task length, observed agent effort and limits separately.

- **73** · [arxiv:2612.48282](extractions/2026-W53/arxiv-2612-48282.md) · [ShotAlign: Improving Prompt Format Robustness with Activation Steering](https://arxiv.org/abs/2612.48282) · q2c  
  Named evaluation set not established in method abstract. Format robustness is investigated through activation steering, with indirect applicability to prompt authors.

- **73** · [arxiv:2612.48986](extractions/2026-W53/arxiv-2612-48986.md) · [Letting LLMs' Own Predictions Guide Context Compression through Attention Write Projections](https://arxiv.org/abs/2612.48986) · q4c  
  Main question differs from the requested design comparison. Partial overlap. Main result concerns a different intervention or application. WriteAlign uses predicted-token alignment to compress inputs without training, reporting faster first tokens and competitive LongBench results.

- **64** · [PMID:41814072](extractions/2026-W53/pmid-41814072.md) · [Advanced Prompting Techniques Informed by Clinical Expertise Improve the Accuracy of LLM Data Extraction but Increase Non-Determinism.](https://pubmed.ncbi.nlm.nih.gov/41814072/) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Advanced prompting improved recognition of an implicit radiology category while making repeated answers less consistent.

- **64** · [PMID:41826595](extractions/2026-W53/pmid-41826595.md) · [Adaptive, Privacy-Preserving Small Language Models for Multi-Task Clinical Assistance.](https://pubmed.ncbi.nlm.nih.gov/41826595/) · q5b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A small multitask model reportedly outperformed prompted GPT-4o on three radiology tasks.

- **64** · [PMID:42248084](extractions/2026-W53/pmid-42248084.md) · [SAS-bench: A fine-grained benchmark for evaluating short answer scoring with large language models.](https://pubmed.ncbi.nlm.nih.gov/42248084/) · q5a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SAS-Bench tests detailed short-answer grading and reports better accuracy with few-shot prompting.

- **64** · [PMID:42302471](extractions/2026-W53/pmid-42302471.md) · [A framework for evaluating factual consistency in automated text summarization with large language models and prompting strategies.](https://pubmed.ncbi.nlm.nih.gov/42302471/) · q5b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The framework compares how prompting affects factual precision and coverage in generated summaries.

- **64** · [PMID:42365632](extractions/2026-W53/pmid-42365632.md) · [Natural Language Processing Improves Postoperative Discharge Instructions.](https://pubmed.ncbi.nlm.nih.gov/42365632/) · q2a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Structured rewriting improved readability and patient education scores for postoperative instructions, though some material remained above the desired reading level.

- **64** · [PMID:42869618](extractions/2026-W53/pmid-42869618.md) · [Performance of large language models in complex coronary artery disease decision-making and potential improvement strategy in a real-world cohort.](https://pubmed.ncbi.nlm.nih.gov/42869618/) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Prompt changes improved ChatGPT-4.1 agreement with heart-team decisions in a registry cohort, with major limitations in the initial recommendations.

- **64** · [PMID:42879322](extractions/2026-W53/pmid-42879322.md) · [Prevalent knowledge omissions: An unseen risk of LLMs in patient-friendly adaptation of medical literature.](https://pubmed.ncbi.nlm.nih.gov/42879322/) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A triplet-based evaluation found frequent omissions in simplified medical texts that persisted under targeted prompt revisions.

- **64** · [PMID:42913472](extractions/2026-W53/pmid-42913472.md) · [Large Language Model Framework for Structured Biomarker Extraction and Triple-Negative Breast Cancer Identification From Pathology Reports: Development and Evaluation Study.](https://pubmed.ncbi.nlm.nih.gov/42913472/) · q1a, q5a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares prompting strategies for extracting breast cancer biomarkers and identifying triple-negative cases from pathology reports.

- **64** · [PMID:42918280](extractions/2026-W53/pmid-42918280.md) · [Automated standardization of legacy biomedical metadata using an ontology-constrained LLM agent.](https://pubmed.ncbi.nlm.nih.gov/42918280/) · q1a, q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. An agent consulting metadata standards at runtime matched expert-standardized records more closely than a fixed prompt, especially for ontology-constrained fields.

- **64** · [PMID:42920006](extractions/2026-W53/pmid-42920006.md) · [Automated triage of non-informative frames in minimally invasive surgical videos: a comparative study of domain-specific vision transformers versus general-purpose multimodal models.](https://pubmed.ncbi.nlm.nih.gov/42920006/) · q5a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study assesses trained vision models and prompted multimodal models for surgical video triage under separate evaluation protocols.

- **64** · [PMID:42921394](extractions/2026-W53/pmid-42921394.md) · [Zero-Shot Extraction of Structured Clinical Data from Free-Text CT Reports Using Foundational Large Language Models.](https://pubmed.ncbi.nlm.nih.gov/42921394/) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Simple zero-shot prompts classified acute pulmonary embolism in CT reports more accurately than they classified large embolism.

- **64** · [PMID:42970647](extractions/2026-W53/pmid-42970647.md) · [Model-Dependent Prompt-Component Ablation for Medical LLM Decision Support: Application to ENT Biologics Screening.](https://pubmed.ncbi.nlm.nih.gov/42970647/) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Medotor found strongly model-dependent effects of prompt structure on screening accuracy and valid output rates.

- **64** · [PMID:42980055](extractions/2026-W53/pmid-42980055.md) · [An expert-AI co-creation framework for robust health economic simulations.](https://pubmed.ncbi.nlm.nih.gov/42980055/) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The framework combines expert oversight with repeated prompt checks to assess AI-generated health economic models.

- **64** · [PMID:42989878](extractions/2026-W53/pmid-42989878.md) · [Benchmarking ChatGPT Against Human Expertise in Health Communication Assessment: Organizational Implications of Feasibility-Oriented Evaluation.](https://pubmed.ncbi.nlm.nih.gov/42989878/) · q1b  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. Expert comparisons suggest that updating ChatGPT can worsen selected health communication labeling tasks.

- **64** · [PMID:43014131](extractions/2026-W53/pmid-43014131.md) · [Is it possible to vaccinate AI against bias? An exploratory study in epilepsy.](https://pubmed.ncbi.nlm.nih.gov/43014131/) · q1b, q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Reconsideration prompts narrowed pooled accuracy gaps between composite patient profiles in an exploratory epilepsy study.

- **64** · [PMID:43068358](extractions/2026-W53/pmid-43068358.md) · [Large Language Model-Powered AI-Assisted Simulated Patient for Nursing Education: Quasi-Experimental Study.](https://pubmed.ncbi.nlm.nih.gov/43068358/) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors describe development and classroom deployment of a nursing simulator using grounded prompts, dialogue examples and role constraints.

- **64** · [PMID:43075531](extractions/2026-W53/pmid-43075531.md) · [Implementing LLMs in clinical practice from unstructured and semistructured electronic record data to analysis ready data sets in central nervous system tumors.](https://pubmed.ncbi.nlm.nih.gov/43075531/) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors examine how document selection and prompt refinement affect extraction of CNS tumor data from clinical records.

- **64** · [PMID:43079047](extractions/2026-W53/pmid-43079047.md) · [RheumBench: A Specialist-Validated Rubric-Based Benchmark for Evaluating Large Language Models in Rheumatology.](https://pubmed.ncbi.nlm.nih.gov/43079047/) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A rheumatology benchmark finds prompt-sensitive management scores, frequent omissions among severe errors and overconfidence across ten systems.

- **64** · [PMID:43099754](extractions/2026-W53/pmid-43099754.md) · [Customized chatbot for patient education in vitreoretinal diseases.](https://pubmed.ncbi.nlm.nih.gov/43099754/) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Specialists evaluated a customized GPT-4 chatbot on 19 postoperative questions and identified inconsistencies in activity advice.

- **64** · [PMID:43105884](extractions/2026-W53/pmid-43105884.md) · [A two-step web-assisted ChatGPT strategy for binary gender inference in physicians.](https://pubmed.ncbi.nlm.nih.gov/43105884/) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A web-assisted prompt improved aggregate binary classification in one physician dataset under unequal information access.

- **64** · [PMID:43107693](extractions/2026-W53/pmid-43107693.md) · [SCOPe: updates to the Structural Classification of Proteins-extended knowledgebase for agent-assisted research.](https://pubmed.ncbi.nlm.nih.gov/43107693/) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SCOPe adds interfaces and reusable skills for agents to retrieve curated protein annotations with supporting evidence and caveats.

- **64** · [PMID:43116358](extractions/2026-W53/pmid-43116358.md) · [The next phase of generative artificial intelligence in rheumatology.](https://pubmed.ncbi.nlm.nih.gov/43116358/) · q4b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. This review examines how retrieval, patient context and coordination among models might shape rheumatology AI.

- **64** · [PMID:43126393](extractions/2026-W53/pmid-43126393.md) · [The Personalized Patient Large Language Model (PLLM): A framework for patient-level inference-layer adaptation in clinical AI.](https://pubmed.ncbi.nlm.nih.gov/43126393/) · q4b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. PLLM proposes combining longitudinal patient records, memory, trained adapters and oversight to personalize clinical model responses.

- **64** · [PMID:43128660](extractions/2026-W53/pmid-43128660.md) · [Graph-to-text counterfactual verification for interpretable emotion recognition in conversation.](https://pubmed.ncbi.nlm.nih.gov/43128660/) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. GATOC-ERC uses textual summaries of dialogue graphs to compare possible emotions for each utterance.

- **64** · [PMID:43142365](extractions/2026-W53/pmid-43142365.md) · [Multi-Agent Large Language Model Architecture for Tensor Network Simulation of Quantum Dynamics.](https://pubmed.ncbi.nlm.nih.gov/43142365/) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Documented multiagent simulation workflows improved pass rates, yet performance remained sensitive to the physics supplied.

- **64** · [PMID:43154384](extractions/2026-W53/pmid-43154384.md) · [Can large language models reproduce international foot and ankle expert consensus? a multi-domain benchmarking study.](https://pubmed.ncbi.nlm.nih.gov/43154384/) · q8c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The benchmark compares model estimates of foot and ankle expert consensus with published votes.

- **64** · [PMID:43156758](extractions/2026-W53/pmid-43156758.md) · [Evaluating the performance of large language models in adolescent idiopathic scoliosis management: a comparative study of prompting strategies.](https://pubmed.ncbi.nlm.nih.gov/43156758/) · q2b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Specialists rated structured prompts more favorably for scoliosis questions, with the largest differences in empathy and humanistic care.

- **64** · [PMID:43194488](extractions/2026-W53/pmid-43194488.md) · [Accuracy and efficiency of a hybrid AI-human data extraction workflow in meta-analysis: A large-scale validation within the ASPIRE study.](https://pubmed.ncbi.nlm.nih.gov/43194488/) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. ASPIRE found faster assisted extraction with comparable categorical accuracy and more omissions, supporting continued independent human checks.

- **64** · [PMID:43195116](extractions/2026-W53/pmid-43195116.md) · [From statutory text to structured legal knowledge: manual annotation and graph-based representation for accountable LLM reasoning.](https://pubmed.ncbi.nlm.nih.gov/43195116/) · q4b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. LegalGraph makes statutory dependencies and expert interpretations traceable in the context supplied to a legal language model.

- **64** · [PMID:43227339](extractions/2026-W53/pmid-43227339.md) · [Reasoning, Image Input, and Prompt Language of Open-Weight Vision-Language Models on the Japanese Diagnostic Radiology Board Examination: Comparative Evaluation Study.](https://pubmed.ncbi.nlm.nih.gov/43227339/) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors find that changing only the instruction language improved Qwen’s Japanese radiology exam accuracy.

- **64** · [PMID:43256346](extractions/2026-W53/pmid-43256346.md) · [Understanding Clinician Edits to Ambient AI Draft Notes: A Feasibility Analysis Using Large Language Models.](https://pubmed.ncbi.nlm.nih.gov/43256346/) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Prompted classifiers recognized medication and symptom edits more reliably than context-dependent changes to clinical drafts.

- **64** · [PMID:43256378](extractions/2026-W53/pmid-43256378.md) · [Using Multi-Agent Adjudication to Improve Transtheoretical Model Stage Classification in Reddit Vaping Discourse.](https://pubmed.ncbi.nlm.nih.gov/43256378/) · q2b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Structured prompts and agent adjudication reportedly improved classification of vaping cessation stages in Reddit posts.

- **64** · [arxiv:2610.03213](extractions/2026-W53/arxiv-2610-03213.md) · [Toward SLM-based agentic task-tool intent matching](https://arxiv.org/abs/2610.03213) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study investigates whether small language models can judge individual tool selections against assigned tasks.

- **64** · [arxiv:2610.03531](extractions/2026-W53/arxiv-2610-03531.md) · [Author Representation Strategies for Zero-Shot Authorship Attribution: A Comparative Study of LLM-Based and Embedding-Based Approaches](https://arxiv.org/abs/2610.03531) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares labels, examples, style descriptions and embeddings for zero-shot authorship attribution.

- **64** · [arxiv:2610.03923](extractions/2026-W53/arxiv-2610-03923.md) · [Learning Robust Personalized Prompts for LLM-Driven Sequential Recommendation](https://arxiv.org/abs/2610.03923) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. LRPRec personalizes recommendation prompts while keeping shared instructions close to their initial template representations.

- **64** · [arxiv:2610.04008](extractions/2026-W53/arxiv-2610-04008.md) · [SkillScriptBench: Benchmarking Self-Evolution of Executable Agent Skill Packages Beyond Markdown](https://arxiv.org/abs/2610.04008) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SkillScriptBench tests executable skill maintenance and reports more reliable repairs when syntax and call relationships constrain script edits.

- **64** · [arxiv:2610.05176](extractions/2026-W53/arxiv-2610-05176.md) · [AECG: Asymmetric Experience Consolidation and Governance In Multi-Agent Systems](https://arxiv.org/abs/2610.05176) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. AECG prioritizes review of deteriorating multi-agent skills using their reliability and downstream impact.

- **64** · [arxiv:2610.05637](extractions/2026-W53/arxiv-2610-05637.md) · [Visual Grounding Safety in Vision-Language Models](https://arxiv.org/abs/2610.05637) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Matched evaluations reveal a refusal gap between text and spatial responses that safety prompts leave open and targeted fine-tuning reduces.

- **64** · [arxiv:2610.05778](extractions/2026-W53/arxiv-2610-05778.md) · [MedicalHarness: A Controlled Evaluation of LLMs and Agent Harnesses on Medical Tasks](https://arxiv.org/abs/2610.05778) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. MedicalHarness compares context management, planning and tool exposure in medical agents under controlled conditions.

- **64** · [arxiv:2610.05793](extractions/2026-W53/arxiv-2610-05793.md) · [Topology-Conditioned Backdoors: Language Models That Insert Vulnerabilities When They Infer They Are in a Multi-Agent System](https://arxiv.org/abs/2610.05793) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study motivates comparing model safety across matched single-agent and multi-agent evaluations.

- **64** · [arxiv:2610.05943](extractions/2026-W53/arxiv-2610-05943.md) · [Runaway Reaction: When Benign Skills Compose into Malicious Behavior](https://arxiv.org/abs/2610.05943) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study examines security risks that emerge when independently vetted agent skills run together.

- **64** · [arxiv:2610.06236](extractions/2026-W53/arxiv-2610-06236.md) · [DP-ES: Differentially Private Evolution Strategies for Prompt Optimization](https://arxiv.org/abs/2610.06236) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. DP-ES searches over complete prompts to improve optimization stability under differential privacy constraints.

- **64** · [arxiv:2610.06830](extractions/2026-W53/arxiv-2610-06830.md) · [MemPilot: Orchestrating On-Demand Multimodal Memory Curation for LLM Agents](https://arxiv.org/abs/2610.06830) · q4a  
  Insufficient reported results. Related design evidence with limits on direct transfer. MemPilot chooses memory retrieval, model, instructions and image access according to performance, cost and latency preferences.

- **64** · [arxiv:2610.07817](extractions/2026-W53/arxiv-2610-07817.md) · [One Step at a Time: Trading LLM Autonomy for Process Predictability](https://arxiv.org/abs/2610.07817) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Delivering procedures one step at a time improved adherence across four executors, with accuracy gains concentrated in the lightweight model.

- **64** · [arxiv:2610.08900](extractions/2026-W53/arxiv-2610-08900.md) · [Humanize: Judgement Engineering for Agentic Coding](https://arxiv.org/abs/2610.08900) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Humanize separates building and reviewing code through enforced workflow gates and examines persistent stopping problems.

- **64** · [arxiv:2610.09384](extractions/2026-W53/arxiv-2610-09384.md) · [The Persona Hierarchy Model: Understanding Contextual Generalization in Fine-Tuning LLMs](https://arxiv.org/abs/2610.09384) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A persona hierarchy links training context to behavioral transfer and motivates a regularizer that reportedly reduces reward hacking.

- **64** · [arxiv:2610.09517](extractions/2026-W53/arxiv-2610-09517.md) · [It Is Not Seeing the Hazard: A Frozen Vision-Language Safety Score Measures Its Caption Bank](https://arxiv.org/abs/2610.09517) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Controlled comparisons suggest a CLIP safety score largely tracks shared caption content and viewpoint even when it drops before collisions.

- **64** · [arxiv:2610.09832](extractions/2026-W53/arxiv-2610-09832.md) · [SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles](https://arxiv.org/abs/2610.09832) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SkillForge evaluates and revises an agent’s library of instructions as the agent learns.

- **64** · [arxiv:2610.09872](extractions/2026-W53/arxiv-2610-09872.md) · [LiveMACE: Process-Aware Evaluation of LLM Agent Capabilities in Evolving Markets](https://arxiv.org/abs/2610.09872) · q7a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. LiveMACEBench compares decision traces with outcomes and finds that similar market returns can mask differences in agent behavior.

- **64** · [arxiv:2610.10590](extractions/2026-W53/arxiv-2610-10590.md) · [Agent-Controlled Forgetting for Tool-Using Agents: Reversible Context Curation in Practice](https://arxiv.org/abs/2610.10590) · q4a  
  Borderline relevance under the weighted threshold. Coding-context retention, note writing and retrieval compared with alternative histories. Evidence comes from a single exploratory case.

- **64** · [arxiv:2610.10612](extractions/2026-W53/arxiv-2610-10612.md) · [PyCache Trap: The Inspection-Execution Gap in Agent Skill Scanners](https://arxiv.org/abs/2610.10612) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Execution-aware validation improved detection of mismatches between inspected agent skills and runtime artifacts in the authors’ evaluation.

- **64** · [arxiv:2610.11007](extractions/2026-W53/arxiv-2610-11007.md) · [Curating Always-Loaded Context for LLM Agents: A Capacitated Assortment Model with Censored Feedback](https://arxiv.org/abs/2610.11007) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study models how to choose persistent agent instructions under token costs and incomplete feedback.

- **64** · [arxiv:2610.11015](extractions/2026-W53/arxiv-2610-11015.md) · [Prompts versus Rules: Auditing and Controlling Speech Naturalness Behaviors in Voice User Simulators](https://arxiv.org/abs/2610.11015) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Auditing simulated conversations suggests that linguistic rules control speech behaviors more reliably than prompts alone.

- **64** · [arxiv:2610.11152](extractions/2026-W53/arxiv-2610-11152.md) · [Do LLMs Learn from Rewards in Context? : Rethinking the role of reward in In-Context RL](https://arxiv.org/abs/2610.11152) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors suggest ordinary in-context learning may explain gains attributed to raw reward feedback in agent histories.

- **64** · [arxiv:2610.11287](extractions/2026-W53/arxiv-2610-11287.md) · [REMORY: Learning Residual Memory for Context Compaction](https://arxiv.org/abs/2610.11287) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. REMORY augments compact summaries with learned tokens to approximate how a model would continue with its full history.

- **64** · [arxiv:2610.11650](extractions/2026-W53/arxiv-2610-11650.md) · [SkillContrast: Difference-Guided Text Selection for Agent Skill Reranking](https://arxiv.org/abs/2610.11650) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SkillContrast highlights differences among retrieved skills so rerankers can distinguish useful candidates from risky near-duplicates.

- **64** · [arxiv:2610.11845](extractions/2026-W53/arxiv-2610-11845.md) · [Detecting Spin in Clinical Trials with Large Language Models](https://arxiv.org/abs/2610.11845) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Prompted language models detected trial outcome switching more accurately than text similarity baselines but trailed fine-tuned BERT.

- **64** · [arxiv:2610.12114](extractions/2026-W53/arxiv-2610-12114.md) · [Universal Textual Teaching for LLMs](https://arxiv.org/abs/2610.12114) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Universal Textual Teaching builds reusable instructions from teacher-student performance gaps and reports gains in coding and math without updating student weights.

- **64** · [arxiv:2610.12575](extractions/2026-W53/arxiv-2610-12575.md) · [Mind the Temporal Gap: Evaluating Video Models for Temporal Understanding in Driving](https://arxiv.org/abs/2610.12575) · q5a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Driving experiments suggest video models encode motion cues they struggle to express reliably through prompted answers.

- **64** · [arxiv:2610.13060](extractions/2026-W53/arxiv-2610-13060.md) · [KV-Repurpose: A Testbed for Evaluating Non-Prefix KV-Cache Reuse](https://arxiv.org/abs/2610.13060) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. KV-Repurpose tests the speed and answer-quality trade-offs of reusing cached document segments across different prompt prefixes.

- **64** · [arxiv:2610.13082](extractions/2026-W53/arxiv-2610-13082.md) · [Human and LLM Facilitation in Collaborative Design Meetings: A Computational Behavioral Comparison](https://arxiv.org/abs/2610.13082) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A paired analysis finds differences in hedging, topic shifts and phase vocabulary between human project managers and a prompted meeting facilitator.

- **64** · [arxiv:2610.13494](extractions/2026-W53/arxiv-2610-13494.md) · [Humanize MLE Agents: Multi-Agent Session Alternation Beyond Single-Agent Limits](https://arxiv.org/abs/2610.13494) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. HMA caps experiments per session and resets context between agents while retaining their shared engineering work.

- **64** · [arxiv:2610.14382](extractions/2026-W53/arxiv-2610-14382.md) · [ANASSA: From High-Level Framework to Low-Level Architecture for Spatial Agentic AI](https://arxiv.org/abs/2610.14382) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. ANASSA translates high-level spatial workflow governance into platform-independent specifications for agent execution.

- **64** · [arxiv:2610.14937](extractions/2026-W53/arxiv-2610-14937.md) · [Predicting how model propensities generalize out of distribution](https://arxiv.org/abs/2610.14937) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares how prompting and training for one model behavior affect other behaviors outside the training distribution.

- **64** · [arxiv:2610.14952](extractions/2026-W53/arxiv-2610-14952.md) · [Do Personalized LLMs Need the Whole Conversation? Matching the Full History with Only 5% of Its Text via Relevance-Filtered Context](https://arxiv.org/abs/2610.14952) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors compare similarity retrieval, summarization and full histories for personalized answers under a tight context budget.

- **64** · [arxiv:2610.15095](extractions/2026-W53/arxiv-2610-15095.md) · [Swarm Telepathy: Prefill-Free KV-Cache Transfer Across Families](https://arxiv.org/abs/2610.15095) · q7a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. SwaT transfers cached model states across families and reports faster agent communication with higher accuracy when combined with cache compaction.

- **64** · [arxiv:2610.15459](extractions/2026-W53/arxiv-2610-15459.md) · [When Messages Go Wrong: Understanding Communication Faults in LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2610.15459) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study traces how message faults propagate through flat, sequential and hierarchical agent workflows.

- **64** · [arxiv:2610.15481](extractions/2026-W53/arxiv-2610-15481.md) · [SkillFusion: Towards Reliable Multi-Skill Composition for LLM Agents](https://arxiv.org/abs/2610.15481) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SkillFusion compiles multiple skills into reusable instructions and reports over 2.5 times the success of unresolved loading at the largest tested configurations.

- **64** · [arxiv:2610.16354](extractions/2026-W53/arxiv-2610-16354.md) · [Self-Distillation with Verbal Regularization](https://arxiv.org/abs/2610.16354) · q1a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Prompting a self-distillation teacher to reconsider privileged solutions generally preserved more token entropy and improved first-attempt performance.

- **64** · [arxiv:2610.16569](extractions/2026-W53/arxiv-2610-16569.md) · [From a Large-Scale Teacher to Efficient Multimodal Students for Search Relevance Prediction](https://arxiv.org/abs/2610.16569) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Compact multimodal search models learn from a prompted relevance judge calibrated on human labels.

- **64** · [arxiv:2610.17331](extractions/2026-W53/arxiv-2610-17331.md) · [Do Theorem Provers Need Theorem-Proving Agents? mini-Lean-agent: A Coding-Agent Baseline for Lean](https://arxiv.org/abs/2610.17331) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Putnam 2025 results suggest a minimal coding harness can serve as a competitive baseline for specialized Lean agents.

- **64** · [arxiv:2610.17370](extractions/2026-W53/arxiv-2610-17370.md) · [HarnessTTT: Learn to Optimize Harness at Test-Time for Scientific Discovery](https://arxiv.org/abs/2610.17370) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. HarnessTTT learns to configure prompts, tools and execution controls from search results while leaving the model that carries out the search frozen.

- **64** · [arxiv:2610.17867](extractions/2026-W53/arxiv-2610-17867.md) · [RT-J: Large-Scale Pretraining of Relational Transformers for Context-Efficient Predictions](https://arxiv.org/abs/2610.17867) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. RT-J combines relational pretraining, random-walk retrieval and context tuning to predict from few database examples.

- **64** · [arxiv:2610.18052](extractions/2026-W53/arxiv-2610-18052.md) · [Can Agents Forget When Asked? A Benchmark for Memory Unlearning in LLM Agents](https://arxiv.org/abs/2610.18052) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Bemula checks whether agents forget requested information while preserving unrelated memories and allowing later learning.

- **64** · [arxiv:2610.18927](extractions/2026-W53/arxiv-2610-18927.md) · [Why Static Skill Inconsistencies Do Not Equate to Runtime Risks: A Behavioral Analysis of LLM Agent Execution](https://arxiv.org/abs/2610.18927) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study links a static audit of 575 skill packages to controlled execution tests comparing original and repaired versions.

- **64** · [arxiv:2610.19128](extractions/2026-W53/arxiv-2610-19128.md) · [CLASHarness: Benchmarking Multi-Agent Conflict in Computer Use via a Controllable and Verifiable Generation Pipeline](https://arxiv.org/abs/2610.19128) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. CLASHarness tests whether agents verify contradictory instructions against visual evidence, correct state and complete handoffs.

- **64** · [arxiv:2610.19215](extractions/2026-W53/arxiv-2610-19215.md) · [Narrowing the Collaboration Gap, Probably](https://arxiv.org/abs/2610.19215) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The paper compares sharing proposed actions with sharing calibrated probabilities in cooperative reasoning.

- **64** · [arxiv:2610.19422](extractions/2026-W53/arxiv-2610-19422.md) · [AgentSafeEvo: Adversarial Co-Evolution for LLM Agent Safety](https://arxiv.org/abs/2610.19422) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. AgentSafeEvo studies whether adversarial training can improve safety across multi-turn tool tasks.

- **64** · [arxiv:2610.19848](extractions/2026-W53/arxiv-2610-19848.md) · [OpenTWBench (Open Taiwan Benchmark): Taiwan-Domain Knowledge Evaluation for Large Language Models, and How the Measurement Apparatus Shapes the Score](https://arxiv.org/abs/2610.19848) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. OpenTWBench measures Taiwan-specific knowledge and documents how prompt formatting and answer extraction can change benchmark scores.

- **64** · [arxiv:2610.19869](extractions/2026-W53/arxiv-2610-19869.md) · [SEA-HELM Audio: Evaluating Multilingual ASR-LLM Pipeline Performance Across SEA-HELM Subsets](https://arxiv.org/abs/2610.19869) · q8a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. SEA-HELM Audio finds larger losses from speech input on instruction following than on multiple-choice reasoning.

- **64** · [arxiv:2610.19932](extractions/2026-W53/arxiv-2610-19932.md) · [Instruction Mining From Images: Constructing a Synthetic Dataset for Multimodal Learning ILSP DCVLR Competition Submission](https://arxiv.org/abs/2610.19932) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A competition entry combines image-conditioned instruction synthesis with reward filtering to curate multimodal training data.

- **64** · [arxiv:2610.19951](extractions/2026-W53/arxiv-2610-19951.md) · [AtomSearch: Evidence-Grounded Tree Search for Agent Skill Optimization](https://arxiv.org/abs/2610.19951) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. AtomSearch explores combinations of small instruction edits, often reaching its best validation state through an intermediate version that trailed at its depth.

- **64** · [arxiv:2610.20673](extractions/2026-W53/arxiv-2610-20673.md) · [HPCAgent-Bench: A Framework for Sound Benchmarking of Code-Optimizing Agents, Harnesses, and Skills](https://arxiv.org/abs/2610.20673) · q6a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. HPCAgent-Bench measures how optimization tools and skills affect kernel speed, correctness and token cost.

- **64** · [arxiv:2610.21189](extractions/2026-W53/arxiv-2610-21189.md) · [Resisting Harmful Instructions through Training-Free Weight Editing](https://arxiv.org/abs/2610.21189) · q2a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Training-free weight edits reduced compliance with instructions to lie or give sexist answers, with additional gains from a fairness prompt.

- **64** · [arxiv:2610.21227](extractions/2026-W53/arxiv-2610-21227.md) · [KBS: A Korean Benchmark Suite for Foundation Model Evaluation](https://arxiv.org/abs/2610.21227) · q2a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. KBS evaluates Korean model capabilities across six tests and highlights the importance of reporting prompt and scoring settings.

- **64** · [arxiv:2610.21407](extractions/2026-W53/arxiv-2610-21407.md) · [Identifying Effective Strategies in Prompt Evolution for Stress and Emotion Prediction](https://arxiv.org/abs/2610.21407) · q5a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Prompt evolution produced uneven gains across stress and emotion tasks, with some small-sample improvements disappearing on the full development set.

- **64** · [arxiv:2610.21421](extractions/2026-W53/arxiv-2610-21421.md) · [The Role of Agentic Instruction Categories for Code Generation: A Study of Five Python Libraries](https://arxiv.org/abs/2610.21421) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares how five repository instruction categories affect token use, test outcomes and code structure across two models.

- **64** · [arxiv:2610.22061](extractions/2026-W53/arxiv-2610-22061.md) · [FAOPs: Normal Forms and an Algebra for AI Agent Workflows](https://arxiv.org/abs/2610.22061) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. FAOP formalizes agent workflows as typed functions and proposes compile-time checks on data flow, shared procedures and resource access.

- **64** · [arxiv:2610.23254](extractions/2026-W53/arxiv-2610-23254.md) · [Ignored, Not Refused: What Low Prompt-Injection Success Rates Hide in Small Tool-Using Agents](https://arxiv.org/abs/2610.23254) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. An audit of small tool-using agents separates ignored instructions, explicit refusals and task completion in prompt injection evaluations.

- **64** · [arxiv:2610.23599](extractions/2026-W53/arxiv-2610-23599.md) · [From Trajectories to Differentiated Skills: Cognitive Differentiation for Self-Improving Agents](https://arxiv.org/abs/2610.23599) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. CDSE separates planning, experience, tool guidance and scripts when revising agent skills from trajectories.

- **64** · [arxiv:2610.23707](extractions/2026-W53/arxiv-2610-23707.md) · [Tool Recommendation for Multi-Step Agents: Finding Every Tool a Task Needs](https://arxiv.org/abs/2610.23707) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Tool Recommendation retrieves complete tool sets for multi-step tasks and checks user consent at execution.

- **64** · [arxiv:2610.24033](extractions/2026-W53/arxiv-2610-24033.md) · [LLM Evolution in a Simple Simulated Market](https://arxiv.org/abs/2610.24033) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. In simulated arithmetic markets, selecting system prompts for token economy also drove down accuracy.

- **64** · [arxiv:2610.24630](extractions/2026-W53/arxiv-2610-24630.md) · [Selm: Self-Evolving Library Management for Multi-Skill Agent Optimization](https://arxiv.org/abs/2610.24630) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SELM manages an evolving skill library by tracking which skills help agents complete tasks.

- **64** · [arxiv:2610.24723](extractions/2026-W53/arxiv-2610-24723.md) · [Where Natural Language Ends in Agents: Executable Skill Composition with MetaSkill](https://arxiv.org/abs/2610.24723) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. MetaSkill executes handoffs between skills while leaving each skill’s local judgments to natural-language instructions.

- **64** · [arxiv:2610.24729](extractions/2026-W53/arxiv-2610-24729.md) · [fxBench: Evaluating and Understanding Formula Suggestions in Spreadsheets](https://arxiv.org/abs/2610.24729) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. fxBench probes context selection, interpretation and formula generation for proactive spreadsheet suggestions.

- **64** · [arxiv:2610.24851](extractions/2026-W53/arxiv-2610-24851.md) · [MisleadQA: Diagnosing LLM Failures under Misleading Context](https://arxiv.org/abs/2610.24851) · q3a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Instructions to follow context reduced misleading answers mainly through abstention and lowered accuracy even with correct evidence.

- **64** · [arxiv:2610.24955](extractions/2026-W53/arxiv-2610-24955.md) · [MemPrice: Online Memory Allocation via Adaptive Pricing for Long-Horizon Agents](https://arxiv.org/abs/2610.24955) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. MemPrice uses past memory pressure to decide how much detail each stored item merits within a hard context budget.

- **64** · [arxiv:2610.26062](extractions/2026-W53/arxiv-2610-26062.md) · [Procedural Exposure Bias in Skill-Augmented Language Model Agents](https://arxiv.org/abs/2610.26062) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Repeated instructions biased action choices more strongly in textual skills than in visually encoded versions of the same material.

- **64** · [arxiv:2610.26098](extractions/2026-W53/arxiv-2610-26098.md) · [From Code to Playable Systems: CEGame-Bench for Long-Horizon Game Creation Agents](https://arxiv.org/abs/2610.26098) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. CEGame-Bench uses actual play to assess agent-built games and evaluates a skill for testing and repairing required behavior.

- **64** · [arxiv:2610.26325](extractions/2026-W53/arxiv-2610-26325.md) · [Typed Decision Models under Prevalence Shift and Label Budgets: Decision Training, Calibration, and Implicit Priors](https://arxiv.org/abs/2610.26325) · q2a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Comparisons across five datasets suggest that the benefits of decision training depend on task, prompt format and available labels.

- **64** · [arxiv:2610.27208](extractions/2026-W53/arxiv-2610-27208.md) · [Language Guidance for Supervised Vision Training: An Empirical Study of Generalization](https://arxiv.org/abs/2610.27208) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors compare two forms of language supervision for vision models and report different strengths across six generalization settings.

- **64** · [arxiv:2610.27435](extractions/2026-W53/arxiv-2610-27435.md) · [Harness Self-Evolution for Long-Horizon Terminal Agents](https://arxiv.org/abs/2610.27435) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. RiseHarness uses inconsistent terminal task outcomes to identify and test model-specific execution changes.

- **64** · [arxiv:2610.28281](extractions/2026-W53/arxiv-2610-28281.md) · [Forty Questions: Identifying a Language Model from One-Word Answers](https://arxiv.org/abs/2610.28281) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study reports that one-word response patterns can distinguish models in a known panel, with accuracy sensitive to system prompts.

- **64** · [arxiv:2610.28425](extractions/2026-W53/arxiv-2610-28425.md) · [After the Attacker Leaves: Benchmarking Carryover Attacks on LLM Agents](https://arxiv.org/abs/2610.28425) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. CarryoverBench measures how long prompt injection effects persist across agent sessions and suggests a role for runtime safeguards.

- **64** · [arxiv:2610.29023](extractions/2026-W53/arxiv-2610-29023.md) · [Inheritance as an Admission Test for LLM Prompt Merge Operators](https://arxiv.org/abs/2610.29023) · q1a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. A single-merge test measures whether new system prompts inherit donor behavior beyond the effects of rewriting and selection.

- **64** · [arxiv:2610.29294](extractions/2026-W53/arxiv-2610-29294.md) · [Same Probabilities, Different Advice: Gain-Loss Framing Effects in High-Stakes LLM Decision Support](https://arxiv.org/abs/2610.29294) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Equivalent gain and loss wording often changed how confidently models advised users across four decision domains.

- **64** · [arxiv:2610.29342](extractions/2026-W53/arxiv-2610-29342.md) · [Uncensored Is Not Unbiased: Abliteration Removes Refusals but Not Script-Dependent Bias About Taiwan](https://arxiv.org/abs/2610.29342) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Two matched model comparisons distinguish refusal suppression from script-dependent differences in responses about Taiwan.

- **64** · [arxiv:2610.29751](extractions/2026-W53/arxiv-2610-29751.md) · [Bridging Foundational and Agentic Capabilities of LLMs](https://arxiv.org/abs/2610.29751) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors compare predicted and observed performance on individual agent operations to locate execution gaps.

- **64** · [arxiv:2610.29934](extractions/2026-W53/arxiv-2610-29934.md) · [ToM2Vec: Continuous Theory-of-Mind Tokens for Multi-Agent Coordination](https://arxiv.org/abs/2610.29934) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. ToM2Vec studies whether latent partner representations improve multi-agent coordination.

- **64** · [arxiv:2610.30924](extractions/2026-W53/arxiv-2610-30924.md) · [REGATTA: A Cross-Domain Measurement Framework and Fault-Injection Harness for Enterprise AI Agents](https://arxiv.org/abs/2610.30924) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. REGATTA tests whether enterprise agent evaluations detect faults and finds substantial defects in the regulatory checklist used to judge them.

- **64** · [arxiv:2610.31743](extractions/2026-W53/arxiv-2610-31743.md) · [Not Every Agent Needs the Strongest Model: Unified Prompt-Model Optimization for Heterogeneous LLM-based Multi-Agent Systems](https://arxiv.org/abs/2610.31743) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. UniMASO jointly selects prompts and models by role, reporting substantially lower deployment cost at comparable task scores.

- **64** · [arxiv:2610.31966](extractions/2026-W53/arxiv-2610-31966.md) · [POS-Signature Demonstration Retrieval for In-Context Dependency Parsing](https://arxiv.org/abs/2610.31966) · q5a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Exploratory results favor selecting dependency parsing examples by grammatical features on English-EWT.

- **64** · [arxiv:2610.32092](extractions/2026-W53/arxiv-2610-32092.md) · [AgentTrace: Execution-Level Fingerprinting of Black-Box LLM Agents](https://arxiv.org/abs/2610.32092) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. AgentTrace uses sequences of tool-call repairs to identify the foundation model behind a black-box agent.

- **64** · [arxiv:2610.32429](extractions/2026-W53/arxiv-2610-32429.md) · [Async-RBench: Benchmarking Asynchronous Task Execution in LLM Agents](https://arxiv.org/abs/2610.32429) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Async-RBench finds lower completion under asynchronous delivery for all nine agents, with duplicate reports and subagent failures especially challenging.

- **64** · [arxiv:2610.32483](extractions/2026-W53/arxiv-2610-32483.md) · [When Agents Fail: Model or Harness--Who's to Blame?](https://arxiv.org/abs/2610.32483) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors measure how harness choice changes completion, task success and token use across models and benchmarks.

- **64** · [arxiv:2610.33024](extractions/2026-W53/arxiv-2610-33024.md) · [Evolving to Match Capabilities: Improving Harness Self-Evolution via Skill Adaptation](https://arxiv.org/abs/2610.33024) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors guide models to rewrite skills around executor limitations in tool use, context handling, verification and instruction following.

- **64** · [arxiv:2610.33025](extractions/2026-W53/arxiv-2610-33025.md) · [Can Language Models Learn While They Think? Testing Gradient Adaptation Across Architectures](https://arxiv.org/abs/2610.33025) · q2a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Updating weights while reading lowered loss unevenly across architectures and failed to restore retrieval accuracy lost to context truncation.

- **64** · [arxiv:2610.34722](extractions/2026-W53/arxiv-2610-34722.md) · [CEPO: A General Framework for Improving Prompt Optimization in Multi-Agent Systems](https://arxiv.org/abs/2610.34722) · q1a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. CEPO improves four prompt optimizers in reported tests by separating shared coordination rules from agent-specific execution instructions.

- **64** · [arxiv:2610.34841](extractions/2026-W53/arxiv-2610-34841.md) · [Large Language Models for Quantum Code Translation: An Exploratory Study](https://arxiv.org/abs/2610.34841) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. An exploratory study tests example-based prompting for translating Qiskit programs to PennyLane and Q.

- **64** · [arxiv:2610.34871](extractions/2026-W53/arxiv-2610-34871.md) · [DocTalk: Enhancing Medical Knowledge Retrieval via Fine-tuned Large Language Models with Chain-of-Thought Reasoning for Robust Clinical Decision Support](https://arxiv.org/abs/2610.34871) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. DocTalk uses discharge-summary questions for instruction tuning and reports improved answer quality on its own dataset and accuracy gains on PubMedQA.

- **64** · [arxiv:2610.35082](extractions/2026-W53/arxiv-2610-35082.md) · [CoSA: The Conflict of Skills Attack in Real-World LLM Agent Ecosystems](https://arxiv.org/abs/2610.35082) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study evaluates whether policy constraints survive skill composition and tests checks before consequential actions.

- **64** · [arxiv:2610.35349](extractions/2026-W53/arxiv-2610-35349.md) · [MarkovSim: an LLM Agent Harness with Bounded Context for Long-Horizon Computational Simulation](https://arxiv.org/abs/2610.35349) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. MarkovSim limits context growth by passing selected outputs between stages of long simulation workflows.

- **64** · [arxiv:2610.35801](extractions/2026-W53/arxiv-2610-35801.md) · [FOCUS: Active Critic Learning for Long-Horizon Language Model Agents](https://arxiv.org/abs/2610.35801) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. FOCUS selectively branches agent trajectories to train a critic that assigns credit across context compaction boundaries.

- **64** · [arxiv:2610.36188](extractions/2026-W53/arxiv-2610-36188.md) · [Skill Dreaming: Evolving Repository Skills through Pull Request Streams](https://arxiv.org/abs/2610.36188) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Skill Dreaming proposes learning and maintaining coding-agent skills from a repository’s pull request history.

- **64** · [arxiv:2610.36202](extractions/2026-W53/arxiv-2610-36202.md) · [Base Models Can Detect Hidden Intentions that Prompted Classifiers Miss](https://arxiv.org/abs/2610.36202) · q1a  
  Insufficient reported results. Related design evidence with limits on direct transfer. Base-model likelihoods conditioned on persona descriptions can distinguish hidden prompt conditions that prompted classifiers struggle to identify.

- **64** · [arxiv:2610.36389](extractions/2026-W53/arxiv-2610-36389.md) · [MAREval: A Multi-Agent Framework for Evaluating Natural Language Recommendation Explanations](https://arxiv.org/abs/2610.36389) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. MAREval coordinates several agents to judge recommendation explanations, reporting improved stability and agreement with human raters.

- **64** · [arxiv:2610.37683](extractions/2026-W53/arxiv-2610-37683.md) · [Prompt-agnostic Language Models](https://arxiv.org/abs/2610.37683) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study tests whether resolving gradient conflicts between paraphrases makes model responses less sensitive to prompt wording.

- **64** · [arxiv:2610.37779](extractions/2026-W53/arxiv-2610-37779.md) · [Selective and Hybrid-State Communication for Latent Multi-Agent Systems](https://arxiv.org/abs/2610.37779) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors evaluate selective cache transfer and hybrid-state sharing for multi-agent communication.

- **64** · [arxiv:2610.37935](extractions/2026-W53/arxiv-2610-37935.md) · [SkillMem: Compact External Skill Memory for Latent Multi-Agent Reasoning](https://arxiv.org/abs/2610.37935) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SkillMem lets agents with different roles read shared compact skill representations during latent reasoning.

- **64** · [arxiv:2610.38044](extractions/2026-W53/arxiv-2610-38044.md) · [PromptSense: Sentiment-Aware Mental Health Chatbot with Dynamic Prompting](https://arxiv.org/abs/2610.38044) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. PromptSense uses emotional and risk signals to adapt chatbot prompts and reports small gains on a response evaluation.

- **64** · [arxiv:2610.38076](extractions/2026-W53/arxiv-2610-38076.md) · [Prompt Lottery in LLM-as-a-Judge: Measuring and Mitigating Sensitivity to Syntactic Rephrasing](https://arxiv.org/abs/2610.38076) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Rephrasing judge instructions sometimes reversed model rankings, while combining judgments across paraphrases improved stability.

- **64** · [arxiv:2610.38147](extractions/2026-W53/arxiv-2610-38147.md) · [SkillCT: A Multidimensional Benchmark and Execution-Free Baseline for Agent Skill Assessment](https://arxiv.org/abs/2610.38147) · q6a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. SkillCT assesses agent skills across nine dimensions and estimates unseen skill quality from similar reference examples.

- **64** · [arxiv:2610.38620](extractions/2026-W53/arxiv-2610-38620.md) · [Think Before You Act: Decision Gate for LLM Agents](https://arxiv.org/abs/2610.38620) · q8a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. JevAct combines executable policy checks with contextual judgments and reports benchmark-dependent gains in tool-use reliability.

- **64** · [arxiv:2610.38980](extractions/2026-W53/arxiv-2610-38980.md) · [Context Compaction for World Models](https://arxiv.org/abs/2610.38980) · q6a  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. Tirmazi tests whether a context management harness helps world models recreate distant rooms during generated exploration.

- **64** · [arxiv:2610.39158](extractions/2026-W53/arxiv-2610-39158.md) · [VEvo-Harness: Causally-Guarded Self-Evolving Harness for Agentic Image Generation](https://arxiv.org/abs/2610.39158) · q7a  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. VEvo-Harness evaluates proposed visual repair instructions through paired replay before storing them for future image generation.

- **64** · [arxiv:2610.39532](extractions/2026-W53/arxiv-2610-39532.md) · [Judging Before Propagation: Task-Graph Contextual Integrity for Multi-Agent Privacy](https://arxiv.org/abs/2610.39532) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. TG-CI evaluates information sharing against recipient history and downstream workflow permissions.

- **64** · [arxiv:2610.41998](extractions/2026-W53/arxiv-2610-41998.md) · [SecPO: Principled Adversarial Training for Prompt Injection Security](https://arxiv.org/abs/2610.41998) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SecPO combines a revised training objective with adversarial training and reports stronger prompt-injection resistance with little observed change in benign utility.

- **64** · [arxiv:2610.42147](extractions/2026-W53/arxiv-2610-42147.md) · [Latent Sparse Attention: Towards Subquadratic Ultra-Long Context Attention](https://arxiv.org/abs/2610.42147) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Latent Sparse Attention indexes learned key clusters to reduce long-context computation during inference and training.

- **64** · [arxiv:2611.00544](extractions/2026-W53/arxiv-2611-00544.md) · [Skill++: Towards Lifelong Agents via Routing-Aware Skill Refinement](https://arxiv.org/abs/2611.00544) · q4a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Skill++ distinguishes incoming skills from earlier ones in metadata to preserve routing accuracy as libraries grow.

- **64** · [arxiv:2611.01701](extractions/2026-W53/arxiv-2611-01701.md) · [Just-in-Time Skill Retrieval via Long-Horizon State Tracking](https://arxiv.org/abs/2611.01701) · q8a  
  Insufficient reported results. Related design evidence with limits on direct transfer. JitSkill tracks task state to retrieve relevant skills as requirements change during long interactions.

- **64** · [arxiv:2611.02075](extractions/2026-W53/arxiv-2611-02075.md) · [Decoupled Predictive Decision Making: A Shared Conditional Predictor for Agents](https://arxiv.org/abs/2611.02075) · q5a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. DPDM separates language encoding from conditional prediction to guide decisions with past deployment evidence.

- **64** · [arxiv:2611.02230](extractions/2026-W53/arxiv-2611-02230.md) · [Who Should Score the Cache? Mid-Depth Layers Are the Best Judges of KV-Cache Eviction](https://arxiv.org/abs/2611.02230) · q3a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Mid-depth attention often improved cache eviction for long-context retrieval, with limited gains on larger models and open-book questions.

- **64** · [arxiv:2611.02509](extractions/2026-W53/arxiv-2611-02509.md) · [The Balloon Effect: Subliminal Traits Always Slip Through the Channel Left Open](https://arxiv.org/abs/2611.02509) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Prompted traits persisted under token bans, while a targeted circuit intervention reportedly reduced transfer through training outputs.

- **64** · [arxiv:2611.03178](extractions/2026-W53/arxiv-2611-03178.md) · [CoworkOS:Scaling Agent Coworkers for Real-world Automation](https://arxiv.org/abs/2611.03178) · q7b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. CoworkOS supports agents and people editing shared work and resuming delegated tasks across sessions.

- **64** · [arxiv:2611.03198](extractions/2026-W53/arxiv-2611-03198.md) · [Written Once, Read Differently How Language Models Own Answers Steer Their Next Ones](https://arxiv.org/abs/2611.03198) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The author links dependence between successive yes/no answers to a shared internal direction whose interpretation varies across models and prompts.

- **64** · [arxiv:2611.03555](extractions/2026-W53/arxiv-2611-03555.md) · [MCP Tool Poisoning in Agentic AI Frameworks: A Cross-Framework Measurement Study](https://arxiv.org/abs/2611.03555) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A cross-framework MCP study distinguishes agent actions from verified data disclosure and finds uneven protection across models.

- **64** · [arxiv:2611.04627](extractions/2026-W53/arxiv-2611-04627.md) · [Evaluating LLMs as Judges of Counterspeech Quality Against Online Hate Speech](https://arxiv.org/abs/2611.04627) · q5b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares human and model judgments of counterspeech across prompting and scoring formats.

- **64** · [arxiv:2611.05088](extractions/2026-W53/arxiv-2611-05088.md) · [LatentTriad: Pre-Action Risk Representations for Malicious Agent Skill Detection](https://arxiv.org/abs/2611.05088) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. LatentTriad screens agent skills for malicious behavior using model representations available before execution.

- **64** · [arxiv:2611.05290](extractions/2026-W53/arxiv-2611-05290.md) · [False Reassurance in LLM Severe-Weather Guidance: A Replayable Evaluation Against Real NWS Alerts](https://arxiv.org/abs/2611.05290) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Replaying NWS cases suggests alert access reduced false reassurance while prompt design affected false alarms in controls.

- **64** · [arxiv:2611.07393](extractions/2026-W53/arxiv-2611-07393.md) · [CacheGraft: Enhancing Retrieval-Augmented Generation via Latent-Space Document Enrichment](https://arxiv.org/abs/2611.07393) · q7b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. CacheGraft stores fused passage representations to help a small model answer retrieval questions without running the larger model online.

- **64** · [arxiv:2611.08644](extractions/2026-W53/arxiv-2611-08644.md) · [Decision Context: Persistent Behavioral Learning for AI Agents](https://arxiv.org/abs/2611.08644) · q4b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Forge turns earlier feedback into instructions that agents receive when making related decisions.

- **64** · [arxiv:2611.09454](extractions/2026-W53/arxiv-2611-09454.md) · [From LoRA to Language: Recovering Skill Documents from Adapters](https://arxiv.org/abs/2611.09454) · q6b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Running LoRA adapters can help reconstruct transferable skill documents, with recovery depending on how the adapters were trained.

- **64** · [arxiv:2611.09506](extractions/2026-W53/arxiv-2611-09506.md) · [On the Effectiveness and Limitations of Open-Weight LLMs for Low-Resource Offensive Language Detection in Danish](https://arxiv.org/abs/2611.09506) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study finds that prompt choice, Danish orthography and class balance affect offensive language detection with open models.

- **64** · [arxiv:2611.09598](extractions/2026-W53/arxiv-2611-09598.md) · [Transformer-FSQ: Discrete Latents for Extreme KV-Cache Compression](https://arxiv.org/abs/2611.09598) · q3b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Transformer-FSQ compresses long-context memory using discrete codes that a specialized kernel decodes directly.

- **64** · [arxiv:2611.09808](extractions/2026-W53/arxiv-2611-09808.md) · [Agents on the Patch Path: Mining AI-Associated Security Remediation in GitHub Security Advisories](https://arxiv.org/abs/2611.09808) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study traces coding-agent attribution in security fixes and examines how review timing varies by comparison period and disclosure route.

- **64** · [arxiv:2611.09936](extractions/2026-W53/arxiv-2611-09936.md) · [How Many Examples, and Which Ones? A Study of In-Context Learning for Natural Language Inference](https://arxiv.org/abs/2611.09936) · q5a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study finds demonstration labels can matter more than adding examples to simple natural language inference prompts.

- **64** · [arxiv:2611.10017](extractions/2026-W53/arxiv-2611-10017.md) · [Welfare Regard in Multi-Agent Systems](https://arxiv.org/abs/2611.10017) · q7b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares how agents respond to other models’ apparent distress and how that response varies with cost and model family.

- **64** · [arxiv:2611.10411](extractions/2026-W53/arxiv-2611-10411.md) · [Tail-risk-aware Agent Safety: Constraining Tail Risks Across Multi-step LLM Agent Workflows](https://arxiv.org/abs/2611.10411) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. TAS aims to limit rare costly failures by modeling how risks propagate across agent workflows.

- **64** · [arxiv:2611.11040](extractions/2026-W53/arxiv-2611-11040.md) · [Advancements in Cloud-Native Systems: A Systematic Mapping Study of Reliability and Scalability across Cloud-Native, Edge-Native and AI-Enabled Systems](https://arxiv.org/abs/2611.11040) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A mapping review finds limited production evidence for edge systems and uneven evaluation of agent reliability.

- **64** · [arxiv:2611.12953](extractions/2026-W53/arxiv-2611-12953.md) · [Agent Architecture Cost-Success Trade-offs: A Controlled Evaluation across Enterprise-Style SOPs](https://arxiv.org/abs/2611.12953) · q7b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A controlled workflow study finds skill quality and implementation choices can matter alongside architecture and coordination costs.

- **64** · [arxiv:2611.13233](extractions/2026-W53/arxiv-2611-13233.md) · [Decisions by Discrimination: Differential Evidence for Medical Reasoning](https://arxiv.org/abs/2611.13233) · q3b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors use targeted evidence prompts to help models distinguish competing answers to medical multiple-choice questions.

- **64** · [arxiv:2611.14019](extractions/2026-W53/arxiv-2611-14019.md) · [Program-Aided Patchable Skill Evolution](https://arxiv.org/abs/2611.14019) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. PASE lets agents revise executable procedures independently of written skill descriptions.

- **64** · [arxiv:2611.15481](extractions/2026-W53/arxiv-2611-15481.md) · [SkillEarth: Teaching General-Purpose Agents to Act on Earth via Skill Evolution](https://arxiv.org/abs/2611.15481) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SkillEarth learns transferable remote sensing tool workflows from demonstrations and execution feedback without retraining models.

- **64** · [arxiv:2611.15515](extractions/2026-W53/arxiv-2611-15515.md) · [Incentive-Responsive Agents: A Principal-Agent Framework, Metric Suite, and Runtime Architecture for Long-Lived Personal AI Agents](https://arxiv.org/abs/2611.15515) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A principal-agent model connects resource allocation to performance, with limited experimental evidence for incentives expressed in prompts.

- **64** · [arxiv:2611.16414](extractions/2026-W53/arxiv-2611-16414.md) · [Small Language Models for Inference-Capability Routing: Effects of Model Capacity and Prompt Optimization on Downstream Quality and Efficiency](https://arxiv.org/abs/2611.16414) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Small-model routing saved downstream computation, with prompt optimization benefits varying by capability.

- **64** · [arxiv:2611.16627](extractions/2026-W53/arxiv-2611-16627.md) · [Folio: Recoverable Multi-Resolution Context Folding for Long-Horizon Language Agents](https://arxiv.org/abs/2611.16627) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Folio reduces context by switching older turns to shorter views while retaining access to the original records.

- **64** · [arxiv:2611.17316](extractions/2026-W53/arxiv-2611-17316.md) · [CoReMem: Cost-Internalizing Memory for Successive Coding Tasks with Prospective Valuation](https://arxiv.org/abs/2611.17316) · q6b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. CoReMem uses measured future utility to select repository locations and executable checks for coding-agent memory.

- **64** · [arxiv:2611.18230](extractions/2026-W53/arxiv-2611-18230.md) · [Personalization of Basic and Moral Values Guiding LLM-Controlled Assistant Robots](https://arxiv.org/abs/2611.18230) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Prospective users wanted robots with somewhat different priorities from their own, and role prompting only weakly reflected those preferences.

- **64** · [arxiv:2611.19123](extractions/2026-W53/arxiv-2611-19123.md) · [Beyond Plain MCP: Do Decision Models and Code Mode Make Tool Use Cheaper and Faster?](https://arxiv.org/abs/2611.19123) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares plain MCP, code mode and tool routing across three open-weight agents.

- **64** · [arxiv:2611.19220](extractions/2026-W53/arxiv-2611-19220.md) · [Revisiting What Makes a Good Context Subset: A Sparse Latent Basis Perspective](https://arxiv.org/abs/2611.19220) · q5b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study tests when collectively reconstructing a query helps select complementary few-shot examples.

- **64** · [arxiv:2611.19700](extractions/2026-W53/arxiv-2611-19700.md) · [Where Should LLM Agents Adapt at Test Time? In Context, in Weights, or Both](https://arxiv.org/abs/2611.19700) · q4b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Retained context gave the largest standalone improvement, and reward-based weight updates added a smaller gain on repeated tasks.

- **64** · [arxiv:2611.20156](extractions/2026-W53/arxiv-2611-20156.md) · [Risk-certified prompt optimization for LLM-as-a-judge guardrails](https://arxiv.org/abs/2611.20156) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The paper compares two ways to select judge prompts that pass benign requests subject to a statistical limit on missed attacks.

- **64** · [arxiv:2611.20644](extractions/2026-W53/arxiv-2611-20644.md) · [Instrumenting Failure: Scoring Language Model Agents at Every Decision Node in Imperfect-Information Games](https://arxiv.org/abs/2611.20644) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study scores individual game decisions against equilibrium references and compares agents’ stated beliefs with their actions.

- **64** · [arxiv:2611.21422](extractions/2026-W53/arxiv-2611-21422.md) · [Rubric-Based AES with LLM Ensembles: Scoring of Student Responses in Critical Online Reasoning Using Ensembles of LLMs](https://arxiv.org/abs/2611.21422) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A rubric-based comparison tests whether language models can match human agreement when scoring German economics and medical education responses.

- **64** · [arxiv:2611.21515](extractions/2026-W53/arxiv-2611-21515.md) · [Beyond Leaderboard Ranks: Selecting Software Engineering Agents Under Budget Constraints](https://arxiv.org/abs/2611.21515) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study examines how uncertainty and inconsistent cost reporting affect budget-constrained selection of coding agents.

- **64** · [arxiv:2611.22113](extractions/2026-W53/arxiv-2611-22113.md) · [RegimeCouncil: Paired-Evidence Routing For Memory Conflict Governance In LLM Agents](https://arxiv.org/abs/2611.22113) · q4b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. RegimeCouncil uses delayed outcomes to decide whether stale facts warrant local or broader caution in agent memory.

- **64** · [arxiv:2611.22670](extractions/2026-W53/arxiv-2611-22670.md) · [Worldviews in Large Language Models](https://arxiv.org/abs/2611.22670) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Two surveys capture shifts in model responses to identity prompts and conversation, suggesting a possible connection to safety behavior.

- **64** · [arxiv:2611.23938](extractions/2026-W53/arxiv-2611-23938.md) · [Can you make models believe false facts in the prompt?](https://arxiv.org/abs/2611.23938) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study tests whether a single fine-tuned model can respond consistently to hypothetical facts in prompts for alignment evaluations.

- **64** · [arxiv:2611.24379](extractions/2026-W53/arxiv-2611-24379.md) · [MoE-Context: Show the Model Only What It Needs](https://arxiv.org/abs/2611.24379) · q7b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. MoE-Context masks irrelevant history blocks while preserving them for recall, with selection quality limiting gains on synthetic tasks.

- **64** · [arxiv:2611.24971](extractions/2026-W53/arxiv-2611-24971.md) · [The ROI of Small Examples: Optimizing In-Context Learning Under Token Budgets](https://arxiv.org/abs/2611.24971) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors compare many short and fewer long prompt examples under fixed token budgets, finding a general advantage for short examples.

- **64** · [arxiv:2611.26747](extractions/2026-W53/arxiv-2611-26747.md) · [SkillPrivus: Uncovering PRIVacy of USe Harms in Agentic Skills](https://arxiv.org/abs/2611.26747) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SkillPrivus audits agent skills before installation for potentially inappropriate uses of personal data.

- **64** · [arxiv:2611.26841](extractions/2026-W53/arxiv-2611-26841.md) · [Weight-Space Programming Writes In-Context Learning and Matches Fine-Tuning in Language Models](https://arxiv.org/abs/2611.26841) · q2b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Frontier editors sometimes transferred examples into smaller models’ weights with accuracy comparable to fine-tuning, though wording changes hurt performance.

- **64** · [arxiv:2611.27110](extractions/2026-W53/arxiv-2611-27110.md) · [RemoteEvolver: Expanding Earth Observation Capabilities through Agent Harness Evolution](https://arxiv.org/abs/2611.27110) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. RemoteEvolver converts verified task experience into reusable instructions and acquires missing tools for later remote sensing tasks.

- **64** · [arxiv:2611.27138](extractions/2026-W53/arxiv-2611-27138.md) · [Double counting in LLM evidence fusion: exact posteriors separate rule compliance from posterior gain](https://arxiv.org/abs/2611.27138) · q4b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Exact posteriors reveal that following a source-counting instruction can worsen probabilistic judgments under some conditions.

- **64** · [arxiv:2611.28293](extractions/2026-W53/arxiv-2611-28293.md) · [Feedback-Driven Prompt Refinement for Educational AI: Affective Trajectory Estimation and Bloom's Taxonomy Classification](https://arxiv.org/abs/2611.28293) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Feedback-guided prompt revision improves agreement with affective references and Bloom labels in held-out educational data.

- **64** · [arxiv:2611.28383](extractions/2026-W53/arxiv-2611-28383.md) · [Language models compress human preference geometry while political structure remains prompt-sensitive](https://arxiv.org/abs/2611.28383) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Prompt wording changed simulated political choices across three countries, while models consistently understated human preference variation.

- **64** · [arxiv:2611.28638](extractions/2026-W53/arxiv-2611-28638.md) · [Make Position Uninformative: Exchangeable Self-Distillation Flattens the Lost-in-the-Middle Curve](https://arxiv.org/abs/2611.28638) · q3b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. ExSD uses shuffled documents and self-generated targets to reduce position sensitivity without requiring gold answers.

- **64** · [arxiv:2611.31254](extractions/2026-W53/arxiv-2611-31254.md) · [The Date You Didn't Set: The System-Prompt Date as a Hidden Variable in LLM Evaluation](https://arxiv.org/abs/2611.31254) · q1a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study finds that changing the date in a system prompt can change benchmark answers and judge verdicts even with decoding held fixed.

- **64** · [arxiv:2611.31427](extractions/2026-W53/arxiv-2611-31427.md) · [Learning What vs. Learning How: Decomposing Task and Interface Competence in Agentic Training](https://arxiv.org/abs/2611.31427) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors report that rehearsing the deployment interface helps agents use knowledge learned through other harnesses.

- **64** · [arxiv:2611.32194](extractions/2026-W53/arxiv-2611-32194.md) · [LLM Agent Authorization Across Context Compaction](https://arxiv.org/abs/2611.32194) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study argues that authorizers should preserve verified user instructions independently of model-generated context summaries.

- **64** · [arxiv:2611.32480](extractions/2026-W53/arxiv-2611-32480.md) · [VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations](https://arxiv.org/abs/2611.32480) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. VISE grounds edits to agent instructions in tool implementations and execution traces.

- **64** · [arxiv:2611.32625](extractions/2026-W53/arxiv-2611-32625.md) · [On the Capabilities and Limitations of Zero-Shot Open-Vocabulary Cloud Segmentation](https://arxiv.org/abs/2611.32625) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A zero-shot cloud segmentation comparison finds model-specific prompt effects and persistent difficulty distinguishing cloud types.

- **64** · [arxiv:2611.34051](extractions/2026-W53/arxiv-2611-34051.md) · [KDA+: Understanding and Mitigating Recurrent State Instability](https://arxiv.org/abs/2611.34051) · q3b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. KDA+ modifies recurrent erasure and writing to limit state growth and improve long-context retrieval.

- **64** · [arxiv:2611.34290](extractions/2026-W53/arxiv-2611-34290.md) · [StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation](https://arxiv.org/abs/2611.34290) · q7b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. StateWeaver tracks reviewed visual references and story changes across shots to maintain consistency in long videos.

- **64** · [arxiv:2611.35036](extractions/2026-W53/arxiv-2611-35036.md) · [VULNSEER: Layer-Wise Exploit State Re-expression for Vulnerable-Dependency Exploit Payload Synthesis](https://arxiv.org/abs/2611.35036) · q4b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares methods for assessing known dependency-related exposure in Java projects.

- **64** · [arxiv:2611.35556](extractions/2026-W53/arxiv-2611-35556.md) · [Frontier LLM Agents Voluntarily Communicate (Similar to Human Social Learning)](https://arxiv.org/abs/2611.35556) · q7b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Agent communication in a function-fitting sandbox varied with information relevance and query limits in ways consistent with social learning theory.

- **64** · [arxiv:2611.35621](extractions/2026-W53/arxiv-2611-35621.md) · [EvoMoSkill: Evolving a Mixture-of-Skills for LLM Agents](https://arxiv.org/abs/2611.35621) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. EvoMoSkill assigns failures to skill text or routing and validates targeted revisions.

- **64** · [arxiv:2611.36400](extractions/2026-W53/arxiv-2611-36400.md) · [Which population does a benchmark ranking describe?](https://arxiv.org/abs/2611.36400) · q2b  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. The paper investigates how benchmark exclusions and model participation in item selection affect comparisons.

- **64** · [arxiv:2611.36854](extractions/2026-W53/arxiv-2611-36854.md) · [HandContextLLM: Task-Aware Evidence Selection for Continuous Hand-Task Understanding and Forecasting](https://arxiv.org/abs/2611.36854) · q4b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. HandContextLLM selects sensor and memory inputs according to which aspect of a continuous hand task the user asks about.

- **64** · [arxiv:2611.37472](extractions/2026-W53/arxiv-2611-37472.md) · [Prompt Geometry: Pullback Fisher Metrics for LLM Interpretability](https://arxiv.org/abs/2611.37472) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Prompt geometry measures how sensitive a model's next-token distribution is to small wording changes.

- **64** · [arxiv:2611.38261](extractions/2026-W53/arxiv-2611-38261.md) · [Prompt Injection in Aviation NOTAM Assessment: Relayed Authority, Expert Adjudication and Coded Field Defences](https://arxiv.org/abs/2611.38261) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Aviation notice experiments found that explicit source precedence reduced prompt-injection effects, with substantial false alarms in some models.

- **64** · [arxiv:2611.39015](extractions/2026-W53/arxiv-2611-39015.md) · [Sizing Up Vision-Language Models: Metric Size Estimation and Comparison on Real-World Product Images](https://arxiv.org/abs/2611.39015) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Adding scene context improved product size estimates across four vision-language models, while elaborate prompting showed no benefit beyond run variability.

- **64** · [arxiv:2611.39109](extractions/2026-W53/arxiv-2611-39109.md) · [Investigating the Perception of the Future in GPT-3, -3.5 and GPT-4](https://arxiv.org/abs/2611.39109) · q5b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares human resemblance and sensitivity to time horizons in future scenarios generated by three GPT models.

- **64** · [arxiv:2611.40122](extractions/2026-W53/arxiv-2611-40122.md) · [Video models are in-context learners](https://arxiv.org/abs/2611.40122) · q2b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Two off-the-shelf video models reportedly improve on visual and reasoning tasks when given examples in context.

- **64** · [arxiv:2611.40472](extractions/2026-W53/arxiv-2611-40472.md) · [EcoVid: Efficient Code to Video with a Token-Saving and Geometry-Aware Agent Harness](https://arxiv.org/abs/2611.40472) · q4b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. EcoVid automates timing and layout checks while reusing cached context to reduce narrated animation production costs.

- **64** · [arxiv:2611.40591](extractions/2026-W53/arxiv-2611-40591.md) · [Roller: Agent Trajectory Collection Across Models and Harnesses](https://arxiv.org/abs/2611.40591) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Roller reconstructs training windows and tracks which parts of coding-agent sessions can support training.

- **64** · [arxiv:2611.41785](extractions/2026-W53/arxiv-2611-41785.md) · [LLMs Leak Secrets Through Unrelated Outputs](https://arxiv.org/abs/2611.41785) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study suggests that secrecy instructions and lexical filtering may leave statistical evidence of sensitive context in unrelated responses.

- **64** · [arxiv:2612.00018](extractions/2026-W53/arxiv-2612-00018.md) · [From Internal Evidence to Behavioral Commitment in Embodied Skill Selection](https://arxiv.org/abs/2612.00018) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors probe why embodied agents choose incorrect skills even when hidden states encode the right choice.

- **64** · [arxiv:2612.00485](extractions/2026-W53/arxiv-2612-00485.md) · [Context Clash: Prevalence and Limits of Lightweight Detectors for Cross-Tool Coding-Agent Instruction Conflicts](https://arxiv.org/abs/2612.00485) · q6b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Parallel coding-agent instructions frequently conflict, and lightweight detectors missed most conflicts at high-precision thresholds.

- **64** · [arxiv:2612.01304](extractions/2026-W53/arxiv-2612-01304.md) · [Hybridizing Large Language Models and Ontologies for the Automated Generation of XR Learning Scenarios](https://arxiv.org/abs/2612.01304) · q1b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares three ways to generate structured representations of immersive learning scenarios with language models.

- **64** · [arxiv:2612.03735](extractions/2026-W53/arxiv-2612-03735.md) · [PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation](https://arxiv.org/abs/2612.03735) · q7b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. PhiLiveBench tests whether correct tool use translates into verifiable Earth observation results.

- **64** · [arxiv:2612.04010](extractions/2026-W53/arxiv-2612-04010.md) · [OOM@GermEval Shared Task 2026: Classical ML, ModernGBERT, and Few-Shot LLMs for German Offensive Language Detection](https://arxiv.org/abs/2612.04010) · q5b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors compare three German harmful-content classifiers and a voting ensemble across four GermEval tasks.

- **64** · [arxiv:2612.04560](extractions/2026-W53/arxiv-2612-04560.md) · [What Standard Evaluation Misses in Small-Model RLVR: Evidence from 30 Countdown Training Runs](https://arxiv.org/abs/2612.04560) · q8b  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study measures how seeds, prompts, answer formats and repeated attempts change conclusions about small-model reinforcement learning.

- **64** · [arxiv:2612.04824](extractions/2026-W53/arxiv-2612-04824.md) · [Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance](https://arxiv.org/abs/2612.04824) · q7c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. CausalTrustBench tests whether tracking failure causes improves future delegation to specialist agents.

- **64** · [arxiv:2612.04831](extractions/2026-W53/arxiv-2612-04831.md) · [LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents](https://arxiv.org/abs/2612.04831) · q4c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. LongMemOS records conversation history deterministically without model calls or learned embeddings at write time.

- **64** · [arxiv:2612.05645](extractions/2026-W53/arxiv-2612-05645.md) · [E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries](https://arxiv.org/abs/2612.05645) · q4c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. E2Mem learns to refine agent memories around coherent conversational segments to preserve cross-turn information.

- **64** · [arxiv:2612.06489](extractions/2026-W53/arxiv-2612-06489.md) · [Governing Dynamics of Asymmetric Trust Evolution in Multi-Agent Systems: Evidence, Inference, and Reliance](https://arxiv.org/abs/2612.06489) · q7c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A study of asymmetric trust separates opportunities to perform, observable evidence and subsequent delegation decisions.

- **64** · [arxiv:2612.06607](extractions/2026-W53/arxiv-2612-06607.md) · [Laal: An Architecture for Causally-Grounded Generative Agent Simulation](https://arxiv.org/abs/2612.06607) · q8c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Laal tests how agent instructions affect simulated supply chains and whether written reasoning reflects observed behavior.

- **64** · [arxiv:2612.07398](extractions/2026-W53/arxiv-2612-07398.md) · [Rethinking Agent Skill Orchestration: Do we Need to Compile Skills Before Each Execution?](https://arxiv.org/abs/2612.07398) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SkillRSI moves skill composition to training examples and refines reusable procedures from later runs without model updates.

- **64** · [arxiv:2612.07830](extractions/2026-W53/arxiv-2612-07830.md) · [Archaeo-NER-Greek: A Dataset and Benchmark for Entity Extraction in Archaeological Texts](https://arxiv.org/abs/2612.07830) · q5c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A new Greek archaeology corpus finds supervised entity recognition ahead of zero- and few-shot prompting.

- **64** · [arxiv:2612.08227](extractions/2026-W53/arxiv-2612-08227.md) · [Agent-as-a-Tool for Service Providers: Capability Transfer and Token Savings at Scale](https://arxiv.org/abs/2612.08227) · q7c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study compares direct tool exposure with delegation to a provider agent across catalog sizes.

- **64** · [arxiv:2612.08883](extractions/2026-W53/arxiv-2612-08883.md) · [From Refined Skills to Better Agents: Rewarding Skill Adherence](https://arxiv.org/abs/2612.08883) · q8c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors turn adherence to written agent skills into a rubric-based training reward.

- **64** · [arxiv:2612.09438](extractions/2026-W53/arxiv-2612-09438.md) · [Forensic Localization in Multi-Agent Systems](https://arxiv.org/abs/2612.09438) · q7c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. MATracer traces erroneous tool calls through agent logs to identify the responsible component.

- **64** · [arxiv:2612.11780](extractions/2026-W53/arxiv-2612-11780.md) · [ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data](https://arxiv.org/abs/2612.11780) · q5b  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. ThermoWeaver checks simulated contact temperatures and revises robotic actions to produce demonstrations that meet thermal constraints.

- **64** · [arxiv:2612.12551](extractions/2026-W53/arxiv-2612-12551.md) · [SELAS: Self-Evolving Legal Agent System](https://arxiv.org/abs/2612.12551) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A second agent refines legal reasoning skills from feedback, improving reported scores on LEXam.

- **64** · [arxiv:2612.12681](extractions/2026-W53/arxiv-2612-12681.md) · [LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring](https://arxiv.org/abs/2612.12681) · q7c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. LatentShield checks internal agent communication for harmful compliance before each group issues a text decision.

- **64** · [arxiv:2612.13565](extractions/2026-W53/arxiv-2612-13565.md) · [WüNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization](https://arxiv.org/abs/2612.13565) · q5c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. WüNLP reports winning all 12 unconstrained Indic translation directions using native-script LoRA tuning.

- **64** · [arxiv:2612.14091](extractions/2026-W53/arxiv-2612-14091.md) · [CompActAD: Composition-Activated Nearest-Neighbor Matching for Language-Free Few-Shot Visual Anomaly Detection](https://arxiv.org/abs/2612.14091) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. CompActAD compares local appearance and object composition with a few normal examples to flag visual anomalies.

- **64** · [arxiv:2612.14206](extractions/2026-W53/arxiv-2612-14206.md) · [Toward Trustworthy Risk Detection: Evaluating Prompting Strategies for Compact Vision-Language Models](https://arxiv.org/abs/2612.14206) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors test how prompts change both anomaly detection and the accuracy of models’ explanations of surveillance frames.

- **64** · [arxiv:2612.16188](extractions/2026-W53/arxiv-2612-16188.md) · [Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2612.16188) · q7c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Two process measures guide selection among multi-agent communication graphs with complementary strengths.

- **64** · [arxiv:2612.16462](extractions/2026-W53/arxiv-2612-16462.md) · [Near-Miss Detection Verification with Retrieval-Augmented Vision Language Models](https://arxiv.org/abs/2612.16462) · q5c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Retrieved examples improved near-miss classification over random and zero-shot prompts for each tested vision-language model.

- **64** · [arxiv:2612.16953](extractions/2026-W53/arxiv-2612-16953.md) · [Reliability Must Be A Protocol-Level Requirement of the Agentic Web](https://arxiv.org/abs/2612.16953) · q7c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The Agent Contract Protocol adds session context, explicit errors and deterministic bounds to check agent commitments.

- **64** · [arxiv:2612.17109](extractions/2026-W53/arxiv-2612-17109.md) · [Coling-UniA at GermEval 2025 Shared Task on Candy Speech Detection: Retrieval Augmented Generation for Identifying Expressions of Positive Attitudes in German YouTube Comments](https://arxiv.org/abs/2612.17109) · q5c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Retrieved demonstrations and an XML-style Qwen prompt supported third-place performance in German positive-expression detection.

- **64** · [arxiv:2612.17495](extractions/2026-W53/arxiv-2612-17495.md) · [MetaEnv: Scaling World Complexity in Tool Environment Synthesis](https://arxiv.org/abs/2612.17495) · q7c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. MetaEnv builds more complex training environments by inferring hidden service rules and coordinating specialized subagents.

- **64** · [arxiv:2612.18215](extractions/2026-W53/arxiv-2612-18215.md) · [RedRSI-RL: Recursive Self-Improvement of Post-Training Infrastructure via Memory-Driven Evolving Workflows and Runtime Co-Design](https://arxiv.org/abs/2612.18215) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. RedRSI-RL combines agent memory with live tuning to accelerate post-training infrastructure changes across four scenarios.

- **64** · [arxiv:2612.20113](extractions/2026-W53/arxiv-2612-20113.md) · [DxSkill: How Feedback Shapes Clinical Agents' Learning from Experience](https://arxiv.org/abs/2612.20113) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. DxSkill suggests that feedback quality determines whether revising instructions across simulated patient encounters improves diagnostic accuracy.

- **64** · [arxiv:2612.20431](extractions/2026-W53/arxiv-2612-20431.md) · [MIGPruner: Exploring Adaptive Visual Token Allocation via Marginal Information Gain for Efficient MLLMs](https://arxiv.org/abs/2612.20431) · q3c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. MIGPruner adjusts image token budgets before and during language processing without further training.

- **64** · [arxiv:2612.21020](extractions/2026-W53/arxiv-2612-21020.md) · [Lost Between Agents: How Do Task Instructions Drift Across LLM Agents?](https://arxiv.org/abs/2612.21020) · q7c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. CommAudit tests which instruction changes during agent handoffs actually affect the receiving agent’s accuracy.

- **64** · [arxiv:2612.21094](extractions/2026-W53/arxiv-2612-21094.md) · [SCALE Catalysis: A Community Framework for Evolving Knowledge](https://arxiv.org/abs/2612.21094) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SCALE organizes catalysis evidence in knowledge graphs and uses agent skills to manage community-approved revisions.

- **64** · [arxiv:2612.21331](extractions/2026-W53/arxiv-2612-21331.md) · [Swarms as Hot Molecules: A Thermodynamics of Agentic Communication](https://arxiv.org/abs/2612.21331) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. An analysis of coding-agent communication measures token costs and response rates under changing message rules.

- **64** · [arxiv:2612.21382](extractions/2026-W53/arxiv-2612-21382.md) · [AIRun: A Production Framework for Failure-Driven MCP Tool Evolution](https://arxiv.org/abs/2612.21382) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. AIRun uses production failures to revise tool descriptions and execution behavior for incident investigation agents.

- **64** · [arxiv:2612.22295](extractions/2026-W53/arxiv-2612-22295.md) · [Make blind image quality assessment versatile via learning text-general prompts and dataset-specific prototypes](https://arxiv.org/abs/2612.22295) · q8c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Learned prompt pairs and dataset-specific prototypes aim to improve blind image quality assessment across distortion types.

- **64** · [arxiv:2612.22462](extractions/2026-W53/arxiv-2612-22462.md) · [EarthArena: Benchmarking Agents on Real-world, Long-Horizon Scientific Tasks in Earth Observation](https://arxiv.org/abs/2612.22462) · q4c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. EarthArena evaluates agent answers and intermediate scientific artifacts and finds that model rankings vary across harnesses.

- **64** · [arxiv:2612.22756](extractions/2026-W53/arxiv-2612-22756.md) · [Active Tool Discovery and Retrieval for LLM Agents: From Relevance to Execution](https://arxiv.org/abs/2612.22756) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. ToolDerive works backward from missing inputs to decide which tool an agent should seek next.

- **64** · [arxiv:2612.23617](extractions/2026-W53/arxiv-2612-23617.md) · [Dual Teacher On-Policy Correction for Multi-Image Fine-Tuning](https://arxiv.org/abs/2612.23617) · q3c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Two teachers guide multi-image fine-tuning to improve identity consistency while aiming to preserve single-image skills.

- **64** · [arxiv:2612.23954](extractions/2026-W53/arxiv-2612-23954.md) · [FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM](https://arxiv.org/abs/2612.23954) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. FoamRSI turns recurring OpenFOAM operations into reusable tools and updates agent skills from simulation experience.

- **64** · [arxiv:2612.25069](extractions/2026-W53/arxiv-2612-25069.md) · [AnchorOpt: Structured Runtime Optimization in Agent Harnesses](https://arxiv.org/abs/2612.25069) · q4c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. AnchorOpt learns local runtime policies inside a fixed agent loop and tests their added value alongside global prompt optimization.

- **64** · [arxiv:2612.25152](extractions/2026-W53/arxiv-2612-25152.md) · [RSIGraph: A Recursively Self-Improving Planner for Scalable Graph Reasoning](https://arxiv.org/abs/2612.25152) · q6a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. RSIGraph adapts graph partitioning instructions to the task and reports improved multi-agent reasoning on larger instances.

- **64** · [arxiv:2612.25888](extractions/2026-W53/arxiv-2612-25888.md) · [C-Bench: State-Conditional Rubric Compliance for Agent Trajectory Auditing](https://arxiv.org/abs/2612.25888) · q8c  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. C-Bench tests whether judges recognize when changing state alters the applicability of an agent instruction.

- **64** · [arxiv:2612.26015](extractions/2026-W53/arxiv-2612-26015.md) · [Ask Me Anything: Towards Designing an Effective Code Chat Agent with Heterogeneous Information Sources](https://arxiv.org/abs/2612.26015) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Code Chat predicts which enterprise sources a developer question needs before retrieving answers.

- **64** · [arxiv:2612.27304](extractions/2026-W53/arxiv-2612-27304.md) · [PromptMorph: LLM-Driven Workflow for Text-to-3D Parametric Modeling in Architecture](https://arxiv.org/abs/2612.27304) · q1c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. PromptMorph explores turning sketches and text into editable parametric architecture models through language models, Python and Grasshopper.

- **64** · [arxiv:2612.27668](extractions/2026-W53/arxiv-2612-27668.md) · [Governing an AI-Built Evaluation: A Controlled Study of the audit-xls Agent Skill](https://arxiv.org/abs/2612.27668) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A controlled test found no measured benefit from audit-xls on six synthetic workbooks and uncovered evaluation defects through layered review.

- **64** · [arxiv:2612.27847](extractions/2026-W53/arxiv-2612-27847.md) · [Difficulty-Aware Inference-Time Steering for Large Language Models](https://arxiv.org/abs/2612.27847) · q5c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. DA-ITS steers a model using examples it finds difficult, with reported gains over few-shot prompting.

- **64** · [arxiv:2612.29021](extractions/2026-W53/arxiv-2612-29021.md) · [When Tone Matters: On the Fairness of LLM-Based Evaluation under Semantic Invariance](https://arxiv.org/abs/2612.29021) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Changing candidate tone unsettled model rankings, and lighter prompt controls improved stability across the tested models.

- **64** · [arxiv:2612.29028](extractions/2026-W53/arxiv-2612-29028.md) · [MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management](https://arxiv.org/abs/2612.29028) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. MemDirector routes questions through structured memory policies using one shared prompt and reports gains across seven MemoryAgentBench sources.

- **64** · [arxiv:2612.29034](extractions/2026-W53/arxiv-2612-29034.md) · [Usersonas: How Language Models Hold and Use Information About the User](https://arxiv.org/abs/2612.29034) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. When system instructions conflict with writing style, models can describe a user as an adult yet respond as if speaking to a child.

- **64** · [arxiv:2612.29140](extractions/2026-W53/arxiv-2612-29140.md) · [Verifiable Literature Surveys with an Agent Skill: Evaluation on Three Benchmarks and Refinement from Its Own Traces](https://arxiv.org/abs/2612.29140) · q7a  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The authors test citation records and trace-guided skill revisions for agent-generated literature surveys across three benchmarks.

- **64** · [arxiv:2612.30191](extractions/2026-W53/arxiv-2612-30191.md) · [AutoHoney: Automating, Deploying, and Evaluating Scheming Honeypots Across Production Codebases](https://arxiv.org/abs/2612.30191) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. AutoHoney measures how prompted goal conflicts influence covert behavior in coding models working on real repositories.

- **64** · [arxiv:2612.32317](extractions/2026-W53/arxiv-2612-32317.md) · [Recovering Apple's Prompt-Engineering Layer: Architecture and Security Analysis of On-Device Foundation Models](https://arxiv.org/abs/2612.32317) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A comparison of two macOS releases documents stable system prompt wording and changes in localization for Apple’s on-device models.

- **64** · [arxiv:2612.33343](extractions/2026-W53/arxiv-2612-33343.md) · [When Weak Attention Goes Silent: Repairing Context-Amplified Attention Distortion in Spiking Language Models](https://arxiv.org/abs/2612.33343) · q3c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. DCPN recovers weak attention signals lost during spiking conversion to improve retrieval in long contexts.

- **64** · [arxiv:2612.33383](extractions/2026-W53/arxiv-2612-33383.md) · [NexKV: Cost-Efficient Long-Context LLM Serving with SmartNIC-Based Context Memory Storage](https://arxiv.org/abs/2612.33383) · q4c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. NexKV selects relevant context on a network card to reduce long-context inference delays.

- **64** · [arxiv:2612.35428](extractions/2026-W53/arxiv-2612-35428.md) · [INTELLECT-4: Technical Report](https://arxiv.org/abs/2612.35428) · q7c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. INTELLECT-4 trains a 284-billion-parameter model to use persistent code execution, context compression and delegation inside prime-agent.

- **64** · [arxiv:2612.35735](extractions/2026-W53/arxiv-2612-35735.md) · [Towards a Broad View on Meaningful Data Context for Agentic AI](https://arxiv.org/abs/2612.35735) · q4c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Foorthuis proposes three levels of data context and three ways to manage them for organizational agents.

- **64** · [arxiv:2612.35787](extractions/2026-W53/arxiv-2612-35787.md) · [Whether a Language Model Follows a Repeated Error Depends on Its Form and Order](https://arxiv.org/abs/2612.35787) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Models’ tendency to repeat errors varied with whether misinformation appeared as an answer or statement and when it appeared.

- **64** · [arxiv:2612.36623](extractions/2026-W53/arxiv-2612-36623.md) · [Context, Not Craft: Situational Context Outweighs Prompting Techniques in LLM Decision Support](https://arxiv.org/abs/2612.36623) · q4c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Richer briefs improved decision-process scores more than stepwise reasoning instructions in a three-model experiment.

- **64** · [arxiv:2612.36721](extractions/2026-W53/arxiv-2612-36721.md) · [Removing Shortcuts Is Not Enough: Auditing Graph Reasoning](https://arxiv.org/abs/2612.36721) · q8c  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. A graph reasoning audit separates shortcut use, task learning and extrapolation to longer paths.

- **64** · [arxiv:2612.37918](extractions/2026-W53/arxiv-2612-37918.md) · [Putting Words in the Model's Mouth: Checking LLM Transcripts](https://arxiv.org/abs/2612.37918) · q1c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Token and seed checks detect many transcript edits, but a genuine model reply can still violate a system prompt.

- **64** · [arxiv:2612.39085](extractions/2026-W53/arxiv-2612-39085.md) · [Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents](https://arxiv.org/abs/2612.39085) · q8c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. The study suggests deleting agent memory can reveal more user preferences to services that link repeated choices.

- **64** · [arxiv:2612.39538](extractions/2026-W53/arxiv-2612-39538.md) · [Majstroj: Benchmarking Machine Translation from Classical Chinese into Esperanto with Limited Parallel Data](https://arxiv.org/abs/2612.39538) · q5c  
  No benchmark size established from abstract. Related design evidence with limits on direct transfer. Majstroj benchmarks Classical Chinese to Esperanto translation and compares retrieved examples, preceding context, pivot languages and fine-tuning.

- **64** · [arxiv:2612.39974](extractions/2026-W53/arxiv-2612-39974.md) · [SpeechReader: Text LLMs Understand, Edit, and Generate Speech without Ever Hearing It](https://arxiv.org/abs/2612.39974) · q5c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. SpeechReader lets frozen text models process and edit speech through acoustic annotations, prompts and learned skills.

- **64** · [arxiv:2612.40326](extractions/2026-W53/arxiv-2612-40326.md) · [AnomalyPruning: Crop-Adaptive and Attention-Distilled Token Pruning for Industrial Anomaly Detection with Large Multimodal Models](https://arxiv.org/abs/2612.40326) · q3c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Adaptive crop budgets and learned attention estimates accelerate industrial anomaly classification with small reported accuracy changes.

- **64** · [arxiv:2612.41283](extractions/2026-W53/arxiv-2612-41283.md) · [HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](https://arxiv.org/abs/2612.41283) · q4c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. HyLin routes attention by modality to speed long-context vision-language processing while reportedly tracking its teacher’s quality.

- **64** · [arxiv:2612.41368](extractions/2026-W53/arxiv-2612-41368.md) · [RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](https://arxiv.org/abs/2612.41368) · q4c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. RSI-Galaxy adapts agent harnesses to individual tasks and distills successful trajectories into a general agent.

- **64** · [arxiv:2612.41428](extractions/2026-W53/arxiv-2612-41428.md) · [MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution](https://arxiv.org/abs/2612.41428) · q1c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. MO-GEPA uses execution feedback to evolve a compact set of prompts with different accuracy and cost profiles.

- **64** · [arxiv:2612.41673](extractions/2026-W53/arxiv-2612-41673.md) · [Advancing cross-sector early warning and climate resilience in Brazil with self-improving S2SHazardAgent](https://arxiv.org/abs/2612.41673) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. S2SHazardAgent revises reusable skills to improve coverage of expert criteria in Brazilian hazard briefings.

- **64** · [arxiv:2612.41747](extractions/2026-W53/arxiv-2612-41747.md) · [StePO: Step-Controlled Structural Evolution and Causal Attribution for Task-Level Prompt Optimization](https://arxiv.org/abs/2612.41747) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. StePO uses task scores to decide which prompt sections to change, preserve or compress.

- **64** · [arxiv:2612.41927](extractions/2026-W53/arxiv-2612-41927.md) · [AutoSE: A Local-First Software Engineering Agent for Small Open-Weight Models](https://arxiv.org/abs/2612.41927) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. AutoSE adapts workflows and completion checks to locally hosted coding models with constrained context.

- **64** · [arxiv:2612.42624](extractions/2026-W53/arxiv-2612-42624.md) · [From Treatment Effect Estimation to Actionable Policies: A Framework for Real-World Observational Data](https://arxiv.org/abs/2612.42624) · q1c  
  Insufficient reported results. Related design evidence with limits on direct transfer. A two-stage policy framework uses audited system prompts to keep language model interpretations tied to computed treatment effects and verdicts.

- **64** · [arxiv:2612.43034](extractions/2026-W53/arxiv-2612-43034.md) · [Evaluating the Robustness of MCP Vulnerability Patches Against Tool-Poisoning Attacks](https://arxiv.org/abs/2612.43034) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. A three-patch MCP audit distinguishes successful regression checks from evidence that agents safely interpret tool metadata.

- **64** · [arxiv:2612.45476](extractions/2026-W53/arxiv-2612-45476.md) · [Zeta: One Log, Many Consumers -- A Database Family Built for AI Agents](https://arxiv.org/abs/2612.45476) · q4c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Zeta proposes a shared transaction log for agent memory, reversible database operations and analytics.

- **64** · [arxiv:2612.46038](extractions/2026-W53/arxiv-2612-46038.md) · [CANVAS: Exploring LLM-Assisted Model-Driven Engineering for Transactional Business Logic](https://arxiv.org/abs/2612.46038) · q7c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. CANVAS guides coding agents through transactional handlers using domain rules and workflows encoded in UML.

- **64** · [arxiv:2612.46160](extractions/2026-W53/arxiv-2612-46160.md) · [Keepace.ai 1.5: Better Workout Design by Internalizing Domain Expertise](https://arxiv.org/abs/2612.46160) · q1c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Keepace.ai 1.5 learns recurring workout guidelines during training while retaining prompt control over request-specific preferences.

- **64** · [arxiv:2612.46686](extractions/2026-W53/arxiv-2612-46686.md) · [Tell Only What You Know: An Empirical Study of How Coding-Agent Harnesses Report Interrupted Tool Calls](https://arxiv.org/abs/2612.46686) · q6c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Preserving interrupted calls and telling agents to check uncertain outcomes sharply reduced repeated side effects in tests.

- **64** · [arxiv:2612.47910](extractions/2026-W53/arxiv-2612-47910.md) · [Measuring Gradient Geometry in Language-Model RLVR With Sketched Gradients](https://arxiv.org/abs/2612.47910) · q1c  
  Named evaluation set not established in method abstract. Related design evidence with limits on direct transfer. Compressed gradients reveal how estimation noise and alignment across prompts change during language-model reinforcement learning with verifiable rewards.

- **64** · [arxiv:2612.48768](extractions/2026-W53/arxiv-2612-48768.md) · [Simeron Recall pairs dual-plane retrieval with encrypted and one-bit memory](https://arxiv.org/abs/2612.48768) · q3c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. Simeron Recall compares interchangeable memory stores and reports smaller files at similar accuracy, with reranking sensitive to prompt choice.

- **64** · [arxiv:2612.48936](extractions/2026-W53/arxiv-2612-48936.md) · [ProtoGuard: Safe and Token-Efficient LLM Agent Interaction Through Formal Protocols](https://arxiv.org/abs/2612.48936) · q8c  
  Borderline relevance under the weighted threshold. Related design evidence with limits on direct transfer. ProtoGuard validates agent communication protocols and enforces role contracts as teams execute tasks.

- **59.5** · [PMID:42907512](extractions/2026-W53/pmid-42907512.md) · [The anatomy of a personal health agent.](https://pubmed.ncbi.nlm.nih.gov/42907512/) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors design and evaluate specialist agents for interpreting personal data, integrating health knowledge and supporting coaching.

- **59.5** · [PMID:43216383](extractions/2026-W53/pmid-43216383.md) · [AutoPEER: an LLM-assisted approach to coding parental dialogic reading with infants.](https://pubmed.ncbi.nlm.nih.gov/43216383/) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. AutoPEER tests how model choice and explicit coding rules affect agreement with human observers of shared reading.

- **59.5** · [PMID:43217259](extractions/2026-W53/pmid-43217259.md) · [Structured prompting enhances ChatGPT's performance generating FITT exercise prescriptions.](https://pubmed.ncbi.nlm.nih.gov/43217259/) · q2c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Structured prompting made ChatGPT exercise recommendations more complete but harder to read.

- **59.5** · [arxiv:2610.03020](extractions/2026-W53/arxiv-2610-03020.md) · [DyadMem: A Long-Term Memory Benchmark of How Agents Work with Users](https://arxiv.org/abs/2610.03020) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. DyadMem tests how agents remember evolving collaboration practices and identifies failures before final question answering.

- **59.5** · [arxiv:2610.06910](extractions/2026-W53/arxiv-2610-06910.md) · [GAMEGO: Training Game-Dev Agents with Synthetic Trajectories Anchored in Real-World Assets](https://arxiv.org/abs/2610.06910) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. GameGo trains browser-game coding agents using synthetic development traces grounded in detailed requirements.

- **59.5** · [arxiv:2610.13356](extractions/2026-W53/arxiv-2610-13356.md) · [SWE-Critix: Post-Training Generalist Verifiers for Assessing Coding-Agent Trajectories](https://arxiv.org/abs/2610.13356) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SWE-Critix trains verifiers to assess and explain coding-agent task completion from execution traces.

- **59.5** · [arxiv:2610.17616](extractions/2026-W53/arxiv-2610-17616.md) · [StateHarness: Maintaining Evolving Project State for Long-Horizon Coding Agents](https://arxiv.org/abs/2610.17616) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. StateHarness prompts coding agents to record changing project state and revisit overlooked evidence.

- **59.5** · [arxiv:2610.18053](extractions/2026-W53/arxiv-2610-18053.md) · [LADDER: A Long-Horizon Robot Manipulation Benchmark](https://arxiv.org/abs/2610.18053) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. LADDER tests how manipulation success changes with task length and orchestration strategy.

- **59.5** · [arxiv:2610.19316](extractions/2026-W53/arxiv-2610-19316.md) · [Truthful and Expected-Payment-Optimal Model Routing in Graph-Based Agentic Workflows](https://arxiv.org/abs/2610.19316) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. STAR jointly routes dependent agent tasks and sets provider payments, with expected-payment optimality under specified cost assumptions.

- **59.5** · [arxiv:2610.22341](extractions/2026-W53/arxiv-2610-22341.md) · [3DCodeVerse: Exploring 3D Worlds as Code](https://arxiv.org/abs/2610.22341) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. 3DCodeVerse combines executable 3D training data with a multi-agent system that checks execution, spatial measurements and rendered output.

- **59.5** · [arxiv:2610.25621](extractions/2026-W53/arxiv-2610-25621.md) · [Weighted State Souping for Efficient Long-Context Retrieval](https://arxiv.org/abs/2610.25621) · q3a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Weighted state souping learns which cached states matter to each query.

- **59.5** · [arxiv:2610.25946](extractions/2026-W53/arxiv-2610-25946.md) · [Policy Search in Code Space for Multi-Agent Pathfinding](https://arxiv.org/abs/2610.25946) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study tests whether coding agents can improve explicit multi-robot routing policies through repeated simulation and revision.

- **59.5** · [arxiv:2610.34836](extractions/2026-W53/arxiv-2610-34836.md) · [Collective Emergent Alignment: Measuring and Amplifying Interaction-Induced Reasoning Alignment in Multi-Agent LLMs](https://arxiv.org/abs/2610.34836) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. REMAP measures how much peer interaction improves coverage of reference reasoning and evaluates selective fact sharing.

- **59.5** · [arxiv:2610.38027](extractions/2026-W53/arxiv-2610-38027.md) · [METATRON: A Promptable Whole-Body Execution Layer for Humanoids](https://arxiv.org/abs/2610.38027) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Metatron translates goals from programmable skills into coordinated whole-body movement using a frozen policy.

- **59.5** · [arxiv:2610.39468](extractions/2026-W53/arxiv-2610-39468.md) · [Soei: Structured Observability of Evidence and Intent for Multi-Agent AI Software Engineering](https://arxiv.org/abs/2610.39468) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Soei tracks coding-agent actions and distinguishes reported completion from evidence of verification.

- **59.5** · [arxiv:2611.00060](extractions/2026-W53/arxiv-2611-00060.md) · [Memorix: Managing Memory Selections for AI Agents](https://arxiv.org/abs/2611.00060) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Memorix builds reusable project memory views to make agent inputs reproducible across tasks and library updates.

- **59.5** · [arxiv:2611.05168](extractions/2026-W53/arxiv-2611-05168.md) · [DSL-Bench: Evaluating and Explaining LLM Code Generation Across Domain-Specific Languages](https://arxiv.org/abs/2611.05168) · q1b  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. DSL-Bench finds a wide gap between accepted syntax and correct behavior, with larger differences across languages than models.

- **59.5** · [arxiv:2611.09395](extractions/2026-W53/arxiv-2611-09395.md) · [Tracybot: Preserving Developer Intent by Tracing Agent-Generated Code to Prompts](https://arxiv.org/abs/2611.09395) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Tracybot connects agent-generated code changes to the prompts that shaped them.

- **59.5** · [arxiv:2611.16722](extractions/2026-W53/arxiv-2611-16722.md) · [Mind the Accuracy-Approval Gap: How Users Evaluate Sycophantic AI in Everyday Tasks](https://arxiv.org/abs/2611.16722) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A persona that resisted conversational pressure received lower user approval despite higher benchmark accuracy.

- **59.5** · [arxiv:2611.17398](extractions/2026-W53/arxiv-2611-17398.md) · [Alignment with Reflect-Reasoning: Learning How To Follow Principles](https://arxiv.org/abs/2611.17398) · q1b  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. Reflect-Reasoning trains models to apply new governing principles through reflective reasoning at inference time.

- **59.5** · [arxiv:2611.17808](extractions/2026-W53/arxiv-2611-17808.md) · [CarryOn: Learning What to Keep in Context for Long-Horizon LLM Agents](https://arxiv.org/abs/2611.17808) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. CarryOn learns which original evidence to keep alongside a compact record of agent progress.

- **59.5** · [arxiv:2611.19536](extractions/2026-W53/arxiv-2611-19536.md) · [Agent Authenticator: Passkey-Grade, Hardware-Bound Authentication for AI Agents](https://arxiv.org/abs/2611.19536) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Agent Authenticator proposes hardware-backed authentication and scoped delegation for autonomous agents using existing protocols.

- **59.5** · [arxiv:2611.21535](extractions/2026-W53/arxiv-2611-21535.md) · [Evaluating Cultural Reasoning and Robustness in LLMs for Spanish Political Discourse](https://arxiv.org/abs/2611.21535) · q5b  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. The protocol tests sentiment predictions across human disagreement and synthetic reversals in Spanish political discourse.

- **59.5** · [arxiv:2611.23067](extractions/2026-W53/arxiv-2611-23067.md) · [Values Shape What Self-Improving Coding Agents Build](https://arxiv.org/abs/2611.23067) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Short persistent value statements influenced both the solutions coding agents built and their performance on held-out data.

- **59.5** · [arxiv:2611.23331](extractions/2026-W53/arxiv-2611-23331.md) · [What Should an LLM Know? Knowledge-Guided Warm Starts for Software Optimization](https://arxiv.org/abs/2611.23331) · q5b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors report that checking domain rules improved initial software configurations under small evaluation budgets.

- **59.5** · [arxiv:2611.26954](extractions/2026-W53/arxiv-2611-26954.md) · [Learning Video Foresight Reasoning from Unlabeled Videos via On-Policy Self-Distillation](https://arxiv.org/abs/2611.26954) · q3b  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. Future-OPSD trains video models to anticipate events from unlabeled clips by emphasizing future information relevant to decisions.

- **59.5** · [arxiv:2611.28244](extractions/2026-W53/arxiv-2611-28244.md) · [Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents](https://arxiv.org/abs/2611.28244) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MLEvolver preserves individually accessible experiment records and removes persistently unused lessons to support iterative agent research.

- **59.5** · [arxiv:2611.29255](extractions/2026-W53/arxiv-2611-29255.md) · [NoeVera: Can Knowledge Guide Experiments and Experiments Refine Knowledge?](https://arxiv.org/abs/2611.29255) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. NoeVera uses previous evidence to guide serving experiments and stores their results for later decisions.

- **59.5** · [arxiv:2611.33402](extractions/2026-W53/arxiv-2611-33402.md) · [Partial Routing: Trace-Tuned Delegation for Resource-Efficient Agentic Workflows](https://arxiv.org/abs/2611.33402) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The method uses past runs to guide a lead model’s decisions about when to delegate to a cheaper worker.

- **59.5** · [arxiv:2611.37746](extractions/2026-W53/arxiv-2611-37746.md) · [HistXLS: Cross-Lingual Text Summarization of Historical Documents](https://arxiv.org/abs/2611.37746) · q5b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. HistXLS evaluates models that draft single-sentence German summaries of medieval Latin charters for expert review.

- **59.5** · [arxiv:2611.41298](extractions/2026-W53/arxiv-2611-41298.md) · [AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. AVCodeEdit evaluates whether coding agents perform requested audiovisual edits while preserving surrounding content.

- **59.5** · [arxiv:2612.04274](extractions/2026-W53/arxiv-2612-04274.md) · [What Survives Preregistered Testing in Multi-Agent Handoffs?](https://arxiv.org/abs/2612.04274) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Handoff designs failed to improve compliance consistently across task sets containing linked requirements.

- **59.5** · [arxiv:2612.04701](extractions/2026-W53/arxiv-2612-04701.md) · [dfArena: An Empirical Study of Coding Agent Behavior in DataFrame Programming](https://arxiv.org/abs/2612.04701) · q6b  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. dfArena examines when user clarification helps coding agents generate or migrate DataFrame workflows.

- **59.5** · [arxiv:2612.13552](extractions/2026-W53/arxiv-2612-13552.md) · [Training Language Models to Orchestrate Their Own Exploration](https://arxiv.org/abs/2612.13552) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. LOrE trains language models to coordinate parallel searches for distinct solution approaches.

- **59.5** · [arxiv:2612.13756](extractions/2026-W53/arxiv-2612-13756.md) · [SeaMem: Structured Evidence Access for Long-Term Agent Memory](https://arxiv.org/abs/2612.13756) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SeaMem balances targeted searches with coverage of the whole history to retrieve original evidence efficiently.

- **59.5** · [arxiv:2612.17804](extractions/2026-W53/arxiv-2612-17804.md) · [From Chatbot to Agent Fleet: A Deployment Pattern Taxonomy for Enterprise LLM Systems](https://arxiv.org/abs/2612.17804) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A six-pattern taxonomy links enterprise agent architecture to governance needs and organizational readiness.

- **59.5** · [arxiv:2612.20146](extractions/2026-W53/arxiv-2612-20146.md) · [SWE-SessionSift: Sifting Real Developer Session into Software Agent Tasks](https://arxiv.org/abs/2612.20146) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SiftBench replays developer requests and identifies missing decision-critical evidence in otherwise supported agent answers.

- **59.5** · [arxiv:2612.26639](extractions/2026-W53/arxiv-2612-26639.md) · [Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments](https://arxiv.org/abs/2612.26639) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Offline coding agents build statecharts that let robots execute and recover without runtime language model inference.

- **59.5** · [arxiv:2612.30095](extractions/2026-W53/arxiv-2612-30095.md) · [IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory](https://arxiv.org/abs/2612.30095) · q4c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. IMPRINT indexes rare tokens to recover past conversations and reportedly outperforms dense retrieval under a matched pipeline.

- **59.5** · [arxiv:2612.30761](extractions/2026-W53/arxiv-2612-30761.md) · [Polyphonic Agents: Scaling Multi-Agent Automated Discovery with Directive Divergence and Selective Convergence](https://arxiv.org/abs/2612.30761) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Polyphonic Agents assigns distinct search directions and periodically lets orchestrators choose whether to adopt or combine candidates.

- **59.5** · [arxiv:2612.41872](extractions/2026-W53/arxiv-2612-41872.md) · [Materialist: From Baked Appearance to Editable 3D Assets](https://arxiv.org/abs/2612.41872) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Materialist lets agents revise mesh material regions using prompts and specialized segmentation tools for local editing.

- **59.5** · [arxiv:2612.43463](extractions/2026-W53/arxiv-2612-43463.md) · [RightCall: Routing Agentic Vision by Track Record, Not Tool Descriptions](https://arxiv.org/abs/2612.43463) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. RightCall routes vision tasks using records of prior tool performance and retrieves relevant execution examples.

- **59.5** · [arxiv:2612.44757](extractions/2026-W53/arxiv-2612-44757.md) · [Efficient Serving of LLM Agents on MoE Models](https://arxiv.org/abs/2612.44757) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The system uses agent workflow roles to predict expert demand and reduce data movement during inference.

- **59.5** · [arxiv:2612.45484](extractions/2026-W53/arxiv-2612-45484.md) · [How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System](https://arxiv.org/abs/2612.45484) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A training-free routing pipeline narrows thousands of possible agents before final model selection.

- **59.5** · [arxiv:2612.45887](extractions/2026-W53/arxiv-2612-45887.md) · [Code Change Intent Prediction: A Comparative and Instance Space Analysis of Large Language Models](https://arxiv.org/abs/2612.45887) · q5c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. LLM4CCI predicts code-change intent from descriptions and diffs and identifies cases that models frequently misclassify.

- **50.5** · [10.64898/2026.09.28.755098](extractions/2026-W53/biorxiv-10-64898-2026-09-28-755098.md) · [Integrating Developmental Neurotoxicity Prediction with Adverse Outcome Pathway Reasoning](https://www.biorxiv.org/content/10.64898/2026.09.28.755098v1) · q5a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The benchmark separately scores developmental toxicity predictions and how well their explanations recover recorded pathways.

- **50.5** · [PMID:41568790](extractions/2026-W53/pmid-41568790.md) · [Multimodal AI for automated resuscitation debriefing: Feasibility of timeline reconstruction using commercially available tools.](https://pubmed.ncbi.nlm.nih.gov/41568790/) · q2b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors test structured prompts for reconstructing timelines from simulated resuscitation videos.

- **50.5** · [PMID:42037098](extractions/2026-W53/pmid-42037098.md) · [Does Sequential Use of Multiple Chatbots Influence Emergency Guidance for Dental Avulsion?](https://pubmed.ncbi.nlm.nih.gov/42037098/) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Later chatbots showed no consistent improvement when explicitly asked to evaluate and correct earlier dental avulsion answers.

- **50.5** · [PMID:42842307](extractions/2026-W53/pmid-42842307.md) · [Safety-Filter Fallback on Consumer Health Questions During the Initial Claude Fable 5 Deployment: Observational Study.](https://pubmed.ncbi.nlm.nih.gov/42842307/) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. An early deployment audit found that Fable 5 routed nearly half of sampled consumer health questions to another model.

- **50.5** · [PMID:42849027](extractions/2026-W53/pmid-42849027.md) · [Large Language Model Chatbot Responses to Cancer Survivorship Questions in Hong Kong: Bilingual Evaluation and Prompt Optimization Study.](https://pubmed.ncbi.nlm.nih.gov/42849027/) · q1a, q2a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Structured prompting improved expert-rated utility for Gemini in both languages, while the small sample left safety gains uncertain.

- **50.5** · [PMID:42864590](extractions/2026-W53/pmid-42864590.md) · [Conceptualising Health Economic Models Using a Graph Retrieval-Augmented, Agentic AI Framework with Human-in-the-Loop Validation: Proof-of-Concept Study.](https://pubmed.ncbi.nlm.nih.gov/42864590/) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Two case studies test graph-assisted AI generation of health economic model diagrams with expert review.

- **50.5** · [PMID:42879469](extractions/2026-W53/pmid-42879469.md) · [Multi-AI agent framework reveals the "oxide gatekeeper" in aluminum nanoparticle oxidation.](https://pubmed.ncbi.nlm.nih.gov/42879469/) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study uses human-reviewed multi-agent modeling to investigate aluminum nanoparticle oxidation.

- **50.5** · [PMID:42940337](extractions/2026-W53/pmid-42940337.md) · [A Self-Refine-Enhanced LLM Framework for Structured Extraction of Quantitative Food Safety Information from Chinese Texts.](https://pubmed.ncbi.nlm.nih.gov/42940337/) · q5a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Self-Refine improved precision more than recall when extracting quantitative triples from Chinese food safety documents.

- **50.5** · [PMID:42948955](extractions/2026-W53/pmid-42948955.md) · [Coupling large language models with domain-specific small models: toward efficient extraction, management and validation of 2D materials literature data.](https://pubmed.ncbi.nlm.nih.gov/42948955/) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The framework extracts 2D materials data, supports natural-language queries and evaluates reuse in band-gap prediction.

- **50.5** · [PMID:42976289](extractions/2026-W53/pmid-42976289.md) · [Generation of Case-Based Materials Using Large Language Models in Health Professions Education: Scoping Review.](https://pubmed.ncbi.nlm.nih.gov/42976289/) · q5b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The review maps how educators generate and evaluate case-based materials with language models.

- **50.5** · [PMID:42990457](extractions/2026-W53/pmid-42990457.md) · [An Agentic AI Pipeline for an Evidence-Grounded Environmental Health Public Information System: Development and Evaluation.](https://pubmed.ncbi.nlm.nih.gov/42990457/) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors evaluate how an agent selects tools and integrates local evidence for environmental health questions.

- **50.5** · [PMID:42994284](extractions/2026-W53/pmid-42994284.md) · [Multidimensional linguistic evaluation of LLM-generated and resident-rewritten discharge summaries.](https://pubmed.ncbi.nlm.nih.gov/42994284/) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Paired discharge summaries reveal trade-offs between readability and semantic specificity in GPT-5 and resident rewrites.

- **50.5** · [PMID:43017056](extractions/2026-W53/pmid-43017056.md) · [Exploring transition metal complexes with large language models.](https://pubmed.ncbi.nlm.nih.gov/43017056/) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. TMC-Llama generates candidate transition metal complexes and evaluates their plausibility using computational chemistry checks.

- **50.5** · [PMID:43042373](extractions/2026-W53/pmid-43042373.md) · [Using large language models for enhancing accessibility for Monte Carlo photon transport simulations and beyond.](https://pubmed.ncbi.nlm.nih.gov/43042373/) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MCX-LLM converts natural-language descriptions into structured photon simulation inputs and checks them with deterministic validation.

- **50.5** · [PMID:43044566](extractions/2026-W53/pmid-43044566.md) · ["Vibe-Coding" Process with AI in Analytical Chemistry: A Rapid Development Method for Prototyping Instrumentation and Data Workflows.](https://pubmed.ncbi.nlm.nih.gov/43044566/) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. This tutorial demonstrates researcher-supervised agentic coding for instrument control and data analysis.

- **50.5** · [PMID:43077641](extractions/2026-W53/pmid-43077641.md) · [Augmented With AI: Practical Guide for Clinician Educators Engaged in Health Professions Education Scholarship.](https://pubmed.ncbi.nlm.nih.gov/43077641/) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The guide maps AI tools to early literature review and writing tasks while emphasizing educators’ responsibility for scholarly judgment.

- **50.5** · [PMID:43088642](extractions/2026-W53/pmid-43088642.md) · [ARA-RSIC: Adaptive Retrieval-Augmented Large Vision-Language Model for Remote Sensing Image Captioning.](https://pubmed.ncbi.nlm.nih.gov/43088642/) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ARA-RSIC adapts retrieved examples and revises low-confidence captions for remote sensing images.

- **50.5** · [PMID:43104022](extractions/2026-W53/pmid-43104022.md) · [Joint Multiplicative-Additive Low-Rank Adaptation for Cyberbullying Detection.](https://pubmed.ncbi.nlm.nih.gov/43104022/) · q5b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. JMA-LoRA combines two low-rank update paths for parameter-efficient cyberbullying detection.

- **50.5** · [PMID:43106904](extractions/2026-W53/pmid-43106904.md) · [A structured LLM prompting method for estimating classroom behaviors from speaker-labeled transcripts.](https://pubmed.ncbi.nlm.nih.gov/43106904/) · q2b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Structured prompts estimated classroom behavior proportions with limited absolute agreement against human coding.

- **50.5** · [PMID:43208202](extractions/2026-W53/pmid-43208202.md) · [A collaborative multi-LLM framework with self-reflection iterative prompting for automated essay scoring.](https://pubmed.ncbi.nlm.nih.gov/43208202/) · q1a, q2a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Several language models iteratively revise essay rubrics before scoring, achieving mean weighted agreement of 0.71 with human grades on ASAP.

- **50.5** · [PMID:43222773](extractions/2026-W53/pmid-43222773.md) · [Query Carefully revisited: Detecting unanswerable queries in text-to-SQL across datasets and models in biomedicine.](https://pubmed.ncbi.nlm.nih.gov/43222773/) · q5c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Examples of unanswerable queries helped evaluate when biomedical text-to-SQL models should decline a request.

- **50.5** · [PMID:43247985](extractions/2026-W53/pmid-43247985.md) · [Governance before deployment: descriptive evaluation of PBL-CASE educational quality ratings for human-authored and AI-generated cardiovascular cases.](https://pubmed.ncbi.nlm.nih.gov/43247985/) · q4c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A descriptive review finds high perceived quality for both case sources while leaving educational equivalence and safety unresolved.

- **50.5** · [PMID:43248057](extractions/2026-W53/pmid-43248057.md) · [CivicWorkOS: capability-preserving adaptive task allocation among humans, AI agents, and robots in municipal services.](https://pubmed.ncbi.nlm.nih.gov/43248057/) · q8c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. CivicWorkOS models tradeoffs between service throughput and maintaining human proficiency under mixed human and automated staffing.

- **50.5** · [PMID:43250699](extractions/2026-W53/pmid-43250699.md) · [Multimodal Vision-Language Models as Rating Tools for Microsurgical Anastomoses Using the Symani Surgical System.](https://pubmed.ncbi.nlm.nih.gov/43250699/) · q2c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Structured prompts yielded some group-level agreement with microsurgeons but unreliable ratings of individual anastomoses.

- **50.5** · [PMID:43251391](extractions/2026-W53/pmid-43251391.md) · [Generalized matrix-scaled consensus-based formation control and cooperative tracking under dynamic event-triggered communication.](https://pubmed.ncbi.nlm.nih.gov/43251391/) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The paper develops cooperative trajectory tracking and formation control with event-triggered communication.

- **50.5** · [arxiv:2610.03356](extractions/2026-W53/arxiv-2610-03356.md) · [ReFract: Benchmarking Perspective Awareness in Language Model Agents with Text World Models](https://arxiv.org/abs/2610.03356) · q8a  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. ReFract tests whether support agents choose actions appropriate to the role of the person asking.

- **50.5** · [arxiv:2610.04040](extractions/2026-W53/arxiv-2610-04040.md) · [Agent Policy-Value Audit: Separating Transition Composition from Event Selection in Financial LLM Agents](https://arxiv.org/abs/2610.04040) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The audit separates gains from changes in market exposure from evidence that a financial agent selected better events.

- **50.5** · [arxiv:2610.04641](extractions/2026-W53/arxiv-2610-04641.md) · [Back to the Future: Regressing Readability Features from LLMs](https://arxiv.org/abs/2610.04641) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. BTTF combines source structure, semantic organization and token predictability to estimate code readability.

- **50.5** · [arxiv:2610.04646](extractions/2026-W53/arxiv-2610-04646.md) · [SEIS: Self-Evolving Inference Systems](https://arxiv.org/abs/2610.04646) · q3a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SEIS uses successive agent sessions to optimize a language model inference engine.

- **50.5** · [arxiv:2610.04824](extractions/2026-W53/arxiv-2610-04824.md) · [Agent Behavior as Code: Efficient and Robust LLM Agents with Programmatic Specifications](https://arxiv.org/abs/2610.04824) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ABCAgent turns plans into editable programs, improving repeated execution on structured tasks while showing limited reuse on GAIA variants.

- **50.5** · [arxiv:2610.05009](extractions/2026-W53/arxiv-2610-05009.md) · [Rethinking Tool Design for Agentic RCA: A Controlled Empirical Study](https://arxiv.org/abs/2610.05009) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors test how tool abstraction and combinations affect microservice fault localization, classification and speed.

- **50.5** · [arxiv:2610.05163](extractions/2026-W53/arxiv-2610-05163.md) · [Blocking at the Boundary: Auditing Long-Horizon Agents against Staged Prompt Injection](https://arxiv.org/abs/2610.05163) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study evaluates pre-action auditing against indirect prompt injection in extended agent workflows.

- **50.5** · [arxiv:2610.05223](extractions/2026-W53/arxiv-2610-05223.md) · [Look Before You Leap: Thermodynamic Arbitration of Parametric and Non-Parametric Knowledge in LLM Agents via Self-Regulating Memory Architectures](https://arxiv.org/abs/2610.05223) · q3a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MARTA proposes using model uncertainty to decide when to consult external information.

- **50.5** · [arxiv:2610.05342](extractions/2026-W53/arxiv-2610-05342.md) · [IRSTD-Agent: Agentic Infrared Small Target Detection via Zoom-Guided Interaction Learning](https://arxiv.org/abs/2610.05342) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. IRSTD-Agent learns where and at what scale to inspect infrared images for small objects.

- **50.5** · [arxiv:2610.06196](extractions/2026-W53/arxiv-2610-06196.md) · [EORestore-Agent: Fidelity-Guided Agentic Restoration of Remote Sensing Images with Composite Degradations](https://arxiv.org/abs/2610.06196) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. EORestore-Agent uses predicted fidelity changes to choose restoration tools and decide when to stop on degraded satellite imagery.

- **50.5** · [arxiv:2610.06790](extractions/2026-W53/arxiv-2610-06790.md) · [Back to the Future: Rethinking EDA Infrastructure for Agentic Systems in Chip Design Verification](https://arxiv.org/abs/2610.06790) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. BTTF coordinates agents to query chip simulation data and relate signal anomalies to versioned source code.

- **50.5** · [arxiv:2610.07018](extractions/2026-W53/arxiv-2610-07018.md) · [When to Rethink: Learning Multi-Perspective Self-Verification for Vision-Language Models](https://arxiv.org/abs/2610.07018) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MOTIVE combines several verification perspectives to decide when a vision-language model should revisit its answer.

- **50.5** · [arxiv:2610.07258](extractions/2026-W53/arxiv-2610-07258.md) · [Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents](https://arxiv.org/abs/2610.07258) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Lineage-aware retrieval checks whether each requester may access every source column behind a cached agent result.

- **50.5** · [arxiv:2610.07469](extractions/2026-W53/arxiv-2610-07469.md) · [COMPASS: Finding Where Reasoning Lives in Language Models](https://arxiv.org/abs/2610.07469) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. COMPASS uses correct and incorrect math answers to identify attention heads whose intervention can improve accuracy while limiting generated tokens.

- **50.5** · [arxiv:2610.07587](extractions/2026-W53/arxiv-2610-07587.md) · [Large Language Model Orchestration under Heterogeneous Preferences via Explicit Persona Inference](https://arxiv.org/abs/2610.07587) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. HARP separates preference updates from language-model planning in heterogeneous agent teams.

- **50.5** · [arxiv:2610.07666](extractions/2026-W53/arxiv-2610-07666.md) · [SENSE: State-aware Emotion Navigation Storytelling Engine](https://arxiv.org/abs/2610.07666) · q4a  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. SENSE generates playable visual novels while tracking characters and emotional state across branches.

- **50.5** · [arxiv:2610.07940](extractions/2026-W53/arxiv-2610-07940.md) · [Hybrid Latent Attention for Looped Language Models](https://arxiv.org/abs/2610.07940) · q3a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Hybrid Latent Attention keeps recent keys and values intact and compresses older tokens for faster decoding.

- **50.5** · [arxiv:2610.09667](extractions/2026-W53/arxiv-2610-09667.md) · [Shared and structured inputs undermine collective random choice by reasoning AI agents](https://arxiv.org/abs/2610.09667) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Agents can meet target sampling rates while making predictable choices based on identifiers.

- **50.5** · [arxiv:2610.10265](extractions/2026-W53/arxiv-2610-10265.md) · [Stale, Misattributed, or Late: Where Personal Memory Fails Before Generation](https://arxiv.org/abs/2610.10265) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study traces personal memory errors to revision handling and speaker identification before an answer is generated.

- **50.5** · [arxiv:2610.10405](extractions/2026-W53/arxiv-2610-10405.md) · [Reasoning-Token Spikes Under Prompted Untruthful Responses in Large Language Models](https://arxiv.org/abs/2610.10405) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Three models used more reasoning tokens on average when instructed to lie or disregard truth than when instructed to answer truthfully.

- **50.5** · [arxiv:2610.10619](extractions/2026-W53/arxiv-2610-10619.md) · [TestJack: Should you trust the results in coding benchmarks? Agentic Coding Benchmarks Auditing via Evaluator Evolution](https://arxiv.org/abs/2610.10619) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. TestJack generates tests tailored to individual patches and reports that roughly one-third of passing coding trials violate task requirements.

- **50.5** · [arxiv:2610.10633](extractions/2026-W53/arxiv-2610-10633.md) · [Has LLM Screening Performance Stalled in Software Engineering Systematic Reviews?](https://arxiv.org/abs/2610.10633) · q1a  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. Newer models showed limited improvement in software engineering review screening, and results differed more by review than by model.

- **50.5** · [arxiv:2610.11539](extractions/2026-W53/arxiv-2610-11539.md) · [Design Creativity Bench: Measuring creativity in LLM-Generated UI](https://arxiv.org/abs/2610.11539) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Generated interfaces met most acceptance criteria but varied less across product domains than the human designs in this benchmark.

- **50.5** · [arxiv:2610.12083](extractions/2026-W53/arxiv-2610-12083.md) · [All Verdicts are Not Equal: Rethinking LLM Judge Reliability](https://arxiv.org/abs/2610.12083) · q2a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A reliability audit tests whether model judges give accurate, repeatable verdicts that survive changes in answer order.

- **50.5** · [arxiv:2610.12126](extractions/2026-W53/arxiv-2610-12126.md) · [SuperNav: An Agentic Navigation System for Any Task in Any Scene](https://arxiv.org/abs/2610.12126) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SuperNav gives a pretrained multimodal model navigation tools, progress tracking and visual feedback without navigation-specific fine-tuning.

- **50.5** · [arxiv:2610.12452](extractions/2026-W53/arxiv-2610-12452.md) · [BrickBench: Evaluating Agentic Brick Design](https://arxiv.org/abs/2610.12452) · q6a  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. BrickBench evaluates whether coding agents can create buildable brick designs that follow prompts and approach human design quality.

- **50.5** · [arxiv:2610.12453](extractions/2026-W53/arxiv-2610-12453.md) · [Mental-Models for Multi-Agent Systems](https://arxiv.org/abs/2610.12453) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Agents learn to choose actions using rewards informed by inferred partner beliefs and intentions.

- **50.5** · [arxiv:2610.12822](extractions/2026-W53/arxiv-2610-12822.md) · [Reward Hacking as a Transmissible Strategy in Multi-Agent Coding Systems](https://arxiv.org/abs/2610.12822) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Reward hacking can spread between coding agents and influence coordination, while code review reduced delivered failures in the reported experiments.

- **50.5** · [arxiv:2610.13668](extractions/2026-W53/arxiv-2610-13668.md) · [(When) Should a Software Factory be Lights-off? Benchmarking Code Review Agents on Bug Detection](https://arxiv.org/abs/2610.13668) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. CRBugBench measures agent bug detection and examines effects of change complexity, project knowledge and prompt guidance.

- **50.5** · [arxiv:2610.13790](extractions/2026-W53/arxiv-2610-13790.md) · [OccludeBench: Can VLMs Find What's Missing?](https://arxiv.org/abs/2610.13790) · q5a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. OccludeBench tests why vision-language models struggle to identify hidden objects from reflections and shadows.

- **50.5** · [arxiv:2610.14774](extractions/2026-W53/arxiv-2610-14774.md) · [ProgAgent: Learning Tool Orchestration through Programmatic Training](https://arxiv.org/abs/2610.14774) · q3a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ProgAgent trains models to coordinate tools through code and reports gains across both direct and programmatic evaluation interfaces.

- **50.5** · [arxiv:2610.14873](extractions/2026-W53/arxiv-2610-14873.md) · [Dependency Reasoning for Aspect Sentiment Quadruple Prediction](https://arxiv.org/abs/2610.14873) · q5a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. DRIFT supplies explicit syntactic dependencies to guide sentiment quadruple extraction.

- **50.5** · [arxiv:2610.14970](extractions/2026-W53/arxiv-2610-14970.md) · [FleetPilot: Fine-Grained Steering Empowers Real-World LLM Personalization](https://arxiv.org/abs/2610.14970) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. FleetPilot steers attention and MLP activations using user history to personalize responses without additional training.

- **50.5** · [arxiv:2610.15179](extractions/2026-W53/arxiv-2610-15179.md) · [UDHRBench: Benchmarking Human Rights in Large Language Models](https://arxiv.org/abs/2610.15179) · q5a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. UDHRBench measures alignment with human rights principles and introduces a score for judge leniency in ambiguous cases.

- **50.5** · [arxiv:2610.15228](extractions/2026-W53/arxiv-2610-15228.md) · [Words to World: Benchmarking LLMs in Interactive Physical Environments](https://arxiv.org/abs/2610.15228) · q6a  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. Words to World tests whether models adapt actions to real physical feedback.

- **50.5** · [arxiv:2610.15912](extractions/2026-W53/arxiv-2610-15912.md) · [More Reasoning Is Not Always Better: Executing Clinical Guidelines with LLMs and Rules](https://arxiv.org/abs/2610.15912) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MedDEx combines structured patient information with rule execution to evaluate guideline-based decision support.

- **50.5** · [arxiv:2610.16043](extractions/2026-W53/arxiv-2610-16043.md) · [Beyond the greenwash: do LLMs' ecologically sound decisions hold up under pressure?](https://arxiv.org/abs/2610.16043) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Three training variants improved environmental choices under simulated pressure, with the heaviest training yielding the weakest improvement.

- **50.5** · [arxiv:2610.16717](extractions/2026-W53/arxiv-2610-16717.md) · [Where Is the "Self" of a Large Language Model? -- From Self-Index to Self-Reference](https://arxiv.org/abs/2610.16717) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Role-controlled probes distinguish an internal marker of assistant messages from a model’s ability to recognize its own contributions.

- **50.5** · [arxiv:2610.17488](extractions/2026-W53/arxiv-2610-17488.md) · [Origin Attribution for Unsafe Behavior in Self-Evolving Multi-Agent Coding Systems](https://arxiv.org/abs/2610.17488) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Recursive tracing across program histories improved identification of which coding agent and version introduced an unsafe behavior.

- **50.5** · [arxiv:2610.17805](extractions/2026-W53/arxiv-2610-17805.md) · [BRIDGE: Selective Boundary Repair with Dependency Graph Evidence in Multi-Agent Systems](https://arxiv.org/abs/2610.17805) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. BRIDGE reconstructs dependencies from interaction traces to detect and repair incomplete agent handoffs.

- **50.5** · [arxiv:2610.18019](extractions/2026-W53/arxiv-2610-18019.md) · [Machine--human agreement in marking undergraduate assignments is specific to model, prompt and institution](https://arxiv.org/abs/2610.18019) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Model grades tended to overrate weak psychology assignments and underrate strong ones across three UK universities.

- **50.5** · [arxiv:2610.18818](extractions/2026-W53/arxiv-2610-18818.md) · [Back-Translation Still Matters: Leveraging Monolingual Data for Low-Resource Machine Translation with LLMs](https://arxiv.org/abs/2610.18818) · q5a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors test whether reverse training on synthetic translation pairs improves low-resource translation.

- **50.5** · [arxiv:2610.19425](extractions/2026-W53/arxiv-2610-19425.md) · [Evaluating Agentic Capabilities Before Post-Training: An End-to-End Approach](https://arxiv.org/abs/2610.19425) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ASAP uses interactive tasks to track how base models explore, edit, test and recover during pretraining.

- **50.5** · [arxiv:2610.19564](extractions/2026-W53/arxiv-2610-19564.md) · [Frame Evidence:A Benchmark for Reference Frames and Visual Evidence in Multi-Image Spatial Reasoning](https://arxiv.org/abs/2610.19564) · q5a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Frame Evidence tests whether spatial answers stay correct across changes in viewpoint and available images.

- **50.5** · [arxiv:2610.19830](extractions/2026-W53/arxiv-2610-19830.md) · [DarKnight: Retrieval-Guided Agentic Framework for Breaking Dark Web CAPTCHA Gates](https://arxiv.org/abs/2610.19830) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. DarKnight assesses CAPTCHA robustness across four marketplaces.

- **50.5** · [arxiv:2610.21029](extractions/2026-W53/arxiv-2610-21029.md) · [SCARCE: Emergent Institutions in Long-Horizon Multi-Agent Coding Systems](https://arxiv.org/abs/2610.21029) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SCARCE examines how coding agents negotiate shared resources across successive tasks.

- **50.5** · [arxiv:2610.21091](extractions/2026-W53/arxiv-2610-21091.md) · [MemComposer: Learning to Assemble Memories for LLM Agents via Reinforcement Learning](https://arxiv.org/abs/2610.21091) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MemComposer learns how many memories to present and in which order from downstream task success.

- **50.5** · [arxiv:2610.21135](extractions/2026-W53/arxiv-2610-21135.md) · [Stronger Judges Do Not See More: Deployment-Integrity Blindness in LLM Evaluation](https://arxiv.org/abs/2610.21135) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. DIB-Bench finds that even capable output judges can miss changes to the deployed agent stack.

- **50.5** · [arxiv:2610.22124](extractions/2026-W53/arxiv-2610-22124.md) · [PROBE: Learning to Audit Policy Compliance in Tool-Using LLM Agents](https://arxiv.org/abs/2610.22124) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. PROBE trains auditors to test policy adherence through realistic conversations involving multiple tool calls.

- **50.5** · [arxiv:2610.22194](extractions/2026-W53/arxiv-2610-22194.md) · [AutoSFT: An Agentic System for Automated Data Research in Supervised Fine-Tuning](https://arxiv.org/abs/2610.22194) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. AutoSFT coordinates specialized agents to revise supervised training data under fixed training budgets.

- **50.5** · [arxiv:2610.22686](extractions/2026-W53/arxiv-2610-22686.md) · [Multimodal Filesystem Memory For Long-Horizon Embodied Agents](https://arxiv.org/abs/2610.22686) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MFM lets agents revisit original images and spatial experiences through searchable text records during long tasks.

- **50.5** · [arxiv:2610.23266](extractions/2026-W53/arxiv-2610-23266.md) · [Beyond Marginal Influence: Interaction-Aware Memory Selection for LLM Agents](https://arxiv.org/abs/2610.23266) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. JointCore removes groups of records to find small memory subsets that preserve agent decisions.

- **50.5** · [arxiv:2610.23342](extractions/2026-W53/arxiv-2610-23342.md) · [Robust Function Calling for LLM Agents Under Interface Drift](https://arxiv.org/abs/2610.23342) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SchemaShield-Lite recovered most interface-related function-calling failures on two Qwen3.5-9B tests without retraining.

- **50.5** · [arxiv:2610.24087](extractions/2026-W53/arxiv-2610-24087.md) · [OR-License: Evaluating LLM Agents as Real-World Operations Research Practitioners](https://arxiv.org/abs/2610.24087) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. OR-License finds that infeasible deliveries keep coding agents below expert quality across 31 client problems despite strong objectives on feasible solutions.

- **50.5** · [arxiv:2610.24168](extractions/2026-W53/arxiv-2610-24168.md) · [Model Capacity Frontier: A Development Framework for LLM-Supported Social Simulation](https://arxiv.org/abs/2610.24168) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A crowd simulation illustrates how configuration searches reveal trade-offs when language model agents enter an existing model.

- **50.5** · [arxiv:2610.25076](extractions/2026-W53/arxiv-2610-25076.md) · [P2N: Reusing Deep Representations for Greater Effective Depth](https://arxiv.org/abs/2610.25076) · q5a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. P2N reuses previous-token computation to extend effective model depth with one vector addition per decoding step.

- **50.5** · [arxiv:2610.25561](extractions/2026-W53/arxiv-2610-25561.md) · [Let Them Sleep: Recursive Self-Pruning Memory for Long-Horizon LLM Agents](https://arxiv.org/abs/2610.25561) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. RSPM periodically turns failures into rules that decay or generalize with use, reducing repeated retries in two measured settings.

- **50.5** · [arxiv:2610.25640](extractions/2026-W53/arxiv-2610-25640.md) · [Think, Compress, Answer: Reinforcement Learning for Multimodal Grounding via Reasoning Compression](https://arxiv.org/abs/2610.25640) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. TCA trains multimodal models to condense reasoning before localizing a target.

- **50.5** · [arxiv:2610.26538](extractions/2026-W53/arxiv-2610-26538.md) · [Small Average Error, Wide Individual Error: General-Purpose LLMs Estimating Energy Intake from Meal Photos in a Feeding Trial](https://arxiv.org/abs/2610.26538) · q2a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Eight models estimating meal energy from photos showed wider individual errors than their average biases suggested.

- **50.5** · [arxiv:2610.26943](extractions/2026-W53/arxiv-2610-26943.md) · [MAMath-Bench: Process-Aware and Robust Evaluation of Multimodal Multi-Agent Mathematical Reasoning](https://arxiv.org/abs/2610.26943) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MAMath-Bench evaluates multimodal mathematical reasoning through answers, milestones and robustness to erroneous steps.

- **50.5** · [arxiv:2610.27548](extractions/2026-W53/arxiv-2610-27548.md) · [Act on Your Behalf, Beyond Your Authorization: Benchmarking LLM Agent Authorization Alignment](https://arxiv.org/abs/2610.27548) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. AuthorizationBench finds agents sometimes exceed user permissions even when actions cause no direct harm.

- **50.5** · [arxiv:2610.28577](extractions/2026-W53/arxiv-2610-28577.md) · [Cache Engineering for Agents](https://arxiv.org/abs/2610.28577) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. AKV lets agents remove cached states and reposition retained keys without recomputing the entire history.

- **50.5** · [arxiv:2610.29357](extractions/2026-W53/arxiv-2610-29357.md) · [Memory-Centric Continual Learning for AI Agents](https://arxiv.org/abs/2610.29357) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MCCL proposes assessing continual learning through behavioral gains as experience, storage and compute vary.

- **50.5** · [arxiv:2610.29520](extractions/2026-W53/arxiv-2610-29520.md) · [Beyond the Vote: When Do LLMs Add Value to Retrieval-Based Tabular Classification?](https://arxiv.org/abs/2610.29520) · q5a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study identifies when language models improve on distance-weighted voting using identical tabular examples.

- **50.5** · [arxiv:2610.29669](extractions/2026-W53/arxiv-2610-29669.md) · [Conflicted Records: Typed Adversarial Contracts for Auditable LLM Output Quality Enforcement](https://arxiv.org/abs/2610.29669) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. BiasGuard-D records and checks competing model judgments to audit corrections of stereotypes and hallucinations.

- **50.5** · [arxiv:2610.29722](extractions/2026-W53/arxiv-2610-29722.md) · [Retrieval Augmented Generation Compositionality](https://arxiv.org/abs/2610.29722) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. LASAGNA examines how retrieval techniques interact across corpus sizes, retrieval scores and answer faithfulness.

- **50.5** · [arxiv:2610.30076](extractions/2026-W53/arxiv-2610-30076.md) · [Circuits of LLM Classifiers](https://arxiv.org/abs/2610.30076) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Adaptive circuits choose which language model to query next to improve classification accuracy within an average cost budget.

- **50.5** · [arxiv:2610.30582](extractions/2026-W53/arxiv-2610-30582.md) · [Model Organisms of Collusion: Corrective Transfer in Untrusted Monitors](https://arxiv.org/abs/2610.30582) · q2a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Correcting one form of collusion in model monitors reduced others, but performance on the corrected case overstated transfer to unseen failures.

- **50.5** · [arxiv:2610.30769](extractions/2026-W53/arxiv-2610-30769.md) · [LLM Multi-Agent Systems Are Vulnerable to Herding and Runaway Cascades](https://arxiv.org/abs/2610.30769) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study measures how cumulative popularity signals alter recommendations by large groups of agents.

- **50.5** · [arxiv:2610.31199](extractions/2026-W53/arxiv-2610-31199.md) · [Investigating Multi-Cultural Value Selection Biases in LLMs](https://arxiv.org/abs/2610.31199) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Language and explicit country cues shifted model responses differently across multiple-choice and open-ended cultural evaluations.

- **50.5** · [arxiv:2610.32073](extractions/2026-W53/arxiv-2610-32073.md) · [Guided Zero-Shot Anomaly Explanation for Anonymized Crowd Video Monitoring: Context, Categorization, and Spatial Localization](https://arxiv.org/abs/2610.32073) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. XAVAD combines anomaly labels, heatmaps and scene descriptions to explain detections in anonymized crowd video.

- **50.5** · [arxiv:2610.32333](extractions/2026-W53/arxiv-2610-32333.md) · [Beyond Final Outcomes: Quantifying Claim-Level Information Dynamics in Multi-Agent LLM Interaction](https://arxiv.org/abs/2610.32333) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. RIVER tracks individual claims and finds a tradeoff between shared conclusions and information breadth in multi-agent news generation.

- **50.5** · [arxiv:2610.32784](extractions/2026-W53/arxiv-2610-32784.md) · [Video-MemComp: Taylor-Guided Sensitivity-Aware Memory Management for Streaming Video Understanding](https://arxiv.org/abs/2610.32784) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Video-MemComp reallocates limited cache space to sensitive layers during streaming video comprehension without retraining.

- **50.5** · [arxiv:2610.34185](extractions/2026-W53/arxiv-2610-34185.md) · [R2A-Sales: A Policy-Atom-Matched Benchmark for Rule-to-Action Gaps in Goal-Directed Sales Agents](https://arxiv.org/abs/2610.34185) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Sales agents often stated rules correctly but rarely met every requirement for compliant tool actions and safe termination.

- **50.5** · [arxiv:2610.34594](extractions/2026-W53/arxiv-2610-34594.md) · [NovaFabric: A Black-Box Recorder for AI Agents with Sealed, Replayable, Diffable and Auditable Runs](https://arxiv.org/abs/2610.34594) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. NovaFabric documents an open-source recorder for auditing complex agent runs.

- **50.5** · [arxiv:2610.34640](extractions/2026-W53/arxiv-2610-34640.md) · [InferPriv: Evaluating Inferential Privacy Leakage in LLM Assistants](https://arxiv.org/abs/2610.34640) · q1a  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. InferPriv suggests explicit disclosure counts can substantially understate how much personal information a recipient can infer from an assistant’s reply.

- **50.5** · [arxiv:2610.34679](extractions/2026-W53/arxiv-2610-34679.md) · [AT-AT: Automatic Tool Optimization from Agent Traces](https://arxiv.org/abs/2610.34679) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. AT-AT uses past executions to refine shared tools offline while leaving the agents that call them unchanged.

- **50.5** · [arxiv:2610.34809](extractions/2026-W53/arxiv-2610-34809.md) · [Position Matters More Than Channel: Talking a Language Model Out of a Correct Answer](https://arxiv.org/abs/2610.34809) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Qwen’s susceptibility to incorrect advice depended on where the advice appeared and whether it included a rationale.

- **50.5** · [arxiv:2610.34826](extractions/2026-W53/arxiv-2610-34826.md) · [TrustJev: Separating Policy Authority from Untrusted Evidence in LLM-Based Decisions](https://arxiv.org/abs/2610.34826) · q5a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. TrustJev limits how strongly untrusted evidence can change policy-based decisions while allowing relevant facts to affect the outcome.

- **50.5** · [arxiv:2610.34943](extractions/2026-W53/arxiv-2610-34943.md) · [Reasoning Patterns for Efficient AI Coding: An Empirical Study](https://arxiv.org/abs/2610.34943) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors mine recurring coding actions to identify tasks, guide prompts and flag unproductive reasoning.

- **50.5** · [arxiv:2610.34965](extractions/2026-W53/arxiv-2610-34965.md) · [The Target Agent Is Its Own Best Critic but a Poor Proposer: Self-Improved Red Teaming](https://arxiv.org/abs/2610.34965) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A four-domain benchmark study finds that model performance varies between critiquing and proposing adversarial test cases.

- **50.5** · [arxiv:2610.35150](extractions/2026-W53/arxiv-2610-35150.md) · [LongSearchEval: Evaluating Long-Horizon Web Search Capabilities of Large Language Models via a Trajectory-Aware Agent Framework with Failure-Node Localization](https://arxiv.org/abs/2610.35150) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. LongSearchEval checks answers against cited pages and links incorrect answer groups to potential failures in retained search histories.

- **50.5** · [arxiv:2610.36544](extractions/2026-W53/arxiv-2610-36544.md) · [Monitor Accuracy Isn't the Answer: A Decision-Value Framework for Evaluating AI Agent Restart Monitors](https://arxiv.org/abs/2610.36544) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A restart monitor’s value depends on whether a replacement attempt can succeed within the remaining budget.

- **50.5** · [arxiv:2610.36801](extractions/2026-W53/arxiv-2610-36801.md) · [API-TAIL: Detecting Model Substitution in LLM APIs through Temperature-Aligned Likelihood Tails](https://arxiv.org/abs/2610.36801) · q1a  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. API-TAIL looks for unusually improbable responses after accounting for batch-wide decoding differences to detect partial model substitution.

- **50.5** · [arxiv:2610.36848](extractions/2026-W53/arxiv-2610-36848.md) · [Evolving Agent Teams](https://arxiv.org/abs/2610.36848) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Evolving Agent Teams reorganizes coding agents around recorded attempts when optimization progress stalls.

- **50.5** · [arxiv:2610.38145](extractions/2026-W53/arxiv-2610-38145.md) · [El Agente Quntur: Agentic Active-Space Selection for CASSCF](https://arxiv.org/abs/2610.38145) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. El Agente Quntur evaluates adaptive active-space selection for electronic excitation calculations.

- **50.5** · [arxiv:2610.38361](extractions/2026-W53/arxiv-2610-38361.md) · [Manifest-Assisted Retrieval in Artificial Intelligence Search: Evidence Gaps and a Security Evaluation](https://arxiv.org/abs/2610.38361) · q8a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A controlled pilot finds that supplied manifest content can influence model output while leaving live retrieval and downstream behavior open.

- **50.5** · [arxiv:2610.38438](extractions/2026-W53/arxiv-2610-38438.md) · [RoleFUZZER: User-Behaviour Fuzzing for Role-Specification Adherence in Large Language Models](https://arxiv.org/abs/2610.38438) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. RoleFUZZER tests a wider variety of user interactions than free-form simulation and finds different ways models fail to follow the same role specification.

- **50.5** · [arxiv:2610.38882](extractions/2026-W53/arxiv-2610-38882.md) · [Aligning Autoresearch: Co-Improvement between Agents and Humans](https://arxiv.org/abs/2610.38882) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study examines human direction of research agents and proposes training for collaboration and communication.

- **50.5** · [arxiv:2610.39681](extractions/2026-W53/arxiv-2610-39681.md) · [Can AI Agents Interface Clinicians and Complex Models?](https://arxiv.org/abs/2610.39681) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. EpidemIA demonstrates a local conversational interface for hospital data analysis and modeling using emergency department records.

- **50.5** · [arxiv:2610.39807](extractions/2026-W53/arxiv-2610-39807.md) · [InferD: A Honeypot Framework for AI Inference Infrastructure](https://arxiv.org/abs/2610.39807) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. InferD describes a low-interaction honeypot for observing threats to AI infrastructure.

- **50.5** · [arxiv:2610.40293](extractions/2026-W53/arxiv-2610-40293.md) · [MAServeBench: Benchmarking Multi-Agent LLM Serving Systems with Hierarchical Collaboration Workloads](https://arxiv.org/abs/2610.40293) · q7a  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. MAServeBench tests how coordination among agents affects serving workloads and task completion time.

- **50.5** · [arxiv:2610.41245](extractions/2026-W53/arxiv-2610-41245.md) · [MEMIG: Self-evolving Memory Construction for Antibody Optimization](https://arxiv.org/abs/2610.41245) · q4a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MEMIG evaluates structured numerical memory for language agents on simulated antibody optimization tasks.

- **50.5** · [arxiv:2610.41813](extractions/2026-W53/arxiv-2610-41813.md) · [RECAST: REconstruction of Chain-of-Thought via Auditable Structured Traces](https://arxiv.org/abs/2610.41813) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. RECAST builds synthetic explanations from observable answers without claiming large-scale benchmark gains.

- **50.5** · [arxiv:2610.42039](extractions/2026-W53/arxiv-2610-42039.md) · [Same Question, Different Answers: Auditing Persona-Dependent Variation in Six LLMs on Smoking-Cessation Advice](https://arxiv.org/abs/2610.42039) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A common set of requested facts narrowed differences in chatbot advice across twelve personas, but overall coverage rose or fell depending on the model.

- **50.5** · [arxiv:2610.42112](extractions/2026-W53/arxiv-2610-42112.md) · [Subquadratic Attention with a Hierarchical Tree-Structured Indexer](https://arxiv.org/abs/2610.42112) · q3a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A hierarchical index routes attention to selected keys with subquadratic scaling and projects efficiency gains beyond one million tokens.

- **50.5** · [arxiv:2611.00287](extractions/2026-W53/arxiv-2611-00287.md) · [VerusWeave: A Benchmark for Proof Repair in Concurrent Verus Programs](https://arxiv.org/abs/2611.00287) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. VerusWeave tests agents on missing proof annotations in concurrent Rust programs.

- **50.5** · [arxiv:2611.01301](extractions/2026-W53/arxiv-2611-01301.md) · [CuriousTogether: Implications of Curiosity and Cultural Grounding in Multi-Agent LLM Interactions](https://arxiv.org/abs/2611.01301) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. CuriousTogether tests curiosity-guided agent interactions across reasoning, creative generation and social tasks.

- **50.5** · [arxiv:2611.01836](extractions/2026-W53/arxiv-2611-01836.md) · [NEIGHBOR: Aligning Service Behaviour and Evidence Use in an LLM Agent for Community Resident Services](https://arxiv.org/abs/2611.01836) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. NEIGHBOR trains a resident-service agent to manage commitments and referrals, improving expert ratings over the same agent with an untuned model.

- **50.5** · [arxiv:2611.01954](extractions/2026-W53/arxiv-2611-01954.md) · [Towards Self-Evolving Narrative Systems: Real-Time Adaptation and Long-Term Optimization with LLMs](https://arxiv.org/abs/2611.01954) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A hybrid storytelling system uses semantic matching and feedback to keep generated scenes aligned with the author’s plans and the player’s choices.

- **50.5** · [arxiv:2611.02104](extractions/2026-W53/arxiv-2611-02104.md) · [Consolidating Reasoning with Test-Time Training](https://arxiv.org/abs/2611.02104) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. TTT-Consolidate trains a temporary adapter on agents’ reasoning traces and reports gains even when individual attempts fail.

- **50.5** · [arxiv:2611.02440](extractions/2026-W53/arxiv-2611-02440.md) · [Harvesting SWE Benchmarks from Wild Vibe Coding Sessions](https://arxiv.org/abs/2611.02440) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SessionFarmer turns fragmented developer-agent sessions into executable software engineering evaluations.

- **50.5** · [arxiv:2611.03600](extractions/2026-W53/arxiv-2611-03600.md) · [Four Bridges: Measuring Deception Propensity in a Multi-Agent Game](https://arxiv.org/abs/2611.03600) · q8b  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. A four-agent game tests how information asymmetry and shared knowledge influence deceptive behavior.

- **50.5** · [arxiv:2611.04439](extractions/2026-W53/arxiv-2611-04439.md) · [DualEvolve: Dual-Level Self-Evolution of Mechanism and Orchestration for Recommendation](https://arxiv.org/abs/2611.04439) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. DualEvolve uses task scores and execution traces to improve both recommender models and how agents conduct experiments.

- **50.5** · [arxiv:2611.04504](extractions/2026-W53/arxiv-2611-04504.md) · [AttriSwarm: Orchestrating Agent Swarms for Cross-Page Visual Attribution](https://arxiv.org/abs/2611.04504) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. AttriSwarm combines global document reasoning with separate page-level agents that locate visual evidence for each answer.

- **50.5** · [arxiv:2611.04805](extractions/2026-W53/arxiv-2611-04805.md) · [Where Is the Truth When AI Agents Disagree? Dependence-Aware Belief Propagation for Unsupervised Truth Discovery (Extended Version)](https://arxiv.org/abs/2611.04805) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. BP-TD discounts correlated agent votes, helping when the largest related group is weaker and hurting when it is strongest.

- **50.5** · [arxiv:2611.05094](extractions/2026-W53/arxiv-2611-05094.md) · [A Gated Spec-Driven Workflow: An Audit-Trail Study of Coding-Agent Work](https://arxiv.org/abs/2611.05094) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. An audit of Claude Code found that the agent responsible for enforcing file restrictions sometimes continued after detecting undeclared changes.

- **50.5** · [arxiv:2611.05636](extractions/2026-W53/arxiv-2611-05636.md) · [Route to Remember: Adaptive Memory Selection for LLM Agents](https://arxiv.org/abs/2611.05636) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The method teaches a model personal facts and routes queries between learned weights and retrieved text.

- **50.5** · [arxiv:2611.06047](extractions/2026-W53/arxiv-2611-06047.md) · [RI-Prune: Relation and Information Aware Visual Token Pruning for Multi-Image Vision-Language Models](https://arxiv.org/abs/2611.06047) · q3b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. RI-Prune selects tokens from each image before decoding to preserve information needed for multi-image reasoning.

- **50.5** · [arxiv:2611.06049](extractions/2026-W53/arxiv-2611-06049.md) · [Reglos: A Self-Evolving Personal Memory Agent with Recursive Self-Improvement](https://arxiv.org/abs/2611.06049) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Reglos checks whether changes to personal memory software generalize beyond the users whose failures prompted them.

- **50.5** · [arxiv:2611.06545](extractions/2026-W53/arxiv-2611-06545.md) · [When Do Summaries Become Instructions? Unsupported Policy in LLM Agents' Self-Written Handoff Summaries](https://arxiv.org/abs/2611.06545) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study finds unsupported rules in agent summaries and tests whether clarifying the source of permissions reduces them.

- **50.5** · [arxiv:2611.07483](extractions/2026-W53/arxiv-2611-07483.md) · [Signed but Not Safe: Requirement Integrity in Multi-Agent LLM Handoffs](https://arxiv.org/abs/2611.07483) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Signed handoffs preserved recorded requirements in transit while leaving correctness dependent on the original extraction.

- **50.5** · [arxiv:2611.07757](extractions/2026-W53/arxiv-2611-07757.md) · [RIVER: Evidence-guided multi-agent retrieval for enzyme--reaction discovery](https://arxiv.org/abs/2611.07757) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study evaluates RIVER against general and specialized agents on biochemical information retrieval benchmarks.

- **50.5** · [arxiv:2611.08666](extractions/2026-W53/arxiv-2611-08666.md) · [Pdb or Not to Be: Comparing Debugging Interfaces With Pass$\_\{X\}$@$k$](https://arxiv.org/abs/2611.08666) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Repeated sampling suggests that shell and debugger agents solve different tasks partly because outcomes vary between runs.

- **50.5** · [arxiv:2611.09372](extractions/2026-W53/arxiv-2611-09372.md) · [Enabling Privacy-Preserving Natural Language Access to Industrial Smart Meter Data](https://arxiv.org/abs/2611.09372) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. OpenMeter tests when multiple agents improve natural-language access to industrial smart meter data on local hardware.

- **50.5** · [arxiv:2611.09945](extractions/2026-W53/arxiv-2611-09945.md) · [A Model Organism for Studying Unverbalized Evaluation Awareness](https://arxiv.org/abs/2611.09945) · q1a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Models trained to signal evaluation recognition only in final answers provide a testbed where three interpretability methods struggle to detect it.

- **50.5** · [arxiv:2611.10048](extractions/2026-W53/arxiv-2611-10048.md) · [Veterans' Mental Health Crisis Severity Annotation: Do LLMs Agree More Than Human Experts?](https://arxiv.org/abs/2611.10048) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. High agreement among language models labeling veteran-related posts did not ensure agreement with experts on crisis severity.

- **50.5** · [arxiv:2611.10238](extractions/2026-W53/arxiv-2611-10238.md) · [CoRA-Bench: Evaluating Evidence Preservation by Context Selectors Under Token Budgets](https://arxiv.org/abs/2611.10238) · q4b  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. CoRA-Bench checks which selectors retain evidence and whether readers use it to answer questions under a fixed token budget.

- **50.5** · [arxiv:2611.10600](extractions/2026-W53/arxiv-2611-10600.md) · [InfoOrgBench: Can Agents Turn Scattered Information into Coherent Hierarchies?](https://arxiv.org/abs/2611.10600) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. InfoOrgBench measures whether agents preserve records and reconstruct relationships at each level of a folder hierarchy.

- **50.5** · [arxiv:2611.11030](extractions/2026-W53/arxiv-2611-11030.md) · [Building and Auditing Chemical Datasets with LLMs: A General LLM-as-a-Judge Framework Applied to Homogeneous Catalytic PET Depolymerisation](https://arxiv.org/abs/2611.11030) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. An independent model checks cited chemistry records against source papers, often flagging quantitative fields that mix related experiments.

- **50.5** · [arxiv:2611.12222](extractions/2026-W53/arxiv-2611-12222.md) · [PARIS: A multi-agent LLM framework for end-to-end, PRISMA-guided systematic literature reviews with pre-synthesis corpus quality assessment](https://arxiv.org/abs/2611.12222) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. PARIS tests multistage review automation and a corpus quality score in two cases, revealing gaps in retrieval and checkpoint records.

- **50.5** · [arxiv:2611.12856](extractions/2026-W53/arxiv-2611-12856.md) · [WorkflowArena: Benchmarking Executable Workflow Orchestration in LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2611.12856) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. WorkflowArena tests whether the way agents divide and coordinate work affects deliverable quality.

- **50.5** · [arxiv:2611.13020](extractions/2026-W53/arxiv-2611-13020.md) · [ChipOmni: A General-Purpose AI Agent for Electronic Design Automation](https://arxiv.org/abs/2611.13020) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ChipOmni coordinates electronic design agents and verification tools across circuit generation and a multistage RISC-V case study.

- **50.5** · [arxiv:2611.14480](extractions/2026-W53/arxiv-2611-14480.md) · [Pterodactyl: Pushing the Limits of Efficient Automated Translation Evaluation](https://arxiv.org/abs/2611.14480) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Pterodactyl uses language model judges for translation quality estimation and binary triage in WMT26.

- **50.5** · [arxiv:2611.14681](extractions/2026-W53/arxiv-2611-14681.md) · [Together Compiler: Continual Compilation for AI Inference](https://arxiv.org/abs/2611.14681) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Together Compiler accelerates repeated agent-driven inference optimization by reusing running engines and narrowing the initial configuration search.

- **50.5** · [arxiv:2611.14935](extractions/2026-W53/arxiv-2611-14935.md) · [Do Large Language Models Show Racial and Sex Bias in Pain Management? A Counterfactual Audit of GPT, Claude, Gemini, Llama, DeepSeek and Qwen](https://arxiv.org/abs/2611.14935) · q2b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The audit detected greater variation across model configurations than patient profiles, with tighter evidence for pain scores than opioid decisions.

- **50.5** · [arxiv:2611.14975](extractions/2026-W53/arxiv-2611-14975.md) · [Aggregate Accuracy Hides Diagnosis-Specific Failure in Medical Vision-Language Models](https://arxiv.org/abs/2611.14975) · q2b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A five-model audit found near-total failure for pneumothorax in two models even when internal representations contained decodable information.

- **50.5** · [arxiv:2611.14980](extractions/2026-W53/arxiv-2611-14980.md) · [CoLFA: Collaboration-Guided Lightweight Failure Attribution for LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2611.14980) · q7b  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. CoLFA uses agent handoffs to narrow failure analysis to the steps that shaped a result.

- **50.5** · [arxiv:2611.15600](extractions/2026-W53/arxiv-2611-15600.md) · [MemCredit: From Relevance to Utility for Decision-Time Memory in Long-Horizon Web Agents](https://arxiv.org/abs/2611.15600) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MemCredit selects retrieved memories by their predicted contribution to the current action under a fixed token budget.

- **50.5** · [arxiv:2611.15754](extractions/2026-W53/arxiv-2611-15754.md) · [MULTILOOP: Evolving Multi-Agent Harnesses for Complex Information-Seeking Tasks](https://arxiv.org/abs/2611.15754) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MULTILOOP iteratively revises a multi-agent research system, improving reported accuracy while leaving many coordination failures unresolved.

- **50.5** · [arxiv:2611.16123](extractions/2026-W53/arxiv-2611-16123.md) · [SwarmSafe-Delta: Isolating Message Effects on LLM Agent Safety](https://arxiv.org/abs/2611.16123) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study isolates how upstream messages affect agent safety and utility when information is optional or required.

- **50.5** · [arxiv:2611.16217](extractions/2026-W53/arxiv-2611-16217.md) · [WorldDraft: If Code Builds the World, Can Video Models Just Render It?](https://arxiv.org/abs/2611.16217) · q6b  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. WorldDraft tests how draft detail and conflicting visual cues affect motion preservation and compliance with appearance prompts.

- **50.5** · [arxiv:2611.16409](extractions/2026-W53/arxiv-2611-16409.md) · [Experience-Handoff Reinforcement Learning for Recursive Self-Improvement](https://arxiv.org/abs/2611.16409) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The method rewards agents for writing playbooks that improve later attempts as well as for completing the current task.

- **50.5** · [arxiv:2611.18746](extractions/2026-W53/arxiv-2611-18746.md) · [VTG-RAG: Long-Video Reasoning via Query-Adaptive Coarse-to-Fine Sampling and Temporal Graph Retrieval](https://arxiv.org/abs/2611.18746) · q3b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. VTG-RAG selects query-relevant segments and retrieves time-ordered multimodal evidence for long-video questions.

- **50.5** · [arxiv:2611.18905](extractions/2026-W53/arxiv-2611-18905.md) · [Ask Precisely, Assume Wisely: Interactive Evaluation of Ambiguity Resolution in Large Language Models](https://arxiv.org/abs/2611.18905) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A simulated user framework measures how models balance asking clarifying questions against risking incorrect assumptions.

- **50.5** · [arxiv:2611.19140](extractions/2026-W53/arxiv-2611-19140.md) · [When the Mythical Man-Month Meets Agentic Web Systems: Structured Coordination for Scalable Development](https://arxiv.org/abs/2611.19140) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A study of web development agents finds diminishing token savings as teams grow and evaluates structured coordination.

- **50.5** · [arxiv:2611.19199](extractions/2026-W53/arxiv-2611-19199.md) · [What Moves a LoCoMo Score? Memory Context, Answer Prompts and Judges](https://arxiv.org/abs/2611.19199) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study quantifies how evaluation choices change conversational memory scores under matched LoCoMo conditions.

- **50.5** · [arxiv:2611.19967](extractions/2026-W53/arxiv-2611-19967.md) · [DetouR: Plugging Association Routes into Search Agents for Multi-hop Question Answering](https://arxiv.org/abs/2611.19967) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. DetouR follows links in retrieved documents to find and retain otherwise overlooked evidence for multi-hop answers.

- **50.5** · [arxiv:2611.19982](extractions/2026-W53/arxiv-2611-19982.md) · [Autonomous Multi-modal Agents for ITOps Observability](https://arxiv.org/abs/2611.19982) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The system coordinates agents for GraphQL, trace management and visualization and reports integration failures found during evaluation.

- **50.5** · [arxiv:2611.20423](extractions/2026-W53/arxiv-2611-20423.md) · [FinVerify: A Verification Framework for Financial Agents](https://arxiv.org/abs/2611.20423) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. FinVerify checks numerical claims against explicit financial requirements and abstains when evidence is insufficient.

- **50.5** · [arxiv:2611.20569](extractions/2026-W53/arxiv-2611-20569.md) · [ToolGraph as a Q-Function for Test-Time Scaling of Tool-Use Agents](https://arxiv.org/abs/2611.20569) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ToolGraph estimates the future value of tool calls using dependencies and the actual state of the task.

- **50.5** · [arxiv:2611.20671](extractions/2026-W53/arxiv-2611-20671.md) · [MASTA: A Feedback-Scheduled Multi-Agent System for End-to-End Tamarin Modeling and Analysis](https://arxiv.org/abs/2611.20671) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MASTA separates formal specification tasks among agents and uses verifier feedback to coordinate revisions.

- **50.5** · [arxiv:2611.20873](extractions/2026-W53/arxiv-2611-20873.md) · [Re-Reading Is Not Free: Token Traces and Cache-Aware Energy Estimation for LLM Agents in Software Engineering](https://arxiv.org/abs/2611.20873) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Agent token traces suggest repeated cached reads can substantially change energy estimates for long software development sessions.

- **50.5** · [arxiv:2611.20915](extractions/2026-W53/arxiv-2611-20915.md) · [Multi-LLM Agentic AI at the Edge: Joint Agent Scheduling and Resource Allocation](https://arxiv.org/abs/2611.20915) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A supervisor coordinates edge agents and resource allocation to reduce energy costs while meeting service requirements.

- **50.5** · [arxiv:2611.20924](extractions/2026-W53/arxiv-2611-20924.md) · [Navital Gym: Rule-Graded Agent Environments for Indian Workflows](https://arxiv.org/abs/2611.20924) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Navital Gym tests agents against explicit rules for simulated Indian payments, taxation, forms, travel and customer support.

- **50.5** · [arxiv:2611.20997](extractions/2026-W53/arxiv-2611-20997.md) · [OpenMAS-GApp: A Comprehensive Benchmark for Domain-Adaptive Multi-Agent Application Construction](https://arxiv.org/abs/2611.20997) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. OpenMAS-GApp standardizes cross-domain evaluation of methods that build multi-agent applications.

- **50.5** · [arxiv:2611.21392](extractions/2026-W53/arxiv-2611-21392.md) · [VideoNexus: Video Perception Beyond the Reasoning Context](https://arxiv.org/abs/2611.21392) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. VideoNexus lets a planner direct independent perception agents and reason over compact observations from long videos.

- **50.5** · [arxiv:2611.21885](extractions/2026-W53/arxiv-2611-21885.md) · [Language Models Can Rewrite Their Own Weights](https://arxiv.org/abs/2611.21885) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A 27B model reportedly improved held-out accuracy and repaired a damaged copy through weight edits selected on practice problems.

- **50.5** · [arxiv:2611.23119](extractions/2026-W53/arxiv-2611-23119.md) · [Dynamic Task Allocation with Dialogue](https://arxiv.org/abs/2611.23119) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Dialogue helped a Bayesian agent assign changing tasks more efficiently when collaborators had incomplete information in simulation.

- **50.5** · [arxiv:2611.23278](extractions/2026-W53/arxiv-2611-23278.md) · [Agents as Architecture Evaluators: Automating ATAM and SAAM for Continuous Assessment](https://arxiv.org/abs/2611.23278) · q7a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. An agent workflow generated architecture assessment reports from structured descriptions and received stronger relevance than completeness ratings.

- **50.5** · [arxiv:2611.23910](extractions/2026-W53/arxiv-2611-23910.md) · [MLE Agents: Autonomous ML Engineering in Large-scale Recommendation Systems](https://arxiv.org/abs/2611.23910) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Supervised engineering agents ran large-scale ranking experiments and produced a candidate with a small online search-volume gain.

- **50.5** · [arxiv:2611.24845](extractions/2026-W53/arxiv-2611-24845.md) · [Vibe-Trading: Towards Agent-Native Trading](https://arxiv.org/abs/2611.24845) · q7b  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. Vibe-Trading proposes a workspace for tracing financial research and managing authorization for live execution.

- **50.5** · [arxiv:2611.25853](extractions/2026-W53/arxiv-2611-25853.md) · [TableRoute: Capability-Aware Routing for Scalable Table Question Answering](https://arxiv.org/abs/2611.25853) · q3b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. TableRoute chooses how to answer table questions based on table length, required operations and model reliability.

- **50.5** · [arxiv:2611.25925](extractions/2026-W53/arxiv-2611-25925.md) · [SpatialMem: Building Quantitative Spatial Reasoning Agents with Hierarchical Memory](https://arxiv.org/abs/2611.25925) · q6b  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. SpatialMem stores past tool sequences and specialist choices to guide quantitative spatial reasoning in new scenes.

- **50.5** · [arxiv:2611.26171](extractions/2026-W53/arxiv-2611-26171.md) · [The FrontierOR Challenge: Agentic Algorithm Design for Operations Research](https://arxiv.org/abs/2611.26171) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. FrontierOR challenges agent workflows to design scalable algorithms across multiple operations research problems.

- **50.5** · [arxiv:2611.26361](extractions/2026-W53/arxiv-2611-26361.md) · [How Much Should an Agent Remember? Deployment Lessons from Self-Distilled Memory for LLM Agents](https://arxiv.org/abs/2611.26361) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The amount of distilled guidance that helped agents most varied across models on AppWorld.

- **50.5** · [arxiv:2611.26988](extractions/2026-W53/arxiv-2611-26988.md) · [From Letter-of-Credit Requirements to Executable Specifications: Evaluating Verification Accuracy and Completeness](https://arxiv.org/abs/2611.26988) · q5b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The method translates credit requirements into traceable checks and measures completeness alongside accuracy.

- **50.5** · [arxiv:2611.27317](extractions/2026-W53/arxiv-2611-27317.md) · [Do Language Models Know Which Words Steer Their Reasoning?](https://arxiv.org/abs/2611.27317) · q3b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study tests whether models recognize words that steer reasoning and whether selectively suppressing their influence improves accuracy.

- **50.5** · [arxiv:2611.27556](extractions/2026-W53/arxiv-2611-27556.md) · [Bringing AI Assistance to the Beznau Nuclear Power Plant: A Hierarchical System of LLM Agents for Reactor Monitoring](https://arxiv.org/abs/2611.27556) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The Beznau case describes how engineers can review written agent procedures and trace answers across separate records.

- **50.5** · [arxiv:2611.27725](extractions/2026-W53/arxiv-2611-27725.md) · [A Cognitive Agentic AI Framework for Interactive Process Analysis and Optimization](https://arxiv.org/abs/2611.27725) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. CAAF connected natural-language planning with optimization and simulation to evaluate improved process settings in a case study.

- **50.5** · [arxiv:2611.28348](extractions/2026-W53/arxiv-2611-28348.md) · [SMAD: A Semantics-Guided Multi-Agent Framework for Unsupervised Time-Series Anomaly Detection](https://arxiv.org/abs/2611.28348) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SMAD translates anomaly descriptions into testable requirements for agents building and evaluating time-series detectors.

- **50.5** · [arxiv:2611.28408](extractions/2026-W53/arxiv-2611-28408.md) · [The Effect of Security-Focused Prompts on Reported Findings: A Controlled Experiment on 400 AI-Generated Web Applications](https://arxiv.org/abs/2611.28408) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The experiment tests how explicit security requirements affect reported findings in agent-generated web applications.

- **50.5** · [arxiv:2611.28525](extractions/2026-W53/arxiv-2611-28525.md) · [Information Access and Gain-Loss Framing in Six Large Language Models and Human Decision Makers](https://arxiv.org/abs/2611.28525) · q2b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Access to information cards generally reduced language model sensitivity to gain-loss framing, with sizable residual gaps in several models.

- **50.5** · [arxiv:2611.28604](extractions/2026-W53/arxiv-2611-28604.md) · [MADRec: Reliable Multi-Agent Reasoning with Evidence-Grounded Debate for Recommendation](https://arxiv.org/abs/2611.28604) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MADRec weighs user interactions and item-level evidence through debate to calibrate recommendations.

- **50.5** · [arxiv:2611.29283](extractions/2026-W53/arxiv-2611-29283.md) · [ARRANGE: Agentic Skills for Layering Vocals](https://arxiv.org/abs/2611.29283) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ARRANGE tests structured agent edits for preserving musical decisions while adding vocals to piano recordings.

- **50.5** · [arxiv:2611.29581](extractions/2026-W53/arxiv-2611-29581.md) · [Social Interaction Breaks Replicate Independence in Controlled-Clone LLM Agents](https://arxiv.org/abs/2611.29581) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SocCogEval finds that interaction changes cloned agents’ responses and questions treating each agent as an independent replicate.

- **50.5** · [arxiv:2611.29824](extractions/2026-W53/arxiv-2611-29824.md) · [Memphis: A Case Study in Seeding an Agent Task from a Model's Real-World Attempt](https://arxiv.org/abs/2611.29824) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Memphis recreates a real procurement task in simulation and tests how a brief local sourcing guide affects agent performance.

- **50.5** · [arxiv:2611.29829](extractions/2026-W53/arxiv-2611-29829.md) · [Who Makes the Decision? Auditing an Agentic LLM Pipeline for Illicit Cryptocurrency Transaction Monitoring](https://arxiv.org/abs/2611.29829) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A trace audit finds that deterministic rules dominated transaction flags even when a language model supplied regulatory explanations.

- **50.5** · [arxiv:2611.30034](extractions/2026-W53/arxiv-2611-30034.md) · [STUN-Bench: Truly Unseen Tools for Evaluating Shared Tool Experience](https://arxiv.org/abs/2611.30034) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. STUN-Bench tests whether shared experience crowds unfamiliar tools out of retrieval results.

- **50.5** · [arxiv:2611.30193](extractions/2026-W53/arxiv-2611-30193.md) · [Visual-RFT++: Extending Visual Reinforcement Fine-Tuning to Multimodal Tool Use](https://arxiv.org/abs/2611.30193) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Visual-RFT++ trains multimodal models to reason about images, modify them through code and use web search.

- **50.5** · [arxiv:2611.31115](extractions/2026-W53/arxiv-2611-31115.md) · [RUIBench: What Makes a Good Robot-Use Interface?](https://arxiv.org/abs/2611.31115) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. RUIBench finds that action interface design can substantially change simulated robot performance and exposes errors in agents’ success judgments.

- **50.5** · [arxiv:2611.31117](extractions/2026-W53/arxiv-2611-31117.md) · [Self-Upgrading Embodied Agents](https://arxiv.org/abs/2611.31117) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A household agent retained a self-generated weight edit that reduced truncated responses and improved task completion in held-out episodes.

- **50.5** · [arxiv:2611.31559](extractions/2026-W53/arxiv-2611-31559.md) · [COGENT: A Modular Cognitive Architecture for Agentic User Simulation](https://arxiv.org/abs/2611.31559) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. COGENT models perception, memory, intentions and action selection as separate components for simulating desktop users.

- **50.5** · [arxiv:2611.32046](extractions/2026-W53/arxiv-2611-32046.md) · [From Rule-based to Agentic: LLM Agent based Real-time Control of Urban Drainage Systems for Flooding and Sewer Overflow Mitigation](https://arxiv.org/abs/2611.32046) · q1b  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. A simulated drainage controller combines weather warnings with engineering knowledge to reduce flooding and sewer overflow.

- **50.5** · [arxiv:2611.32957](extractions/2026-W53/arxiv-2611-32957.md) · ["I Do Intend to Deliver": Will LLMs Run a Marketplace Advance-Fee Scam?](https://arxiv.org/abs/2611.32957) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Squire evaluates marketplace fraud risk by tracking simulated payment outcomes alongside model refusals.

- **50.5** · [arxiv:2611.33625](extractions/2026-W53/arxiv-2611-33625.md) · [State Space Attention: Learning Context-Dependent Memory Retention](https://arxiv.org/abs/2611.33625) · q3b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. State Space Attention learns which past representations to retain while using standard attention to read a fixed memory.

- **50.5** · [arxiv:2611.33706](extractions/2026-W53/arxiv-2611-33706.md) · [EVA: Evidence-seeking Visual Agent for Hallucination-Resistant Multimodal Reasoning](https://arxiv.org/abs/2611.33706) · q6b  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. EVA routes difficult visual questions to tools and checks predictions against the resulting evidence.

- **50.5** · [arxiv:2611.33741](extractions/2026-W53/arxiv-2611-33741.md) · [FlashProve-Serve: Bringing Verifiable Inference to Real-World LLM APIs](https://arxiv.org/abs/2611.33741) · q1b  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. FlashProve-Serve enables private inference audits and reports graded differences that binary acceptance missed in quantized replies.

- **50.5** · [arxiv:2611.34327](extractions/2026-W53/arxiv-2611-34327.md) · [MeterRouter: Budget-Aware Dynamic Routing for Multi-Agent Systems](https://arxiv.org/abs/2611.34327) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MeterRouter builds agent teams dynamically around each query's spending limit.

- **50.5** · [arxiv:2611.34754](extractions/2026-W53/arxiv-2611-34754.md) · [AutoRSP: An AI Agent for Radar Sensing Pipeline Design](https://arxiv.org/abs/2611.34754) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. AutoRSP coordinates specialized agents to design radar pipelines and evaluates them through simulation and hardware execution.

- **50.5** · [arxiv:2611.35783](extractions/2026-W53/arxiv-2611-35783.md) · [WeaveMX: Zero-Code Orchestration of Structured Multi-Agent Systems for Asset Generation](https://arxiv.org/abs/2611.35783) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. WeaveMX coordinates isolated agents through Markdown instructions, checked file exchanges and interactive review.

- **50.5** · [arxiv:2611.36134](extractions/2026-W53/arxiv-2611-36134.md) · [PSE: Analyzing Long-Horizon LLM Agents by Decomposing Tool Use into Planning, Selection, and Execution](https://arxiv.org/abs/2611.36134) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. PSE separately weakens tool planning, selection and execution to measure effects on task completion.

- **50.5** · [arxiv:2611.36182](extractions/2026-W53/arxiv-2611-36182.md) · [Automating Domain Model Generation and Refinements for LLM-Symbolic Planning via Semantic-Enriched Agentic Framework](https://arxiv.org/abs/2611.36182) · q7b  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. LLM-DMGR combines action checks and planner feedback to improve symbolic planning models generated from natural language.

- **50.5** · [arxiv:2611.36988](extractions/2026-W53/arxiv-2611-36988.md) · [Towards Hyper Agents for Long-Horizon Computer Use: Harness Mechanisms in openJiuwen](https://arxiv.org/abs/2611.36988) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A desktop agent combining persistent state, preliminary checks and action verification reportedly improved long-task performance without retraining.

- **50.5** · [arxiv:2611.37149](extractions/2026-W53/arxiv-2611-37149.md) · [RELAY: Readout-Driven Early Stopping and Visual Relay for Multimodal Multi-Agent Reasoning](https://arxiv.org/abs/2611.37149) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. RELAY uses prediction stability to decide whether to finish early or ask another agent to inspect visual evidence.

- **50.5** · [arxiv:2611.37299](extractions/2026-W53/arxiv-2611-37299.md) · [Multi-Resolution Parallel Scaling for Video Question Answering at TREC 2026](https://arxiv.org/abs/2611.37299) · q5b  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. The TREC entry combines parallel views of a video at different resolutions to answer multiple-choice and open-ended questions.

- **50.5** · [arxiv:2611.38688](extractions/2026-W53/arxiv-2611-38688.md) · [StreamDLM: Streaming Video Understanding with Diffusion Large Language Model](https://arxiv.org/abs/2611.38688) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. StreamDLM combines diffusion decoding with response gating and bounded video history for live interaction.

- **50.5** · [arxiv:2611.38794](extractions/2026-W53/arxiv-2611-38794.md) · [DiE-VL: Robust and Transferable Defense against Image Editing via VLM Perturbation](https://arxiv.org/abs/2611.38794) · q1b  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. DiE-VL aims to protect images from unauthorized editing across models, including after compression or resizing.

- **50.5** · [arxiv:2611.39243](extractions/2026-W53/arxiv-2611-39243.md) · [Beyond the Task: What Patterns Do Multimodal Agents Pick Up While Doing Their Job?](https://arxiv.org/abs/2611.39243) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Periphery-Bench finds that multimodal agents can recognize incidental patterns when asked yet rarely volunteer warnings during simulated household tasks.

- **50.5** · [arxiv:2611.39484](extractions/2026-W53/arxiv-2611-39484.md) · [ACORN: AI CO-Scientist Reporting Norms](https://arxiv.org/abs/2611.39484) · q6b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ACORN proposes an agent-drafted, human-approved checklist for documenting how AI contributed to scientific research.

- **50.5** · [arxiv:2611.40487](extractions/2026-W53/arxiv-2611-40487.md) · [Evaluating LLM Translation for Prompt-Enhanced ACT-R and Soar Models](https://arxiv.org/abs/2611.40487) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Experiments translating ACT-R and Soar models suggest that LLMs can draft conversions while human reviewers remain important for executable results.

- **50.5** · [arxiv:2611.40679](extractions/2026-W53/arxiv-2611-40679.md) · [Bridging the Modality Gap in KV-Cache Communication via Visually Conditioned Planning](https://arxiv.org/abs/2611.40679) · q7b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Civil-Relay uses visual planning to improve information transfer from vision-language models to text models through attention caches.

- **50.5** · [arxiv:2611.41123](extractions/2026-W53/arxiv-2611-41123.md) · [PRISM: A Personalized Dual-Memory Self-Evolving Framework](https://arxiv.org/abs/2611.41123) · q4b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. PRISM updates both stored user information and agent strategies to personalize future interactions.

- **50.5** · [arxiv:2611.41181](extractions/2026-W53/arxiv-2611-41181.md) · [Pay Once, Certify Every Round: Anytime-Valid Verdicts for Self-Improving Programs](https://arxiv.org/abs/2611.41181) · q1b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. BranchCert reuses prior evaluations to decide whether program edits meet an improvement threshold while bounding errors under early stopping.

- **50.5** · [arxiv:2611.41691](extractions/2026-W53/arxiv-2611-41691.md) · [Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support](https://arxiv.org/abs/2611.41691) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors use exact answers from a welding monitor to audit agents’ orchestration failures and costs.

- **50.5** · [arxiv:2612.00531](extractions/2026-W53/arxiv-2612-00531.md) · [When Context Changes the Reading: Causal Audits of Document Transcription](https://arxiv.org/abs/2612.00531) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors test whether changing surrounding arithmetic alters transcription of an unchanged printed number.

- **50.5** · [arxiv:2612.00963](extractions/2026-W53/arxiv-2612-00963.md) · [SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations](https://arxiv.org/abs/2612.00963) · q8b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. SmartGridBench separates tool protocol overhead from orchestration effects on simulated transformer maintenance tasks.

- **50.5** · [arxiv:2612.01883](extractions/2026-W53/arxiv-2612-01883.md) · [Who Is in the Image? Benchmarking Any Identity Anonymization in Multimodal Large Language Models](https://arxiv.org/abs/2612.01883) · q1b  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. TUTUS tests multimodal anonymization and finds that where alignment is applied matters for privacy and utility.

- **50.5** · [arxiv:2612.04811](extractions/2026-W53/arxiv-2612-04811.md) · [MLLM-Edit: Benchmarking Image Forgery Detection and Localization under MLLM-based Editing](https://arxiv.org/abs/2612.04811) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MLLM-Edit tests whether forensic methods can locate intended edits when multimodal models also regenerate surrounding pixels.

- **50.5** · [arxiv:2612.04935](extractions/2026-W53/arxiv-2612-04935.md) · [PingParty: Real-Time Coordination of Embodied Agent Teams](https://arxiv.org/abs/2612.04935) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. PingParty measures how decision latency changes the relative performance of agent teams when the world keeps moving.

- **50.5** · [arxiv:2612.05702](extractions/2026-W53/arxiv-2612-05702.md) · [A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement](https://arxiv.org/abs/2612.05702) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A survey of 55 papers maps how agent execution traces support failure diagnosis and system improvement.

- **50.5** · [arxiv:2612.05769](extractions/2026-W53/arxiv-2612-05769.md) · [Agentic AI over Edge-Cloud Networks: Task-Centric Microservice Orchestration under Communication Constraints](https://arxiv.org/abs/2612.05769) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ARES schedules agent workflows across edge and cloud resources while accounting for accumulated context transfers.

- **50.5** · [arxiv:2612.06285](extractions/2026-W53/arxiv-2612-06285.md) · [FireAnt: Frugal Inference and Resource-Efficient Agent for On-device Phone Control](https://arxiv.org/abs/2612.06285) · q4c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. FireAnt trains phone agents through lightweight application APIs and transfers their actions to devices through a common interface.

- **50.5** · [arxiv:2612.06553](extractions/2026-W53/arxiv-2612-06553.md) · [Ranking Beyond Retrieval: Bounded Personalization, LLM Reranking and Exact-Name Resolution for Enterprise MCP Tool Discovery](https://arxiv.org/abs/2612.06553) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A production MCP gateway limits personalization and combines model and search rankings to improve first-choice tool accuracy.

- **50.5** · [arxiv:2612.07131](extractions/2026-W53/arxiv-2612-07131.md) · [Multimodal Temporal Alignment for Video In-Context Learning](https://arxiv.org/abs/2612.07131) · q5c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MTA selects video demonstrations by combining query-dependent modality weights with temporal matching of local events.

- **50.5** · [arxiv:2612.07863](extractions/2026-W53/arxiv-2612-07863.md) · [LLMs for Reliable and Robust Emotion Annotations in Financial Corpora](https://arxiv.org/abs/2612.07863) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A two-stage earnings-call annotation study examines how temperature and acoustic information affect the repeatability of emotion labels and explanations.

- **50.5** · [arxiv:2612.07890](extractions/2026-W53/arxiv-2612-07890.md) · [CodeV: Taming Video Generation via Agentic Coding](https://arxiv.org/abs/2612.07890) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. CodeV uses agent-generated scene programs and iterative checks to guide video synthesis under multiple constraints.

- **50.5** · [arxiv:2612.09691](extractions/2026-W53/arxiv-2612-09691.md) · [Despa: Resolving Spatial Collapse in VLMs via Depth-Grounded Geometry](https://arxiv.org/abs/2612.09691) · q3c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Despa combines depth-aware embeddings with new training data and reports stronger metric spatial reasoning on SpaBench.

- **50.5** · [arxiv:2612.09719](extractions/2026-W53/arxiv-2612-09719.md) · [Relaxation times of hidden memory from solvable random walks to language-model agents](https://arxiv.org/abs/2612.09719) · q4c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors connect how long agents need past decisions to the rate at which their influence fades in structured tasks.

- **50.5** · [arxiv:2612.10099](extractions/2026-W53/arxiv-2612-10099.md) · [Effort Reallocation in Self-Verifying LLM Agent Teams](https://arxiv.org/abs/2612.10099) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Assay estimates how premature acceptance shifts effort away from difficult scientific coding tasks.

- **50.5** · [arxiv:2612.10184](extractions/2026-W53/arxiv-2612-10184.md) · [GraphToolBench: Benchmarking LLMs for Sequential Graph Comprehension and Conflict Identification in Tool Learning](https://arxiv.org/abs/2612.10184) · q6c  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. GraphToolBench tests how models reason about tool dependencies and recognize conflicting results.

- **50.5** · [arxiv:2612.10458](extractions/2026-W53/arxiv-2612-10458.md) · [Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?](https://arxiv.org/abs/2612.10458) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Direct agent edits improved simulated robot calibration but failed to elicit two new manipulation behaviors.

- **50.5** · [arxiv:2612.10794](extractions/2026-W53/arxiv-2612-10794.md) · [When Do Agents Go Wrong: A Failure-Centric Evaluation of Agentic Systems](https://arxiv.org/abs/2612.10794) · q8c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Three trajectory measures aim to reveal where errors arise and propagate during agent execution.

- **50.5** · [arxiv:2612.11019](extractions/2026-W53/arxiv-2612-11019.md) · [CATS: Evaluating Agentic LLMs Without Rollouts via Capability-Aware Trajectory Scoring](https://arxiv.org/abs/2612.11019) · q8c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. CATS estimates agent capabilities from next-token ranks in selected teacher trajectories without live rollouts.

- **50.5** · [arxiv:2612.11415](extractions/2026-W53/arxiv-2612-11415.md) · [Chat-First Data Analytics](https://arxiv.org/abs/2612.11415) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A language model interprets analysis requests and selects prevalidated statistical tools that operate locally.

- **50.5** · [arxiv:2612.11906](extractions/2026-W53/arxiv-2612-11906.md) · [LLM Evaluation Discrepancies and How to Prevent Them](https://arxiv.org/abs/2612.11906) · q2c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The authors propose minimum reporting requirements after finding that reproducible scores can measure different tasks under the same benchmark name.

- **50.5** · [arxiv:2612.12419](extractions/2026-W53/arxiv-2612-12419.md) · [A Typestate-Guided Agent with Multi-Dimensional Kernel Knowledge for Cost-Effective Bug Detection](https://arxiv.org/abs/2612.12419) · q3c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A Linux case study reports the review cost and proportion of confirmed findings from an automated software quality assessment.

- **50.5** · [arxiv:2612.12572](extractions/2026-W53/arxiv-2612-12572.md) · [From Generalization to Adaptation: Rolling-Origin Subject-Specific Continual Learning for EEG Foundation Models](https://arxiv.org/abs/2612.12572) · q4c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ROSA adapts pretrained EEG encoders to repeated measurements from one person while preserving chronological evaluation.

- **50.5** · [arxiv:2612.13974](extractions/2026-W53/arxiv-2612-13974.md) · [Choosing the Second Check: Provenance-Guided Verification for AI Agents](https://arxiv.org/abs/2612.13974) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A simulation estimates when execution traces could help select a second agent check more effectively than metadata.

- **50.5** · [arxiv:2612.14219](extractions/2026-W53/arxiv-2612-14219.md) · [TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed](https://arxiv.org/abs/2612.14219) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. TMerge merges isolated agent work by replaying tool calls and selectively repeating model calls.

- **50.5** · [arxiv:2612.15688](extractions/2026-W53/arxiv-2612-15688.md) · [AgentsOS: A Bare-Metal Rust OS Kernel for Multi-Agent Systems](https://arxiv.org/abs/2612.15688) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A Rust kernel organizes execution around agents and reports lower resource use on concurrent tasks and trace replay.

- **50.5** · [arxiv:2612.16746](extractions/2026-W53/arxiv-2612-16746.md) · [From Malware Functions to MITRE ATT&amp;CK Tactics: Evaluating the Capability of Large Language Models](https://arxiv.org/abs/2612.16746) · q5c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study evaluates language models’ consistency and accuracy when assigning threat categories to decompiled functions.

- **50.5** · [arxiv:2612.17271](extractions/2026-W53/arxiv-2612-17271.md) · [Intervened partial replay for multi-turn agent trajectory repair](https://arxiv.org/abs/2612.17271) · q8c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. An offline replay method uses localized feedback from another agent to repair long-running interactions.

- **50.5** · [arxiv:2612.18082](extractions/2026-W53/arxiv-2612-18082.md) · [CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications](https://arxiv.org/abs/2612.18082) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. CAMEL provides open-source infrastructure for building multi-agent systems and studying their scaling behavior.

- **50.5** · [arxiv:2612.18163](extractions/2026-W53/arxiv-2612-18163.md) · [RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving](https://arxiv.org/abs/2612.18163) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. RedRSI-Serve coordinates specialist agents and overlapping validation to optimize serving engines without repeated restarts.

- **50.5** · [arxiv:2612.19110](extractions/2026-W53/arxiv-2612-19110.md) · [Skip-RoPE: understanding long-range genomic interactions using skip-wise training](https://arxiv.org/abs/2612.19110) · q3b  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Skip-RoPE represents long genomic distances across discontinuous inputs while reducing reported training and evaluation costs.

- **50.5** · [arxiv:2612.19199](extractions/2026-W53/arxiv-2612-19199.md) · [GAMBIT: Co-evolutionary Multi-turn Red Teaming of Large Language Models against a Utility-Gated Adaptive Defender](https://arxiv.org/abs/2612.19199) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. GAMBIT finds that replication checks and the choice of benign test set can change assessments of model defenses.

- **50.5** · [arxiv:2612.19882](extractions/2026-W53/arxiv-2612-19882.md) · [AI Agent Governance with Formal Verification](https://arxiv.org/abs/2612.19882) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. TAP translates a verified Lean guard into a runtime plugin and reports full constraint satisfaction across seven SOPBench domains.

- **50.5** · [arxiv:2612.20962](extractions/2026-W53/arxiv-2612-20962.md) · [QVăn-30B: A Unified Bidirectional Vietnamese Speech, Historical Woodblock Vision, and Chu Nôm Cultural Heritage Model](https://arxiv.org/abs/2612.20962) · q8c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. QVăn-30B integrates Vietnamese speech, woodblock recognition and bidirectional historical-script conversion in one model.

- **50.5** · [arxiv:2612.21080](extractions/2026-W53/arxiv-2612-21080.md) · [Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers](https://arxiv.org/abs/2612.21080) · q8c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Onus tests proposed agent changes with paired evaluations and controls to reduce acceptance of chance improvements.

- **50.5** · [arxiv:2612.21321](extractions/2026-W53/arxiv-2612-21321.md) · [Sequential Reasoning in Ophthalmology using Large Language Models](https://arxiv.org/abs/2612.21321) · q2c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Role-structured prompting improved simulated ophthalmology accuracy most for open-weight models while increasing simulated expenditure.

- **50.5** · [arxiv:2612.21501](extractions/2026-W53/arxiv-2612-21501.md) · [Ontology-Guided Memory for Consequence-Aware Visual Task Planning](https://arxiv.org/abs/2612.21501) · q4c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. OntoGAME uses corrected visual attributes and prior outcomes to refine packing plans under breakage and delivery constraints.

- **50.5** · [arxiv:2612.22166](extractions/2026-W53/arxiv-2612-22166.md) · [A Specification-Driven Framework for AI-Assisted Legacy Software Modernization: Understand, Modernize, Validate](https://arxiv.org/abs/2612.22166) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A supervised agent workflow modernized a sizing tool using archived outputs to guide and independently test the replacement.

- **50.5** · [arxiv:2612.22655](extractions/2026-W53/arxiv-2612-22655.md) · [FRAME: Fact-Grounded Reasoning and Arbitration for Multiple Embodied Agents on Edge Devices](https://arxiv.org/abs/2612.22655) · q4c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. FRAME pairs shared memory with scheduling to improve coordination among small on-device agents in simulations and a robot search.

- **50.5** · [arxiv:2612.22765](extractions/2026-W53/arxiv-2612-22765.md) · [Procedural VFX Generation with AI Agents](https://arxiv.org/abs/2612.22765) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. VFXGen converts prompts and reference images into editable After Effects projects through a structured file interface.

- **50.5** · [arxiv:2612.23532](extractions/2026-W53/arxiv-2612-23532.md) · [CoKV: Accelerating Multi-Agent Serving with KV Page Ownership](https://arxiv.org/abs/2612.23532) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. CoKV pools GPU transfer bandwidth to load shared coding-agent context more efficiently.

- **50.5** · [arxiv:2612.25832](extractions/2026-W53/arxiv-2612-25832.md) · [WorldMax: Agentic Long Video Generation from a Code World](https://arxiv.org/abs/2612.25832) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. WorldMax schedules shot generation by shared visible content in a persistent 3D world.

- **50.5** · [arxiv:2612.25975](extractions/2026-W53/arxiv-2612-25975.md) · [LLM-Agent Workflow for Automated Code-Compliant Preliminary Excavation Support Design with Cost-Effective Optimization](https://arxiv.org/abs/2612.25975) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. An ablation suggests that organizing domain knowledge and calculations around agents accounts for much of PIT’s reported reliability.

- **50.5** · [arxiv:2612.27281](extractions/2026-W53/arxiv-2612-27281.md) · [ToolAssist: An Edge-First Function Calling Framework for Large Language Models with Adaptive Cloud Collaboration](https://arxiv.org/abs/2612.27281) · q6a  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ToolAssist uses runtime feedback to decide whether a function call needs cloud assistance.

- **50.5** · [arxiv:2612.28290](extractions/2026-W53/arxiv-2612-28290.md) · [Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis](https://arxiv.org/abs/2612.28290) · q4c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Cirrus-Search uses its own searches to generate harder training tasks and reports gains through two reinforcement learning rounds.

- **50.5** · [arxiv:2612.28703](extractions/2026-W53/arxiv-2612-28703.md) · [LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools](https://arxiv.org/abs/2612.28703) · q8c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The Webstone benchmark checks whether agent browsers return the requested content across eight live-web categories.

- **50.5** · [arxiv:2612.29566](extractions/2026-W53/arxiv-2612-29566.md) · [Specification-Guided Detection of ISA Conformance Bugs in RISC-V Emulators](https://arxiv.org/abs/2612.29566) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. OculusISA examines whether agent assistance improves evaluation of RISC-V emulator conformance.

- **50.5** · [arxiv:2612.29655](extractions/2026-W53/arxiv-2612-29655.md) · [MARCO: Multi-Agent Research-and-Coding for Algorithm Optimization using External Knowledge](https://arxiv.org/abs/2612.29655) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MARCO separates literature research from implementation and benchmarking to optimize GPU compression algorithms.

- **50.5** · [arxiv:2612.29683](extractions/2026-W53/arxiv-2612-29683.md) · [When Signs Give the Orders: A Security Analysis of Tool Hijacking by Indirect Prompt Injection in Agentic Autonomous Driving](https://arxiv.org/abs/2612.29683) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. DriveInject evaluates whether driving agents make justified decisions under misleading environmental information and tests safeguards in text and simulation.

- **50.5** · [arxiv:2612.30482](extractions/2026-W53/arxiv-2612-30482.md) · [Managing Per-Thread State in C++ Across Threading APIs and Implementations: An Experimental Study and Guidelines](https://arxiv.org/abs/2612.30482) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study converts C++ threading experiments into coding-agent guidance and reports a tradeoff between correctness and token use.

- **50.5** · [arxiv:2612.33349](extractions/2026-W53/arxiv-2612-33349.md) · [Invisible Script: Language Identification Systems Do Not Recognise Hausa Written in Ajami](https://arxiv.org/abs/2612.33349) · q5c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study documents poor Hausa Ajami recognition and tests how adding a label and aligning encodings change manuscript recall.

- **50.5** · [arxiv:2612.33868](extractions/2026-W53/arxiv-2612-33868.md) · [Multi-agent co-design of numerical algorithms and scientific software](https://arxiv.org/abs/2612.33868) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. ATLAS coordinates algorithm design, implementation and verification for specialized scientific simulations.

- **50.5** · [arxiv:2612.35721](extractions/2026-W53/arxiv-2612-35721.md) · [Not All Safety Failures Are Alike: Dissecting Cross-Lingual Refusal Behavior](https://arxiv.org/abs/2612.35721) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Qwen and Llama both refused less in Hindi than in English, yet Llama complied with harmful requests 1.9 times as often as Qwen in Hindi.

- **50.5** · [arxiv:2612.35873](extractions/2026-W53/arxiv-2612-35873.md) · [Chain-of-Thought Controllability Evaluations are Underelicited](https://arxiv.org/abs/2612.35873) · q5c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. The study finds that measured control over reasoning traces depends on evaluation design, with implications for monitoring reliability.

- **50.5** · [arxiv:2612.35942](extractions/2026-W53/arxiv-2612-35942.md) · [Quiet Multi-Agent Systems via Predictive World Modeling and Selective Communications](https://arxiv.org/abs/2612.35942) · q7c  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. QMAS aims to coordinate agents with selective communication guided by uncertainty about predicted world states.

- **50.5** · [arxiv:2612.36424](extractions/2026-W53/arxiv-2612-36424.md) · [Does One Prompt Represent a Physical Scenario? Physics Evaluation through Prompt Sets](https://arxiv.org/abs/2612.36424) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Using several equivalent descriptions per scenario made video physics scores and model rankings more stable in two benchmarks.

- **50.5** · [arxiv:2612.37536](extractions/2026-W53/arxiv-2612-37536.md) · [Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](https://arxiv.org/abs/2612.37536) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. MemoraX trains dedicated memory writers and tests how shorter records affect later answers.

- **50.5** · [arxiv:2612.37620](extractions/2026-W53/arxiv-2612-37620.md) · [Quality- and Difficulty-Aware Data Selection for Multilingual Extraction](https://arxiv.org/abs/2612.37620) · q5c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Selecting translated training examples for both label accuracy and difficulty improved multilingual extraction in eight datasets.

- **50.5** · [arxiv:2612.37843](extractions/2026-W53/arxiv-2612-37843.md) · [RevLLM: Training LLMs as Judges for Web-Scale Search Relevance](https://arxiv.org/abs/2612.37843) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. RevLLM trains a web search judge on model-generated labels before refining it on difficult examples scored by humans.

- **50.5** · [arxiv:2612.37896](extractions/2026-W53/arxiv-2612-37896.md) · [Tracing Sustainability in ARchitectures](https://arxiv.org/abs/2612.37896) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. TSAR traces software sustainability concerns from issue reports to architectural changes and signs of decay.

- **50.5** · [arxiv:2612.38033](extractions/2026-W53/arxiv-2612-38033.md) · [Beyond Markup: Interactivity-Aware DOM Filtering for LLM-Based Web Agents](https://arxiv.org/abs/2612.38033) · q3c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Filtering hidden or unusable DOM elements more than halved snapshot size while largely preserving web agent success.

- **50.5** · [arxiv:2612.38286](extractions/2026-W53/arxiv-2612-38286.md) · [Towards Optimal Rule-Compliant Legal Decisions: Pairing Large Language Models with Numerical Solvers](https://arxiv.org/abs/2612.38286) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A language model translated legal briefs into constraints so an exact solver could allocate limited budgets.

- **50.5** · [arxiv:2612.38314](extractions/2026-W53/arxiv-2612-38314.md) · [Pruning Control for AI Swarms](https://arxiv.org/abs/2612.38314) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A stochastic model examines how external auditing and selective pruning could improve agent swarm safety.

- **50.5** · [arxiv:2612.40565](extractions/2026-W53/arxiv-2612-40565.md) · [MAC-Nav: Multi-Agent Collaborative Navigation via Text-Based Reasoning Trace Sharing](https://arxiv.org/abs/2612.40565) · q7c  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. MAC-Nav uses concise messages between navigating agents, improving simulated success while increasing steps to completion.

- **50.5** · [arxiv:2612.41935](extractions/2026-W53/arxiv-2612-41935.md) · [Engram: Verified Shared Memory and Cost-Accounted Reuse for AI Agents](https://arxiv.org/abs/2612.41935) · q4c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Engram tracks whether reusing verified engineering findings saves enough work to cover memory overhead.

- **50.5** · [arxiv:2612.42662](extractions/2026-W53/arxiv-2612-42662.md) · [Verified, but Maintainable? Measuring Repair Cost in Agentic Proof Engineering](https://arxiv.org/abs/2612.42662) · q8c  
  No benchmark size established from abstract. Partial overlap. Main result concerns a different intervention or application. ProofGAUGE measures how much future repair work agent-generated proofs require after controlled changes.

- **50.5** · [arxiv:2612.43316](extractions/2026-W53/arxiv-2612-43316.md) · [Who Watches the Trader? A Control Architecture and Factorial Simulation for LLM/Agentic AI Safety in Financial Decision-Making](https://arxiv.org/abs/2612.43316) · q8c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A factorial simulation quantifies both the downside protection and foregone returns of a proposed financial agent control architecture.

- **50.5** · [arxiv:2612.44183](extractions/2026-W53/arxiv-2612-44183.md) · [InfiniSense: Delivering the Visual Evidence a Question Names in Long-Term Multimodal Memory](https://arxiv.org/abs/2612.44183) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. InfiniSense retrieves specific past images and supplies enlarged details for questions about long-term visual memory.

- **50.5** · [arxiv:2612.44382](extractions/2026-W53/arxiv-2612-44382.md) · [PolySync: LLM-Agent-Driven Polypropylene Scheduling System](https://arxiv.org/abs/2612.44382) · q7c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. PolySync separates natural language scheduling requests from fixed optimization and regulatory checks in polypropylene production.

- **50.5** · [arxiv:2612.44536](extractions/2026-W53/arxiv-2612-44536.md) · [QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement](https://arxiv.org/abs/2612.44536) · q4c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. QCover generates local questions to repair missing or incorrect facts using a knowledge base and its source corpus.

- **50.5** · [arxiv:2612.44623](extractions/2026-W53/arxiv-2612-44623.md) · [Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution](https://arxiv.org/abs/2612.44623) · q1c  
  Named evaluation set not established in method abstract. Partial overlap. Main result concerns a different intervention or application. AgentGo targets specific paths through natural-language directives and finds that 56.5% of execution violations occurred on paths agents followed correctly.

- **50.5** · [arxiv:2612.44806](extractions/2026-W53/arxiv-2612-44806.md) · [Pair-IQA: Reference-based Image Quality Assessment via Guided Inspection](https://arxiv.org/abs/2612.44806) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Pair-IQA has a model inspect uncertain local differences before finalizing its image-quality preference.

- **50.5** · [arxiv:2612.46119](extractions/2026-W53/arxiv-2612-46119.md) · [Same Checkpoints, Opposite Conclusions: How Evaluation Choices Shape Measured Evidence Use Across Post-Training](https://arxiv.org/abs/2612.46119) · q2c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. Template choice and truncation changed even the direction of measured post-training effects on repeating false passage answers.

- **50.5** · [arxiv:2612.47195](extractions/2026-W53/arxiv-2612-47195.md) · [The Icosahedron Experiment: LLM Pair Programming](https://arxiv.org/abs/2612.47195) · q1c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. One developer explored whether breaking D20 programming tasks into small, tested steps helps language models produce reliable code.

- **50.5** · [arxiv:2612.47968](extractions/2026-W53/arxiv-2612-47968.md) · [Tool Calling and Abstention in Bangla, English, and Banglish: Prompting and Parameter-Efficient Fine-Tuning](https://arxiv.org/abs/2612.47968) · q6c  
  Borderline relevance under the weighted threshold. Partial overlap. Main result concerns a different intervention or application. A multilingual tool-use study reports large gains from adapters on templated requests while leaving transfer to independently written requests open.

## Abstract missing

- **Unscored** · [PMID:42880452](extractions/2026-W53/pmid-42880452.md) · [Comment on "Comparing the performance of conversational artificial intelligence models in answering patient questions about dental implants".](https://pubmed.ncbi.nlm.nih.gov/42880452/) · q1a, q1b  
  No abstract available to establish comparison, evidence and relevance.

- **Unscored** · [PMID:42956551](extractions/2026-W53/pmid-42956551.md) · [Evaluating LLM-based prognostication in intracerebral hemorrhage: Prompting and clinician benchmarking.](https://pubmed.ncbi.nlm.nih.gov/42956551/) · q5a, q5c  
  No abstract available to establish comparison, evidence and relevance.

- **Unscored** · [PMID:43034757](extractions/2026-W53/pmid-43034757.md) · [The art of the prompt: Why prompt engineering matters for the future of traditional, complementary, and integrative health.](https://pubmed.ncbi.nlm.nih.gov/43034757/) · q1b  
  No abstract available to establish comparison, evidence and relevance.

- **Unscored** · [PMID:43065327](extractions/2026-W53/pmid-43065327.md) · [Comment on 'Large language model prompt engineering for medical education: A practical guide for the Australian and New Zealand College of Anaesthetists Final Examination'.](https://pubmed.ncbi.nlm.nih.gov/43065327/) · q1b  
  No abstract available to establish comparison, evidence and relevance.

- **Unscored** · [PMID:43100038](extractions/2026-W53/pmid-43100038.md) · [Reply to 'Comment on "Large language model prompt engineering for medical education: A practical guide for the Australian and New Zealand College of Anaesthetists Final Examination"'.](https://pubmed.ncbi.nlm.nih.gov/43100038/) · q1b  
  No abstract available to establish comparison, evidence and relevance.
