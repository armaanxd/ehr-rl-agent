# EHR RL Agent

Training a small open model (4–8B) with reinforcement learning (GRPO + LoRA) to act as an agent in a FHIR-based electronic health record, evaluated on [MedAgentBench](https://arxiv.org/abs/2501.14654), and compared against frontier models.

## Target result
Decided 2026-12-14. **X**, **Y** and **Z** are placeholders until the runs are done.

- **Headline:** a 4B open model trained with SFT and then GRPO on generated tasks scores **X%** on the 300 official MedAgentBench tasks, which it never trained on, against **Y%** for frontier models, at **Z× lower cost per task**, with fewer unsafe writes.
- **Evidence (ablations):** on the 4B model, GRPO on top of SFT lifts the score from **X% to Y%**, and the safety penalty cuts unsafe writes by **Z%** without lowering accuracy.

This fixes what gets measured for every model: success rate on all 300 tasks with confidence intervals, cost per task, and the number of unsafe writes (FHIR POSTs that shouldn't have happened).

The models compared:
- Qwen3 4B as the base model
- the base model after SFT
- the base model after SFT and then GRPO, with and without the safety penalty
- two frontier models

If RL adds nothing over SFT after two reward redesigns, the write-up reports that negative result with its ablations.

## Plan
1. **Research** (current): benchmark, FHIR, agent evaluation, LoRA, RL foundations, GRPO, prior work
2. **Baseline**: run MedAgentBench locally, score off-the-shelf models
3. **SFT warm-start**: distil successful trajectories into the small model
4. **GRPO**: multi-turn RL with verifiable rewards from a FHIR task generator (no training on the 300 benchmark tasks or their patients)
5. **Eval**: held-out MedAgentBench with confidence intervals, plus an error analysis

## Status
Studying, Module 1 of 7 (the benchmark itself). Notes are in [`notes/`](notes/).
