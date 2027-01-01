---
title: "Entropy-Gated Selective Policy Optimization: Token-Level Gradient Allocation for Hybrid Training of Large Language Models"
authors: ["Yuelin Hu", "Zhengxue Cheng", "Wei Liu"]
date: 2026-02-03
arxiv_id: "2602.03309"
url: "https://arxiv.org/abs/2602.03309"
score: 0.74
topics: [RL training, reinforcement learning, PPO, RLHF, LLM agent]
status: unread
---

# Entropy-Gated Selective Policy Optimization: Token-Level Gradient Allocation for Hybrid Training of Large Language Models

## Summary

EG-SPO extends hybrid SFT+RL training with token-level gradient routing: a Predictive Entropy Module sends high-entropy tokens through full PPO updates (exploration) and low-entropy tokens through attenuated stop-gradient PPO (variance reduction), while preserving negative advantage signals on incorrect trajectories in both branches to prevent reinforcing confident errors. The method achieves +3.8pp on AIME24/25 and +2.9pp on MATH over the CHORD-φ baseline with only 3.4% computational overhead. This entropy-gating approach directly addresses the stability/exploration tradeoff in LLM policy gradient training without curriculum schedules.

## Key Contributions

- Predictive Entropy Module routes per-token gradient allocation: high-entropy tokens get full PPO exploration updates, low-entropy tokens get attenuated φ-stop-gradient PPO for variance reduction
- Both branches retain the advantage function Aₜ, ensuring incorrect trajectories receive consistent negative signals and preventing confident-error reinforcement
- Three-stage pipeline: SFT warm-up → rollout generation + entropy computation → entropy-gated EG-SPO update
- +3.8pp AIME24/25, +2.9pp MATH over CHORD-φ with only 3.4% computational overhead

## Relevance

EG-SPO connects to CA-VAL's Dec 31 finding: where CA-VAL questions whether internal proxy signals accurately assign credit, EG-SPO uses entropy as a proxy for token-level uncertainty to route gradient intensity — empirically effective but also potentially another case of a proxy signal helping training via a mechanism other than accurate credit assignment (variance reduction vs. exploration allocation). The entropy routing design is a token-level analog to the curriculum-based approaches in DFAR/DHRCL found today.

## My Thoughts

<!-- Add your own notes here -->
