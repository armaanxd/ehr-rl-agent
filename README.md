# EHR RL Agent

Training a small open model (4–8B) with reinforcement learning (GRPO + LoRA) to act as an agent in a FHIR-based electronic health record, evaluated on [MedAgentBench](https://arxiv.org/abs/2501.14654), and compared against frontier models.

## Plan
1. **Research** (current): benchmark, FHIR, agent evaluation, LoRA, RL foundations, GRPO, prior work
2. **Baseline**: run MedAgentBench locally, score off-the-shelf models
3. **SFT warm-start**: distil successful trajectories into the small model
4. **GRPO**: multi-turn RL with verifiable rewards from a FHIR task generator (no training on the 300 benchmark tasks or their patients)
5. **Eval**: held-out MedAgentBench with confidence intervals, plus an error analysis

## Status
Studying, Module 1 of 7 (the benchmark itself). Notes are in [`notes/`](notes/).
