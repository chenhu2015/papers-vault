---
title: "ReaDMi: Task-Aware Optimization of Reasoning Data Mixtures for Large Language Model Post-Training"
authors: ["Gautam Singh", "Kowshik Thopalli", "Shashank Kushwaha", "James Diffenderfer", "Bhavya Kailkhura"]
date: 2026-12-09
arxiv_id: "2612.14277"
url: "https://arxiv.org/abs/2612.14277"
score: 0.75
topics: [RLHF, RL training, reinforcement learning, agentic RL]
status: unread
---

# ReaDMi: Task-Aware Optimization of Reasoning Data Mixtures for Large Language Model Post-Training

## Summary

ReaDMi optimises post-training reasoning data mixtures for LLMs via task-conditioned, multi-attribute (domain + reasoning-trace length) mixture search. It samples 200+ proxy post-training runs with a 7B model, fits a regressor over mixture attributes, and performs regressor-informed search to identify the optimal mixture for a target reasoning task. Task-aware mixtures outperform baselines on AIME, MATH-500, LiveCodeBench, and GPQA, and mixtures discovered via 7B proxy runs transfer to larger models and larger post-training datasets.

## Key Contributions

- Factorised mixture parametrisation: separable domain and reasoning-trace-length attributes make the combinatorial design space tractable
- Proxy-training + regressor-informed search: 200+ proxy runs → fitted regressor → optimal mixture search, avoiding exhaustive fine-tuning
- Cross-scale transferability: optimal mixtures discovered with 7B models generalise to larger models and larger post-training dataset sizes
- Task-conditioned optimisation: different target reasoning tasks (AIME vs. LiveCodeBench) benefit from different mixtures, so a universal "best" mixture is insufficient

## Relevance

Connects to the Learning without Overwriting result from Dec 15, which showed that pre-training diversity is a necessary structural condition for OPSD rollout success. ReaDMi addresses the complementary question at the post-training data level: not just *whether* pre-training diversity enables rollouts, but *what composition* of post-training reasoning data best exploits the available pre-training coverage for a given target task. Together they frame diversity requirements at two stages of the training pipeline.

## My Thoughts

<!-- Add your own notes here -->
