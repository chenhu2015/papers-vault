---
title: "Progressive Agent Skill Generation via Reinforcement Learning"
authors: ["Junhao Shen", "Chengzhi Piao", "Zhanqiu Zhang", "Yiwen Guo", "Hong Cheng"]
date: 2026-12-18
arxiv_id: "2608.01678"
url: "http://arxiv.org/abs/2608.01678v3"
score: 0.81
topics: [agentic RL, RL training, reinforcement learning, LLM agent, tool use]
status: unread
---

# Progressive Agent Skill Generation via Reinforcement Learning

## Summary

Skill-α trains a unified RL policy for progressive skill generation across heterogeneous evidence sources (documents or agent experience), addressing the core challenge that skill value can only be measured by downstream agent execution rather than by any intrinsic correctness signal. The key innovation is a rollback reward that evaluates each incremental edit by comparing downstream execution under the original vs. edited skill on an anchored query, providing a natural supervision signal without human labelling. Skill-α outperforms heuristic and pipeline-based skill generation baselines by 3.1 points on CL-Bench and 6.7 points on tau2-bench under a GPT-4o worker.

## Key Contributions

- Rollback reward: evaluates each incremental skill edit by comparing downstream execution under original vs. edited skill on an anchored query — the first execution-grounded RL signal for skill generation
- Unified policy for progressive skill generation that applies iteratively to successive source evidence (document chunks or trajectory segments)
- Works across both document-to-skill and experience-to-skill settings without source-specific engineering
- Ablation confirms both rollback reward and progressive construction are necessary for gains

## Relevance

Skill-α directly extends the online skill induction thread (B-Skill, From Interaction Traces, SkillAny, SkillOps, Skill Drift, SkillSpec) with a learning-based induction method. While B-Skill uses behavioural improvement as the RL reward for agents executing skills, Skill-α uses execution-based rollback reward for agents generating skills — the complementary side of the same coin. Combined with Skill0.5 (also found today), this gives two new RL-based entries to the skill lifecycle: Skill-α for induction quality, Skill0.5 for internalization/utilization balance.

## My Thoughts

<!-- Add your own notes here -->
