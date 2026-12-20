---
title: "Group-Graph Policy Optimization for Long-Horizon Agentic Reinforcement Learning"
authors: ["Yunan Wang", "Minghui Song", "Zihan Zhang", "Shaohan Huang", "Haizhen Huang", "Furu Wei", "Weiwei Deng", "Feng Sun", "Qi Zhang"]
date: 2026-06-22
arxiv_id: "2606.22995v2"
url: "http://arxiv.org/abs/2606.22995v2"
score: 0.82
topics: [GRPO, agentic RL, agentic, LLM agent, RL training, reward model]
status: unread
---

# Group-Graph Policy Optimization for Long-Horizon Agentic Reinforcement Learning

## Summary

G2PO transforms linear interaction trajectories into a global state-transition graph, using group-aggregation state-value estimation to reduce sampling variance from incompatible history mixing and an edge-centric advantage that globally standardizes TD errors to identify critical transitions. On WebShop, ALFWorld, and AppWorld it achieves up to 22.2% improvement over GRPO, with the graph structure directly addressing the high-variance state-value estimation bottleneck in long-horizon step-level RL.

## Key Contributions

- Global state-transition graph: aggregates identical observations across trajectories to reduce state-value variance and history-mixing bias
- Edge-centric advantage: redefines actions as state-to-state transitions; global TD error standardization across the entire graph prioritises critical transitions
- 22.2% improvement over GRPO on representative long-horizon benchmarks (WebShop, ALFWorld, AppWorld)
- Addresses both reward sparsity/delay and coarse credit assignment in one framework

## Relevance

Advances the user's interest in GRPO and agentic RL by introducing graph structure into credit assignment — a principled alternative to the history-mixing problem that GiGPO solves via anchor state grouping. Both arrived from the WER/meta-level GRPO search thread (Dec 20).

## My Thoughts

<!-- Add your own notes here -->
