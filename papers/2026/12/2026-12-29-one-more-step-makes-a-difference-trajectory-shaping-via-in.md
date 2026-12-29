---
title: "One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning"
authors: ["Dongmin Li", "Hao Ma", "Weihao Zhang", "Jinyuan Feng", "Jingjing Huang", "Zhiqiang Pu", "Tenghai Qiu", "Feimo Li", "Xiwen Ma"]
date: 2026-12-29
arxiv_id: "2612.14890v2"
url: "http://arxiv.org/abs/2612.14890v2"
score: 0.82
topics: [agentic RL, RL training, GRPO, LLM agent]
status: unread
---

# One More Step Makes a Difference: Trajectory Shaping via In-Context Self-Guidance for LLM Reinforcement Learning

## Summary

When all GRPO rollouts for a prompt fail, every trajectory gets zero relative advantage and the policy receives no gradient signal — a persistent dead zone in RLVR training. TRACE resolves this by having the policy use its own failed drafts as in-context examples to generate a refined continuation, training only on these trajectory-shaped samples without any teacher or reference solution. TRACE improves GRPO success rates by 12.8pp on FrozenLake, 7.5–12.5pp across BFCL v4 splits, and 12.5–15.0pp across three τ²-Bench domains.

## Key Contributions

- Identifies the zero-advantage dead zone in GRPO (all-failed-rollout prompts) as a structural training failure, not a data issue
- In-context self-guidance: policy uses own failed trajectories as context to generate improved continuations, requiring no teacher
- Training only on the shaped trajectory, not the original failed ones, avoids reinforcing failure modes
- 25% fewer all-failed-prompt batches at step 150 vs. GRPO baseline; advantages improve even accounting for drafting overhead

## Relevance

Directly addresses the credit assignment failure mode in GRPO identified last week in FocalRL (zero-advantage dead zones) and DeltaTTG (sparse step-level signal) — TRACE approaches it from the opposite direction, generating new training signal rather than redistributing existing outcome signal. Connects to the broader Dec 2026 theme of making GRPO reliable at the training distribution boundary.

## My Thoughts

<!-- Add your own notes here -->
