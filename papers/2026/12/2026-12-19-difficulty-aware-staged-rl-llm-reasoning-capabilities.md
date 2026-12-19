---
title: "How Difficulty-Aware Staged Reinforcement Learning Enhances LLMs' Reasoning Capabilities: A Preliminary Experimental Study"
authors: ["Yunjie Ji", "Sitong Zhao", "Xiaoyu Tian", "Haotian Wang", "Shuaiting Chen", "Yiping Peng", "Han Zhao", "Xiangang Li"]
date: 2026-12-19
arxiv_id: "2504.00829"
url: "https://arxiv.org/abs/2504.00829"
score: 0.80
topics: [reinforcement learning, RL training, agentic RL]
status: unread
---

# How Difficulty-Aware Staged Reinforcement Learning Enhances LLMs' Reasoning Capabilities: A Preliminary Experimental Study

## Summary

This study investigates difficulty-aware staged RL training, showing that selecting training data by well-defined difficulty levels and progressively exposing models to harder tasks substantially improves LLM reasoning, with cross-domain benefits from joint math and code training. The staged approach enables a 1.5B model to reach 42.3% on AIME-2024 and 89.5% on MATH-500. It provides an empirical foundation for difficulty-tier routing in RL post-training, complementing Skill0.5's adaptive tiering by isolating difficulty staging as a separable training dimension.

## Key Contributions

- Empirical confirmation that difficulty-tier data selection substantially improves RL optimisation: flat-difficulty training is suboptimal
- Staged methodology: progressive exposure from easy to hard, with performance benefits persisting across domains
- Cross-domain benefit: joint training on math and code with difficulty staging yields mutual improvement
- 1.5B model achieves 42.3% AIME-2024 and 89.5% MATH-500 via staged RL, demonstrating the efficiency gain from difficulty routing

## Relevance

Directly follows the Skill0.5 difficulty routing follow-up thread. Skill0.5 uses difficulty-aware routing to segregate mastery tiers (internalization vs. utilization); this paper provides the empirical evidence base showing that staged RL by difficulty is a consistently effective training choice independent of the specific routing mechanism used. Together with the adaptive curriculum + difficulty-conditioned entropy paper (2612.08005), it establishes that difficulty-tier routing is both empirically effective (this paper) and that the routing signal can be made continuous via entropy modulation (2612.08005).

## My Thoughts

<!-- Add your own notes here -->
