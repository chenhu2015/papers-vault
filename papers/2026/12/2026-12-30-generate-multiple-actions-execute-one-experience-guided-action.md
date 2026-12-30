---
title: "Generate Multiple Actions, Execute One: Experience-Guided Action Selection for LLM Agent Reinforcement Learning"
authors: ["Jiaxin Guo", "Haosen Dong", "Chenxu Zhang", "Muyang Yan", "Run Liu", "Xielyu Ni", "Xin Peng", "Xiaoming Wu", "Zhen Dong"]
date: 2026-12-22
arxiv_id: "2612.36829v1"
url: "http://arxiv.org/abs/2612.36829v1"
score: 0.82
topics: [agentic RL, RL training, LLM agent, tool use, GRPO]
status: unread
---

# Generate Multiple Actions, Execute One: Experience-Guided Action Selection for LLM Agent Reinforcement Learning

## Summary

EGAS maintains an experience pool of historical state-action outcomes to estimate whether alternative actions would succeed, generating extra candidates only when the pool predicts improvement — the selected action alone is then executed. An auxiliary pairwise preference objective lets the policy learn from unexecuted candidates without paying for their trajectories. EGAS improves task success by 1.7–7.9pp over GiGPO across ALFWorld, WebShop, and Sokoban while using 7.3–25.0% fewer completed training trajectories.

## Key Contributions

- Experience pool of historical state-action outcomes enables action selection without executing all candidates
- Pairwise preference auxiliary objective enables learning from unexecuted candidate actions
- 1.7–7.9pp improvement over GiGPO across ALFWorld, WebShop, Sokoban
- Reaches GiGPO's best-observed performance using 7.3–25.0% fewer completed training trajectories

## Relevance

Extends the GiGPO/step-level credit assignment thread active throughout December. EGAS addresses a practical efficiency bottleneck: GiGPO-style approaches need multiple trajectory completions per state to compare actions, but EGAS amortizes this cost via historical experience. Pairs naturally with TRACE (Dec 29), which also avoids costly trajectory rollouts by reusing self-generated draft continuations, suggesting experience reuse as a unifying principle for sample-efficient agentic RLVR.

## My Thoughts

<!-- Add your own notes here -->
