---
title: "Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents"
authors: ["Woogyeol Jin", "Juyong Lee", "Zhiyuan He", "Yuqing Yang", "Kimin Lee"]
date: 2026-12-27
arxiv_id: "2612.25436v1"
url: "http://arxiv.org/abs/2612.25436v1"
score: 0.82
topics: [reinforcement learning, reward model, agentic RL, LLM agent, RLHF]
status: unread
---

# Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents

## Summary

HPRM labels process rewards in hindsight by observing the full trajectory before scoring each step, resolving the mismatch in prior PRMs that read trajectories only partially or in reverse. A modified attention mask lets the scoring token attend to the entire trajectory within a single forward pass, matching how the hindsight labeler reads the data. Across various agentic domains and model backbones, HPRM provides a more effective RL reward signal and is more robust to reward overoptimization than other PRM approaches.

## Key Contributions

- Identifies the labeling-scoring mismatch in prior PRMs: labelers see the full trajectory but scoring models see only prefixes or reverse-order subsequences
- Modified attention mask enables full-trajectory context at each step in a single forward pass, matching hindsight labeling
- Empirically more robust to reward overoptimization across agentic task domains
- Improves step-level label prediction and downstream RL policy quality over partial-trajectory and reverse-order PRMs

## Relevance

Addresses the reward overoptimization thread from Self-Verifier Capture / Uncertainty-Aware PRM: HPRM's hindsight full-trajectory labeling is a principled mechanism to prevent overoptimization, complementing the Dec 25 Uncertainty-Aware PRM (which uses CoT entropy for reliability) and Dec 26 VAGEN (which uses staged surface-to-latent verification). The attention mask approach is architecturally novel and directly applicable to agentic multi-turn RL settings.

## My Thoughts

<!-- Add your own notes here -->
