---
title: "Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning"
authors: ["Shengda Fan", "Zihao Tang", "Shengze Huang", "Murong Ma", "Haizhen Huang", "Weiwei Deng", "Yeyun Gong", "Jian Jiao", "Yankai Lin"]
date: 2026-12-28
arxiv_id: "2612.37570v1"
url: "https://arxiv.org/abs/2612.37570"
score: 0.92
topics: [agentic RL, RL training, reward model, GRPO, LLM agent]
status: unread
---

# Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning

## Summary

FocalRL addresses the GRPO credit assignment problem in long-horizon agentic RL, where all actions in a trajectory receive the same advantage despite unequal contributions. An LLM-based locator identifies consequential errors in failed trajectories, generates repair rubrics, and samples bounded local continuations from the error state; these rubric-scored local groups are combined with outcome-scored full-trajectory groups for policy optimization, mitigating history value offsets and downstream stochasticity. Applied to a Qwen3.5-9B deep research agent, FocalRL achieves 57.9% on BrowseComp, a new sub-10B state-of-the-art.

## Key Contributions

- Policy-gradient analysis identifies two root causes of GRPO credit mismatch in long horizons: value shifts inherited from preceding history, and stochasticity in subsequent interactions; empirically, sharp value changes concentrate at a small fraction of actions
- LLM-based locator identifies consequential errors in failed trajectories and generates rubrics specifying desired corrections; interaction state is restored before each error and bounded local continuations are sampled and rubric-scored
- Local rubric-scored groups are combined with outcome-scored full-trajectory groups for joint policy optimization, providing targeted supervision without discarding trajectory-level signal
- 57.9% on BrowseComp with Qwen3.5-9B, new sub-10B SoTA; outperforms GRPO and most related methods on GAIA and SWE-bench Verified under equal rollout budget

## Relevance

Directly advances the core research thread on credit assignment in agentic RL with GRPO — the same failure mode (uniform trajectory-level advantage) that has motivated DR-CREDIT (Dec 11), SALT (Oct 22), G2PO (Dec 20), and DeltaTTG (Oct 13). FocalRL's LLM-based locator + local continuation approach is a qualitatively new mechanism: rather than reweighting steps by a learned value function, it restores state and re-rolls from the error point, which sidesteps value estimation error entirely.

## My Thoughts

<!-- Add your own notes here -->
