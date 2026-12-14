# Prior work (Phase 0)

Searched 2026-12-14 for "MedAgentBench reinforcement learning", plus RL on FHIR/EHR agents. Two papers are directly relevant. The abstracts below are quoted as published; I haven't read the full papers yet.

## 1. World Feedback for Clinical Agents: Diagnosing RL in FHIR Environments
Mantravadi, Rajgarhia, Desikan, Mukherji. arXiv [2607.01470](https://arxiv.org/abs/2607.01470), July 2026.

> Clinical protocol-execution tasks -- checking a lab value, applying a threshold, placing a correctly structured FHIR order -- are natural candidates for RL from world feedback: once clinical SMEs encode decision logic into a verifier, that verifier grades unlimited rollouts without per-episode annotation. But applying RL requires a sound feedback channel and sufficient base capability. We audit MedAgentBench v1/v2, find a 41.7% silent-finish ceiling that makes inaction the RL dominant strategy, and construct MedAgentBench-v3 (MAB-v3) (508 tasks, 8.9% ceiling). Training Qwen3-8B exposes two structural barriers: a capability ceiling (10/20 task types have 0% base performance, zero gradient) and a format-knowledge barrier (3/20 types require exact clinical codes undiscoverable by exploration). Pure RL reaches 18.2% pass@1 vs. 34.1% for rule-based SFT; the 15.9 pp gap is attributable entirely to these barriers. A decision/format-knowledge/lookup taxonomy predicts RL learnability and prescribes the fix: SFT to inject codes, RL to learn conditionals.

**Why it matters:** it's almost the same project (Qwen3-8B, RL, MedAgentBench). Its "silent-finish ceiling" is the task 5 problem from [02-first-run.md](02-first-run.md), measured across the whole benchmark: up to 41.7% of v1/v2 tasks pass if the agent does nothing. So scores on the 300 official tasks are inflated, and MAB-v3 may be the better test set.

## 2. Reinforcement Learning for Tool-Calling Agents in FHIR
Knorr, Müller, Bremer, Schweingruber. arXiv [2605.14126](https://arxiv.org/abs/2605.14126), May 2026.

> Fast Healthcare Interoperability Resources (FHIR) is the dominant standard for interoperable exchange of healthcare data. In FHIR, electronic health records form a directed graph of resources. Answering clinically meaningful questions over FHIR requires agents to perform multi-step reasoning, filtering, and aggregation across multiple resource types. Prior work shows that even tool-augmented LLM agents (retrieval, code execution, multi-turn planning) often select the wrong resources or violate traversal constraints. We study this problem in the context of FHIR-AgentBench, a benchmark for realistic question answering over real-world hospital data, and frame reasoning on FHIR as a sequential decision-making problem over a queryable structured graph. We implement a multi-turn CodeAct agent and post-train it with reinforcement learning using a custom harness and tools. A LLM Judge provides execution-grounded rewards. Compared to prompt-based, closed-model baselines, RL post-training improves performance while enforcing data-integrity constraints. Empirically, our approach improves answer correctness from 50% (o4-mini) to 77% on FHIR-AgentBench using a smaller and cheaper Qwen3-8B model. We present an end-to-end post-training pipeline (environment building, harness construction, model training and custom evaluation) that reliably improves multi-turn reasoning over structured clinical graphs.

**Why it matters:** RL on FHIR with Qwen3-8B, but on a different benchmark (question answering over real hospital data, no write actions), and with an LLM judge as the reward instead of code-checked answers.

## Questions to answer while reading paper 1
- [ ] Did they train SFT first and then RL, or only each one separately?
- [ ] Did they penalize unsafe writes?
- [ ] Did they compare cost per task against frontier models?
- [ ] What patients were the training tasks built on: new ones, or the benchmark's own?
- [ ] Which model sizes did they test (only 8B, or also 4B)?
- [ ] Are MAB-v3 and their code public?

## The gap (one sentence)
What this project adds that paper 1 doesn't:

> _to write after reading paper 1_
