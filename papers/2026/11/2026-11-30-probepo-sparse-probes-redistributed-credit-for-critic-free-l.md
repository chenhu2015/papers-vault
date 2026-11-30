---
title: "ProbePO: Sparse Probes, Redistributed Credit for Critic-Free LLM Reinforcement Learning"
authors: ["Diyi Hu", "Ruizhong Qiu", "Lin Qiu", "Hanghang Tong", "Hanqing Zeng"]
date: 2026-11-30
arxiv_id: "2610.24515"
url: "http://arxiv.org/abs/2610.24515v1"
score: 0.87
topics: [GRPO, RLHF, RL training, reward model, agentic RL]
status: unread
---

# ProbePO: Sparse Probes, Redistributed Credit for Critic-Free LLM Reinforcement Learning

## Summary

ProbePO selects partial-solution states using a reward-free uncertainty score and estimates their verifier reward under a capped rollout budget, then redistributes GRPO's trajectory-level advantage across tokens without altering the per-trajectory mean—making probe continuations pure measurements rather than policy-data modifications. It outperforms GRPO in 16 of 18 model-benchmark comparisons across 1.5B–7B models, and achieves higher accuracy than dense-probing VinePPO on all six benchmarks with 76% less training time.

## Key Contributions

- **Budgeted probe selection**: uses reward-free uncertainty to identify which partial solutions to probe, avoiding the full-rollout cost of dense methods like VinePPO
- **Redistribution without replacement**: preserves each trajectory's mean token-level advantage while sharpening credit; probe continuations are measurements only, not additional policy data
- **Critic-free design**: no value network required; credit signal comes entirely from verifier rewards over probe continuations
- **Strong empirical results**: 16/18 wins vs GRPO at 1.5B–7B scale; 76% faster than VinePPO with higher accuracy

## Relevance

Advances the GRPO credit assignment thread directly, sitting at the intersection of the agentic credit assignment cluster (now 11 entries) and RL training dynamics. The key insight—redistribute rather than replace trajectory advantage—is a clean architectural distinction from dense-probing methods and may generalize to agentic multi-turn settings.

## My Thoughts

<!-- Add your own notes here -->
