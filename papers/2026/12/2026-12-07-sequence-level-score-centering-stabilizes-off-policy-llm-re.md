---
title: "Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning"
authors: ["Ruixiang Zhang"]
date: 2026-12-01
arxiv_id: "2612.02448"
url: "https://arxiv.org/abs/2612.02448"
score: 0.85
topics: [agentic RL, RL training, GRPO, PPO, RLHF]
status: unread
---

# Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning

## Summary

SeqSC addresses policy gradient drift in off-policy LLM RL caused by numerical mismatches between rollout and training engines, where existing token-level score centering leaves residual drift in sequence-level RL methods. By applying centering at the sequence level via a mean-one running ratio with optional stopping, SeqSC achieves exact cancellation for any policy and sampler. Applied to Seq-TIS, GSPO, and TOPR on Qwen3 4B–30B, it eliminates training collapses and improves mean accuracy by 6.6–14.6 points across fifteen mismatch settings.

## Key Contributions

- Identifies a systematic failure mode of token-level SC in sequence-level RL: each token also shifts the sequence-level importance ratio, so token-level centering does not cancel sequence-level drift
- SeqSC applies centering at the sequence level, maintaining a mean-one running ratio via optional stopping for exact closed-form expected weights at every prefix
- Enables MoE RL training (Qwen3-30B-A3B) without routing replay — the first training-stable result in this setting
- Reduces training steps to match token-level SC by roughly half at no extra per-step cost

## Relevance

Directly extends the off-policy LLM RL thread opened by Advantage Matching (Dec 6): Advantage Matching provides a principled objective unification for off-policy/offline data, and SeqSC fixes the numerical instability that makes off-policy training unreliable in practice. Together they address the two main barriers to practical off-policy LLM RL: objective design and training stability.

## My Thoughts

<!-- Add your own notes here -->
