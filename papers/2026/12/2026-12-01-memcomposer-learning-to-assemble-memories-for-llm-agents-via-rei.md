---
title: "MemComposer: Learning to Assemble Memories for LLM Agents via Reinforcement Learning"
authors: ["Yixuan Xie", "Xueqiang Xu", "Xinyi Fan", "Xinxi Lyu", "Tao Feng", "Xing Fan", "Chenlei Guo", "Jie Hao", "Shaowen Wang", "Jiashuo Sun", "Jiawei Han"]
date: 2026-12-01
arxiv_id: "2610.21091v2"
url: "http://arxiv.org/abs/2610.21091v2"
score: 0.82
topics: [agentic RL, LLM agent, GRPO, tool use, reward model]
status: unread
---

# MemComposer: Learning to Assemble Memories for LLM Agents via Reinforcement Learning

## Summary

MemComposer trains a memory composer using Experience Policy Optimization (ExPO), a GRPO-based framework that evaluates assembled memory contexts through complete agent interactions and uses task-success signals to optimize which experiences to include, how many, and in what order. Across three τ²-bench domains, MemComposer outperforms per-executor baselines while reducing average memory-token usage by 16.9% and 4.9%; the learned policy transfers to unseen domains and executors. This is a direct application of GRPO to agentic memory management as a credit assignment problem.

## Key Contributions

- ExPO: a GRPO-based RL framework where the reward signal comes from complete downstream agent task success (not intermediate proxies)
- Memory assembly is formulated as a credit assignment problem: which retrieved experiences actually contribute to task success?
- Learned policy transfers OOD to unseen domains, executors, and memory banks — generalization beyond training distribution
- 16.9% / 4.9% reduction in memory-token usage alongside quality gains — efficiency through learned selection

## Relevance

Directly extends the agentic credit assignment thread (12 entries) into the memory domain: ExPO applies GRPO with task-success reward to decide memory composition, which is a novel framing of credit assignment where the credit question is "which past experiences were useful?" rather than "which trajectory step was decisive?" Complements ProbePO (probe-guided GRPO credit redistribution) and MemAgent-ToM (learning to monitor agents) from Nov 30.

## My Thoughts

<!-- Add your own notes here -->
