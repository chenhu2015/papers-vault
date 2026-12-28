---
title: "DeltaTTG: Training Multi-Turn Agents with a Token-to-Go Progress Meter"
authors: ["Xuyan Ye", "Xiyan Fu", "Shengda Fan", "Jiawei Cui", "Yankai Lin"]
date: 2026-12-28
arxiv_id: "2610.17666v1"
url: "https://arxiv.org/abs/2610.17666"
score: 0.80
topics: [agentic RL, RL training, GRPO, LLM agent, reward model]
status: unread
---

# DeltaTTG: Training Multi-Turn Agents with a Token-to-Go Progress Meter

## Summary

DeltaTTG learns a reusable progress signal for multi-turn RLVR agents using Token-to-Go (TTG) — the remaining tokens until task completion — as a low-cost observable proxy for completion effort, estimated by a frozen shared progress meter trained from diverse policy trajectories without task-specific rules. During actor training, TTG estimate changes redistribute outcome-derived advantages across individual steps without altering the reward, providing denser credit assignment that preserves advantage sign and token-average scale. DeltaTTG improves over GRPO by 5.7 and 7.2 points on average across ALFWorld, PaperSearchQA, and BFCLv3 with Qwen3-4B and Llama-3.1-8B-Instruct respectively.

## Key Contributions

- Token-to-Go (TTG) as progress proxy: an observable quantity (tokens remaining to task completion) that correlates with completion effort and can be predicted from trajectory prefixes without task-specific heuristics
- Frozen shared progress meter trained from diverse policy trajectories; meter is not updated during actor training, avoiding co-adaptation and keeping GPU-hours near GRPO
- TTG delta (meter estimate change per step) redistributes outcome-derived advantages across steps without changing aggregate reward — preserves advantage sign and token-average scale across the trajectory
- +5.7 / +7.2 points over GRPO on ALFWorld, PaperSearchQA, BFCLv3; improved sample efficiency and out-of-domain generalization; meter generalizes across actor sizes

## Relevance

Provides a third mechanism for multi-turn credit assignment in this digest alongside FocalRL (local continuation repair) and Isothermal PG (entropy spillover prevention). DeltaTTG's key novelty is the TTG proxy: unlike value functions that require learning from sparse rewards, TTG is directly observable in hindsight from recorded trajectories of any policy, making the progress meter cheap to train and stable to freeze during actor optimization. Connects to the Oct 2026 DynSTEER (staged trajectory evaluation) and DR-CREDIT (rubric-grounded credit) threads.

## My Thoughts

<!-- Add your own notes here -->
