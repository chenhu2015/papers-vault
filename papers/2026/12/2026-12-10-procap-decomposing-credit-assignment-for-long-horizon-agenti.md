---
title: "ProCAP: Decomposing Credit Assignment for Long-Horizon Agentic Reinforcement Learning"
authors: ["Weihong Zhong", "Xuan Luo", "Mao Zheng", "Mingyang Song", "Xiaocheng Feng", "Bing Qin"]
date: 2026-11-27
arxiv_id: "2611.37624v1"
url: "http://arxiv.org/abs/2611.37624v1"
score: 0.90
topics: [agentic RL, RL training, GRPO, LLM agent, reward model]
status: unread
---

# ProCAP: Decomposing Credit Assignment for Long-Horizon Agentic Reinforcement Learning

## Summary

ProCAP addresses the uniform advantage broadcasting in GRPO for long-horizon agents by decomposing turn-level credit into three non-exclusive dimensions: Compliance with task constraints, Adaptation to available information, and Progress beyond current state. A frozen LLM judge assigns categorical turn-level labels while programmatic checks catch execution errors and repeated failures; an attribution layer combines these signals with GRPO outcome advantages, directly capping credit when compliance or execution fails. Across AppWorld, ClawGym, and PinchBench at 4B/9B scales, ProCAP outperforms GRPO by 4.1–9.9 points and the strongest process-reward baseline by 5.4–5.9 points.

## Key Contributions

- Multi-dimensional credit decomposition: Compliance, Adaptation, Progress (CAP) — three non-exclusive per-turn behavioral dimensions drawn from human performance models
- Frozen LLM judge assigns categorical turn-level labels from task + interaction history; programmatic checks enforce execution-error and repetition constraints
- Attribution layer aggregates CAP signals into bounded turn credits, hard-caps when Compliance or execution fails, then combines with GRPO outcome advantage
- Benchmarked on AppWorld, ClawGym, PinchBench at 4B/9B scales; beats GRPO by 4.1/9.9pp and strongest process-reward baseline by 5.9/5.4pp

## Relevance

ProCAP directly extends the agentic credit assignment cluster (now 21 entries) with a principled multi-dimensional decomposition of turn-level credit for GRPO, complementing LHCA's learned hindsight conditional approach (Dec 9) and moving beyond single-score process rewards. The CAP decomposition follows naturally from the Dec 9 observation that outcome-only GRPO obscures which actions helped or harmed — ProCAP formalises this via Compliance + Adaptation + Progress rather than a learned single value.

## My Thoughts

<!-- Add your own notes here -->
