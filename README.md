<div align="center">

# Awesome Lifelong Agents

A curated reading map of lifelong LLM agents: experience, memory, skills, and evaluation.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Checks](https://github.com/logicwu0/awesome-lifelong-agents/actions/workflows/check.yml/badge.svg)](https://github.com/logicwu0/awesome-lifelong-agents/actions/workflows/check.yml)
[![Stars](https://img.shields.io/github/stars/logicwu0/awesome-lifelong-agents?style=flat)](https://github.com/logicwu0/awesome-lifelong-agents/stargazers)

[English](README.md) · [简体中文](README.zh-CN.md) · [Contribute](CONTRIBUTING.md)

</div>

## About

How agents retain, reuse and update capabilities across tasks and time—not a tutorial on building agents.
Current selection: 50 papers, including surveys, benchmarks and explicitly labeled related methods.
Latest batch source review: 2026-12-23 (earlier entries reviewed on 2026-10-18, 2026-10-24, 2026-10-25, 2026-10-29, 2026-12-13 and 2026-12-18). This is a manually maintained starting point, not an exhaustive survey.
We have not reproduced the reported experiments. The Awesome badge denotes list style, not endorsement or inclusion in the central Awesome directory.

“Parameter updates” describes the method, not provider-side model version changes. No does not mean zero inference cost.
Years are first arXiv submission years, not conference years. Check each paper for the exact persistence and evaluation setting.

## Contents

- [Surveys and roadmaps](#surveys)
- [Experience and reflection](#experience)
- [Long-term memory](#memory)
- [Skills and adaptation](#skills)
- [Continual training and parameter adaptation](#training)
- [Benchmarks and evaluation](#evaluation)
- [Safety and capability preservation](#safety)
- [Related methods and boundaries](#related)
- [Evaluation checklist](#evaluation-checklist)
- [Related resources](#resources)
- [Star History](#star-history)

<a id="surveys"></a>

## Surveys and roadmaps

| Paper | Year | Parameter updates | Retained state / type | Why read it / boundary |
| --- | --- | --- | --- | --- |
| [Lifelong Learning of Large Language Model based Agents: A Roadmap](https://arxiv.org/abs/2501.07278) | 2025 | Survey | Survey | Organizes lifelong agents around perception, memory and action; a starting map, not an executable algorithm. |
| [Continual Learning of Large Language Models: A Comprehensive Survey](https://arxiv.org/abs/2404.16789) | 2024 | Survey | Model-level learning taxonomy | Separates continual pre-training, domain adaptation and fine-tuning; useful model-level background, not exclusively an agent survey. |

<a id="experience"></a>

## Experience and reflection

| Paper | Year | Parameter updates | Retained state / type | Why read it / boundary |
| --- | --- | --- | --- | --- |
| [ExpeL: LLM Agents Are Experiential Learners](https://arxiv.org/abs/2308.10144) | 2023 | No | Insights / experiences | Extracts reusable insights from collected experience for subsequent tasks without fine-tuning the agent LLM. |
| [ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory](https://arxiv.org/abs/2509.25140) | 2025 | No | Reasoning memory | Distills reasoning lessons from successful and failed experiences for later retrieval. |
| [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) | 2023 | No | Reflective text | Uses feedback and episodic reflections across trials; repeated attempts alone do not establish lifelong transfer. |
| [CLIN: A Continually Learning Language Agent for Rapid Task Adaptation and Generalization](https://arxiv.org/abs/2310.10134) | 2023 | No | Causal textual memory | Updates causal memory after trials and tests transfer across ScienceWorld tasks and environments; findings are specific to the reported settings. |
| [LifeMem: Enabling Lifelong Experience Reuse for LLM Agents](https://arxiv.org/abs/2609.12655) | 2026 | No — memory updates | Workflow clusters / textual skills | Clusters trajectories by workflow and extracts reusable skills for cross-environment retrieval; task order and trajectory-collection cost matter, and gains are not uniform across tasks. |
| [Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution](https://arxiv.org/abs/2512.10696) | 2025 | No — memory updates | Procedures / reuse statistics | [ReMe](https://github.com/agentscope-ai/ReMe) extracts lessons from successes and failures, adapts them to new tasks and prunes frequently recalled lessons with low utility. Pruning depends on reliable outcome feedback. |
| [REM: What to Store, When to Recall, What to Forget in Experience Memory for Coding Agents](https://arxiv.org/abs/2610.27377) | 2026 | No — context updates | Phase summaries / implementation records | REM starts with a summary and shows past edits once, after a validation failure. It removes the details from context, not storage; the test case is repository bug fixing. |

<a id="memory"></a>

## Long-term memory

| Paper | Year | Parameter updates | Retained state / type | Why read it / boundary |
| --- | --- | --- | --- | --- |
| [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) | 2023 | No | Observations / reflections | Retrieves observations and synthesized reflections to guide simulated behavior; related memory architecture, not a forgetting benchmark. |
| [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413) | 2025 | No | Conversation memories | Extracts and manages conversational memories; memory quality is not by itself proof of continual skill learning. |
| [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110) | 2025 | No | Linked notes / evolving attributes | Builds and revises linked memory notes; adaptive memory organization is not itself proof of lifelong skill retention. |
| [Scaling Teams or Scaling Time? Memory Enabled Lifelong Learning in LLM Multi-Agent Systems](https://arxiv.org/abs/2604.03295) | 2026 | Not specified in abstract | Multi-agent experience memory | LLMA-Mem studies memory topologies and team-size/cost trade-offs across sequential tasks; the abstract does not establish whether every component is training-free. |
| [From RAG to Memory: Non-Parametric Continual Learning for Large Language Models](https://arxiv.org/abs/2502.14802) | 2025 | No — non-parametric memory | Passages / retrieval graph | HippoRAG 2 combines passage integration, graph retrieval and online LLM use; knowledge-retrieval gains are not evidence of continual tool-skill acquisition. |
| [MemoryBank: Enhancing Large Language Models with Long-Term Memory](https://arxiv.org/abs/2305.10250) | 2023 | Memory updates; chatbot also fine-tuned | Conversation memory / user summaries | Uses retrieval and time-sensitive memory retention; distinguish the memory mechanism from SiliconFriend fine-tuning, and conversation evaluation from lifelong task learning. |
| [Memory-R1: Enhancing Large Language Model Agents to Manage and Utilize Memories via Reinforcement Learning](https://arxiv.org/abs/2508.19828) | 2025 | Yes — RL for both agents | Memory bank / manager and reader policies | Memory-R1 trains one agent to edit or leave memories unchanged and another to select evidence for answers. Its conversation benchmarks test recall and reasoning, not retention of tool skills. |
| [Mem-α: Learning Memory Construction via Reinforcement Learning](https://arxiv.org/abs/2509.25911) | 2025 | Yes — RL for memory construction | Learned policy / core, episodic and semantic memory | Mem-α rewards the agent for answering questions after processing a sequence of inputs. The reward tests what it stored for later questions, not whether it can transfer a procedure to a new task. |
| [T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory](https://arxiv.org/abs/2612.34037) | 2026 | No — versioned memory | Fact versions / source events | T-MEM tracks whether new facts confirm, coexist with or replace old ones. Its conversation tests measure current-state recall, not whether agents can revise outdated skills. |
| [RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory](https://arxiv.org/abs/2612.34253) | 2026 | No — retrieval module | Key-to-session index | RepeatMem expands the search to sessions matching the query’s scope before merging results with the original retriever. Count the cost of indexing each new session as well as query time. |
| [Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction](https://arxiv.org/abs/2611.10439) | 2026 | No — memory updates | Lessons scoped to user-agent pair, user, agent or global | MixUA distills independent user-agent trajectories into lessons and decides who may reuse each one, by benefit and by what it discloses. The main results use five users and seven agents, so check scope assignment before assuming it holds for larger groups. |

<a id="skills"></a>

## Skills and adaptation

| Paper | Year | Parameter updates | Retained state / type | Why read it / boundary |
| --- | --- | --- | --- | --- |
| [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291) | 2023 | No | Executable skill library | Combines an automatic curriculum, feedback and a reusable code skill library in Minecraft. |
| [SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills](https://arxiv.org/abs/2504.07079) | 2025 | No | Reusable web APIs | Practices website interactions to synthesize reusable APIs; evaluate transfer and robustness separately from performance on practiced websites. |
| [Learning from Research: Toward Lifelong Agent Harness Evolution](https://arxiv.org/abs/2609.40169) | 2026 | No — backbone fixed | Agent harness code | ScholarEvolve uses research literature to guide changes to tool-use, memory and execution software; evaluate search cost and held-out generalization, not only optimized-task scores. |
| [Agent Workflow Memory](https://arxiv.org/abs/2409.07429) | 2024 | No — workflow memory updates | Reusable textual workflows | Abstracts action trajectories into routines for later web tasks; distinguish offline induction from online accumulation and account for errors in the success evaluator. |
| [HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing](https://arxiv.org/abs/2612.16328) | 2026 | No | Component pool / routing evidence | Selects an executor and components per task, then validates changes between rounds. Separate gains on first encounters from improvements on repeated tasks. |
| [From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses](https://arxiv.org/abs/2612.33053) | 2026 | No — backbone fixed | Behavioral rubrics / implementation history | RHE turns execution failures into behavioral requirements that can guide changes to prompts, tools or middleware. Check whether edits selected on familiar tasks transfer to held-out ones. |

<a id="training"></a>

## Continual training and parameter adaptation

| Paper | Year | Parameter updates | Retained state / type | Why read it / boundary |
| --- | --- | --- | --- | --- |
| [Learning While Acting: A Skill-Enhanced Test-Time Co-Evolution Framework for Online Lifelong Learning Agents](https://arxiv.org/abs/2606.04815) | 2026 | Yes — RL / online policy updates | Skills / policy parameters | LifeSkill couples verifier-guided skill learning with online parameter internalization; account for verifier and training costs, not only inference tokens. |
| [Towards Practical Tool Usage for Continually Learning LLMs](https://arxiv.org/abs/2404.09339) | 2024 | Yes — continual fine-tuning | Tool-use model parameters / replay data | Studies continual learning with tools using synthetic and aggregated NLP tasks, including replay baselines; this is not a full benchmark of arbitrary real-world API evolution. |
| [Harness-Model Collaboration for Long-Horizon Continual Learning](https://arxiv.org/abs/2610.34724) | 2026 | Yes — LoRA / behavioral cloning | Experience cards / adapter / replay trajectories | HaMo combines retrievable strategies with experience-conditioned training and replay; count expert-trajectory and adaptation costs, and interpret transfer within the evaluated web-task settings. |
| [Sleep-Time Training: From Deployment Experience to Persistent Agent Improvement](https://arxiv.org/abs/2611.39784) | 2026 | Yes — supervised fine-tuning / RL | Policy parameters | Reconstructs verified demonstrations and pairs flawed trajectories with repairs for training between sessions. Check whether the environment can verify those demonstrations. |

<a id="evaluation"></a>

## Benchmarks and evaluation

| Paper | Year | Parameter updates | Retained state / type | Why read it / boundary |
| --- | --- | --- | --- | --- |
| [LifelongAgentBench: Evaluating LLM Agents as Lifelong Learners](https://arxiv.org/abs/2505.11942) | 2025 | N/A | Evaluation protocol | A benchmark for assessing LLM agents as lifelong learners; inspect the task sequence and allowed persistent state before comparing methods. |
| [Evaluating Very Long-Term Conversational Memory of LLM Agents](https://arxiv.org/abs/2402.17753) | 2024 | N/A | Evaluation protocol | Introduces LoCoMo for long-term conversational memory evaluation; complementary to, not interchangeable with, lifelong task evaluation. |
| [SWE-Bench-CL: Continual Learning for Coding Agents](https://arxiv.org/abs/2507.00014) | 2025 | N/A | Chronological coding benchmark | Sequences software issues chronologically to study experience accumulation and forgetting; repository versions and leakage controls matter. |
| [LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813) | 2024 | N/A | Long-term chat evaluation | Tests extraction, multi-session and temporal reasoning, knowledge updates and abstention; chat-memory accuracy does not measure tool-skill acquisition. |
| [Continual Learning Bench: Evaluating Frontier AI Systems in Real-World Stateful Environments](https://arxiv.org/abs/2606.05661) | 2026 | N/A | Stateful evaluation / gain metric | Evaluates sequential experience across six domains with a gain metric separating learning from initial capability; compare matched budgets and state-retention rules. |
| [SkillLearnBench: Benchmarking Continual Learning Methods for Agent Skill Generation on Real-World Tasks](https://arxiv.org/abs/2604.20087) | 2026 | N/A | Skill-learning evaluation | Evaluates generated skills, execution trajectories and outcomes on 20 tasks; distinguish external feedback from self-feedback and do not assume gains generalize beyond the task set. |
| [Continual Learning Exam: Benchmarking Long-Horizon RSI and Experiential Learning in LLM Agents](https://arxiv.org/abs/2610.33956) | 2026 | N/A — evaluated models fixed | Five-level task ladders / persistent harness state | CLE evaluates sequential professional tasks with retained external state; distinguish cross-task reuse from feedback-assisted revision, and account for gated progression and automated grading. |
| [DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](https://arxiv.org/abs/2612.10884) | 2026 | N/A | Long task streams / repeated attempts | Contrasts transfer across related tasks with retries on the same task. External memory reduced exploration cost without consistently raising success rates across runs. |
| [Δτ-Bench: Pushing Agents Toward a Moving Capability](https://arxiv.org/abs/2610.34238) | 2026 | N/A | Evolving tool ecosystem | Tests whether agents revise procedures when tools disappear or better alternatives emerge. The six simulated stages preserve task feasibility, unlike some real outages. |
| [AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory](https://arxiv.org/abs/2612.33038) | 2026 | N/A | Deletion granularity / collateral loss | AgentForgetBench holds deletion proposals fixed and varies the unit removed: a fact, a message or a group. Measure both stale facts removed and valid facts lost; no unit wins everywhere. |
| [QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce](https://arxiv.org/abs/2612.33267) | 2026 | N/A | Query-specific preference evidence | QMemBench checks whether recalled shopping preferences match both order history and the current request. It scores the memory supplied to the agent, not the quality of the final purchase decision. |

<a id="safety"></a>

## Safety and capability preservation

These entries cover risks of persistent state and degradation of prior capabilities, not plug-in safety guarantees.

| Paper | Year | Parameter updates | Retained state / type | Why read it / boundary |
| --- | --- | --- | --- | --- |
| [Memory Injection Attacks on LLM Agents via Query-Only Interaction](https://arxiv.org/abs/2503.03704) | 2025 | N/A — security study | Poisoned persistent memory | MINJA studies how query interactions can corrupt retained memory without direct store access; threat-model evidence, not a learning algorithm. Earlier title: A Practical Memory Injection Attack against LLM Agents. |
| [Memory Poisoning Attack and Defense on Memory Based LLM-Agents](https://arxiv.org/abs/2601.05504) | 2026 | N/A — security study | Memory trust / sanitization | Studies memory poisoning and defenses in EHR agents under different memory and retrieval conditions; reported defenses require threshold calibration and are not general safety guarantees. |
| [Do Self-Evolving Agents Forget? Capability Degradation and Preservation in Lifelong LLM Agent Adaptation](https://arxiv.org/abs/2605.09315) | 2026 | Varies by evolution channel | Workflows / skills / weights / memory | Examines capability erosion across four evolution channels and proposes Capability-Preserving Evolution; track retained capabilities as well as adaptation gains. |
| [Auditing Self-Evolution in Financial Agents: Capability Gains, Security Drift, and Execution-Interface Mismatch](https://arxiv.org/abs/2608.17684) | 2026 | N/A — security audit | Evolved skills / workflows / memories | Audits utility, injection exposure and unauthorized state changes in simulated banking; results depend on the threat model and executor compatibility, not just aggregate task success. |
| [Are Self-Evolving Agents Continual Learners?](https://arxiv.org/abs/2610.25858) | 2026 | No — frozen models | Prompts / memory / skills | Compares ReasoningBank, GEPA and Meta-Harness on four shifting task streams. Aggregate gains can hide losses on earlier tasks after shared instructions change. |
| [How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior](https://arxiv.org/abs/2505.16067) | 2025 | Memory edits; one judge fine-tuned | Past executions / quality labels | Studies when agents copy misleading examples and uses later task outcomes to assess stored runs. Even a correct execution can be a poor example for a similar request. |
| [When Continual Learning Moves to Memory: A Study of Experience Reuse in LLM Agents](https://arxiv.org/abs/2604.27003) | 2026 | No — frozen backbone | Retrieval keys / trajectories or insights | Varies how agents store and retrieve experience in ALFWorld and BabyAI. With limited context, finer indexing can help new tasks while making older ones harder to solve. |

<a id="related"></a>

## Related methods and boundaries

| Paper | Year | Parameter updates | Retained state / type | Why read it / boundary |
| --- | --- | --- | --- | --- |
| [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) | 2023 | No | Within-task feedback | Iteratively refines an answer using self-feedback; listed as a related mechanism, not evidence of cross-task lifelong learning. |
| [Learning to Prompt for Continual Learning](https://arxiv.org/abs/2112.08654) | 2021 | Prompts / keys / head | Learned parameters | Vision continual-learning background: trains soft prompts with a frozen backbone, not text-prompt retrieval in an LLM agent. |
| [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs](https://arxiv.org/abs/2307.16789) | 2023 | Yes — supervised fine-tuning | Tool-use model parameters | A tool-use data, training and evaluation framework; offline tool learning is not by itself continual adaptation to changing APIs. |

<a id="evaluation-checklist"></a>

## Evaluation checklist

- Specify task order, train/test separation and whether test answers can enter memory.
- Compare no-persistence, persistent-memory and shuffled-memory baselines with matched models and budgets.
- Measure new-task gains, old-task degradation, tokens, latency and storage.
- Distinguish repeated attempts, cross-task transfer and long-term distribution shifts; do not compare scores across incompatible protocols.
- Record model versions, prompts, seeds where supported and uncertainty; check propagation of erroneous or malicious memories.

<a id="resources"></a>

## Related resources

- [Lifelong LLM Agent Roadmap](https://github.com/qianlima-lab/awesome-lifelong-llm-agent) — Related survey companion and a useful research map.
- [LifelongAgentBench](https://github.com/caixd-220529/LifelongAgentBench) — Benchmark implementation.
- [AgentFoundry](https://github.com/logicwu0/AgentFoundry) — Our separate algorithm-toolkit scaffold, not a completed reproduction of the listed papers.

## Contributing and maintenance

Suggestions and corrections are welcome via issues and PRs; see [CONTRIBUTING.md](CONTRIBUTING.md).
No fixed update cadence is promised. Next priorities: adaptation to changing tools, verified official code links and deeper full-text method checks.

## Template and license

Structure adapted from [jthegedus/awesome-list-template](https://github.com/jthegedus/awesome-list-template) (CC0).
Entries and notes are independently curated. Original repository content is released under [CC0 1.0](LICENSE).
Linked papers, software and trademarks retain their own terms; this list is not affiliated with their authors or projects.

<a id="star-history"></a>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=logicwu0/awesome-lifelong-agents&type=Date)](https://www.star-history.com/#logicwu0/awesome-lifelong-agents&Date)

Chart provided by the third-party Star History service. New repositories may have no data; caching or rate limits can affect display. No GitHub token is committed.
