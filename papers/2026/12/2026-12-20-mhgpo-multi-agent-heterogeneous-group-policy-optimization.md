---
title: "End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning"
authors: ["Guanzhong Chen", "Shaoxiong Yang", "Chao Li", "Wei Liu", "Jian Luan", "Zenglin Xu"]
date: 2025-06-03
arxiv_id: "2506.02718v2"
url: "http://arxiv.org/abs/2506.02718v2"
score: 0.80
topics: [GRPO, agentic RL, LLM agent, agentic, RL training]
status: unread
---

# End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning

## Summary

MHGPO extends group-relative policy optimization to multi-agent LLM systems by estimating relative advantages across heterogeneous groups of multi-agent rollouts, shifting optimization focus from local agent performance to global system success. Applied to multi-agent search systems with specialised sub-agents (decomposer, searcher, synthesiser), MHGPO captures implicit inter-agent dependencies and outperforms MAPPO-style baselines in task performance and computational efficiency, with three rollout sampling strategies to trade sample efficiency against optimization quality.

## Key Contributions

- Heterogeneous group rollout: relative advantages estimated across multi-agent rollouts rather than individual agent trajectories
- Optimization target shifts from local agent performance to global system success
- Three group rollout sampling strategies covering the sample-efficiency/quality trade-off
- Avoids large critic networks (MAPPO bottleneck): group-based approach is lower-memory and more stable

## Relevance

Advances the user's core interest in GRPO and agentic RL by applying group-relative rewards to the multi-agent coordination level — the meta-level analogue to WER's application of GRPO to a Skill Optimizer (Dec 19). Together these form a cluster: GRPO at base executor (standard), Skill Optimizer (WER), and cross-agent system level (MHGPO).

## My Thoughts

<!-- Add your own notes here -->
