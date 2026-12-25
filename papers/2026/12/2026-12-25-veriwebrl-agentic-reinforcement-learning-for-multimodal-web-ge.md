---
title: "VeriWeb-RL: Agentic Reinforcement Learning for Multimodal Web Generation with Verifiable Rewards"
authors: ["Xingjian Tao", "Yifan Song", "Yiwei Wang", "Yujun Cai", "Xinghua Qu", "Jing Tang"]
date: 2026-12-20
arxiv_id: "2612.32883"
url: "http://arxiv.org/abs/2612.32883v1"
score: 0.82
topics: [agentic RL, GRPO, multimodal models, VLM]
status: unread
---

# VeriWeb-RL: Agentic Reinforcement Learning for Multimodal Web Generation with Verifiable Rewards

## Summary

VeriWeb-RL proposes agentic RL for multimodal web generation using verifiable rewards derived from browser-grounded geometry and screenshot-level visual structure, eliminating expensive VLM judges. GRPO jointly optimizes planning and HTML generation from a shared final-page reward with deterministic, reproducible scoring. On MM-WebGen-Bench, it improves across all six evaluated dimensions over the Qwen3.5-9B base model, with reward ablations confirming complementary roles of geometry and screenshot feedback.

## Key Contributions

- Verifiable reward design combining browser-grounded geometry with screenshot-level visual structure for multimodal web generation — no VLM judge required
- GRPO-based agentic RL that jointly optimizes planning and HTML generation from a shared final-page reward
- Reward ablations isolating the complementary effects of geometry vs. screenshot feedback signals
- Demonstrated improvements across all six MM-WebGen-Bench dimensions with no degradation on WebGen-Bench general capabilities

## Relevance

Directly advances the core interest in agentic RL with verifiable rewards and GRPO — here applied to a multimodal generation task where the reward is deterministically computed from the rendered output, side-stepping the VLM-judge-as-reward pattern. Extends the VeriWeb/GRPO thread into multimodal generation agents.

## My Thoughts

<!-- Add your own notes here -->
