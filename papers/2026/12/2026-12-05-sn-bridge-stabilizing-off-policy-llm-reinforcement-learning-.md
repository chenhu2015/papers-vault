---
title: "SN-Bridge: Stabilizing Off-Policy LLM Reinforcement Learning via Joint Self-Normalization"
authors: ["Zehua Liu"]
date: 2026-12-05
arxiv_id: "2612.08480"
url: "https://arxiv.org/abs/2612.08480"
score: 0.72
topics: [RL training, reinforcement learning, GRPO, RLHF, agentic]
status: unread
---

# SN-Bridge: Stabilizing Off-Policy LLM Reinforcement Learning via Joint Self-Normalization

## Summary

SN-Bridge addresses policy staleness and training-inference mismatch in decoupled asynchronous RL for LLMs, where rollout engines and distributed learners operate asynchronously. By drawing M shadow tokens alongside each emitted token and jointly self-normalizing bridge weights and the empirical baseline over the resulting exchangeable set, SN-Bridge achieves zero baseline-shift drift, bounded per-token logit updates, and log-partition cancellation without full-vocabulary softmax — simultaneously satisfying properties that existing IS clipping and score-centering approaches each compromise. This gives a theoretically grounded off-policy stabilizer for GRPO-scale async training pipelines.

## Key Contributions

- Theoretical proof that exact baseline-shift invariance holds if and only if the multiplicative weight and additive baseline are locked by one nonnegative measure — explains why clipped-IS drifts and score-centering anchors to stale policy
- Shadow-token self-normalization: M i.i.d. shadow tokens drawn alongside each emitted token; joint self-normalization over the exchangeable set yields correct logit gradients of a sampled-selection objective
- Zero baseline-shift drift, bounded per-token logit updates, and loss-path log-partition cancellation without full-vocabulary softmax or loss-side backward TP collectives
- Applicable to async decoupled GRPO pipelines with MoE models where expert routing diverges between stale rollout and current learner policies

## Relevance

SN-Bridge addresses a practical bottleneck in large-scale GRPO/RLVR training — the async decoupled architecture used in production-scale RL pipelines introduces staleness that existing GRPO stabilizers can't fully correct. This is infrastructure-layer work relevant to the Dec 2026 theme of making RL training efficient and stable (CARE-OPD's 45% training time reduction, DHRCL's GPU efficiency gains); SN-Bridge attacks the same problem at the optimization algorithm level rather than at the data/curriculum level.

## My Thoughts

<!-- Add your own notes here -->
