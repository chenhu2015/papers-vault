---
title: "Breaking the Long Horizon: Short-Horizon Process Supervision for Long-Form Generation in LLMs"
authors: ["Heyang Xu", "HanWen Hao", "Qianren Mao", "Zhuo Liu", "Qili Zhang", "Sheng Yang", "Jianxin Li"]
date: 2026-11-20
arxiv_id: "2611.27348"
url: "https://arxiv.org/abs/2611.27348"
score: 0.82
topics: [GRPO, agentic RL, RL training, reward model, LLM agent]
status: unread
---

# Breaking the Long Horizon: Short-Horizon Process Supervision for Long-Form Generation in LLMs

## Summary

SH-PRM reformulates long-form generation as semantic segment-level decisions, scoring each segment with rubric-based rewards for adherence, coherence, and relevance to compute step-wise GRPO advantages. Consistently outperforms outcome-level supervision and strong inference-time baselines across multiple LLMs and benchmarks, with gains attributed to improved credit assignment from supervision granularity aligned to semantic structure.

## Key Contributions

- Semantic decomposition of long-form outputs into segment-level decisions with prefix-conditioned generation
- Rubric-based segment rewards covering adherence, coherence, and relevance — explicit local supervision at each segment
- Step-wise advantage computation under GRPO using local segment rewards
- Design principle: aligning supervision granularity with the semantic structure of the generation task

## Relevance

Extends the Dec 4 Adaptive-Group Process Rewards (GUI) thread to a different domain (long-form generation vs GUI tasks), confirming that the principle of matching supervision granularity to task structure generalizes across domains. Where Adaptive-Group Process Rewards augments GRPO with dynamic subgoal grouping for GUI, SH-PRM decomposes by semantic segment — both target the same credit localization problem from different structural angles.

## My Thoughts

<!-- Add your own notes here -->
