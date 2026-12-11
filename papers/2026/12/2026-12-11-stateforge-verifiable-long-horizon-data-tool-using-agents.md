---
title: "StateForge: Synthesizing Verifiable Long-Horizon Data for Tool-Using Agents via State-Change Supervision"
authors: ["Wenlong Fei", "Gangtao Xin", "Chengyu Shen", "Jiawei Li", "Yedi Hu", "Jingren Zhang", "Hao Jiang", "Chong Chen", "Yang Gao"]
date: 2026-11-27
arxiv_id: "2611.38108v1"
url: "http://arxiv.org/abs/2611.38108v1"
score: 0.83
topics: [agentic RL, RL training, tool use, agentic, LLM agent, GRPO]
status: unread
---

# StateForge: Synthesizing Verifiable Long-Horizon Data for Tool-Using Agents via State-Change Supervision

## Summary

StateForge unifies training data synthesis, SFT, and RL for tool-using agents via state-change supervision: environments expose explicit state spaces and tool APIs; executing dependency-guided workflows produces reachable state-change targets that ground task synthesis and consistency checks. RL rewards credit required state changes and penalise unintended modifications, with three trajectory synthesis modes (Direct, Progressive, Recovery) all targeting the same state transition. A 4B model trained on StateForge's 544 environments and 1,697 tasks (avg 69 tool calls/task) achieves 91.17% macro-avg on τ²-Bench, 43.33% on DeepPlanning Shopping, and 27.25% on BFCL-v3 Multi-Turn.

## Key Contributions

- State-change supervision framework: executable environments with explicit state spaces, state-change matching for SFT/RL rewards
- Three trajectory synthesis modes (Direct, Progressive, Recovery) over shared state-change targets — data augmentation without compromising verifiability
- RL reward that credits required changes and penalises unintended side-effects, more precise than binary success/failure
- 4B model achieving SOTA among specialised agent models on three tool-use benchmarks

## Relevance

StateForge extends the tool-use RL training cluster with a verifiable data synthesis approach that operationalises state-change as the atomic unit of credit — complementing SENTINEL's adaptive curriculum (what tasks to train on) and DualPM's memory polarity (what to retain across tasks). The state-change reward formulation is a natural complement to TRCA's rubric-based transition evaluation.

## My Thoughts

<!-- Add your own notes here -->
