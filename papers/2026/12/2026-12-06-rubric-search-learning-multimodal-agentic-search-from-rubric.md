---
title: "RubricSearch: Learning Multimodal Agentic Search from Rubric Rewards and Experience-Conditioned Self-Distillation"
authors: ["Ming Dai", "Zhihong Lu", "Jinjie Gu", "Jing Hao", "Kai Chen", "Jian Wang", "Lijun Wu", "Wankou Yang"]
date: 2026-11-29
arxiv_id: "2611.39664v1"
url: "https://arxiv.org/abs/2611.39664"
score: 0.86
topics: [agentic RL, GRPO, reward model, multimodal, tool use, RLHF]
status: unread
---

# RubricSearch: Learning Multimodal Agentic Search from Rubric Rewards and Experience-Conditioned Self-Distillation

## Summary

RubricSearch trains multimodal agentic search with rubric rewards that credit partial factual progress rather than endpoint correctness alone, using a hierarchical trajectory distillation pipeline to collect quality demonstrations. During online RL, experience-conditioned self-distillation refines token-level advantages by having a self-teacher re-score sampled actions using in-context action–observation traces, raising the fraction of groups with nonzero reward variance from 36.5% to 57.7%. The final 9B policy gains 14.6pp mean accuracy over tool-enabled Qwen3.5-9B across six public benchmarks.

## Key Contributions

- Rubric rewards credit partial factual completion rather than endpoint-only correctness in multimodal agentic GRPO
- Hierarchical trajectory distillation collects demonstrations by enlarging search budget only after shorter attempts fail
- Experience-conditioned self-distillation: a self-teacher re-scores sampled actions using same-task action–observation traces without a learned critic
- Bounded log-probability gap corrections applied only to actions and answers work best; in-context traces outperform reference answers as calibration context

## Relevance

Directly extends the rubric-reward angle opened by SH-PRM (Dec 5) to multimodal agentic search with tool calls — but goes further by combining rubric rewards with experience-conditioned self-distillation to address both the partial-credit problem and the trajectory-level advantage problem in GRPO simultaneously. The experience-conditioned self-distillation mechanism is a novel complement to the standard critic-based advantage estimation studied across the RLHF training dynamics cluster.

## My Thoughts

<!-- Add your own notes here -->
