---
title: "Isothermal Policy Gradients: Eliminating Cross-Task Mode-Sharpening Collapse in Continual LLM Self-Improvement"
authors: ["Zixin Jia", "Huixuan Liang", "Chengzhu Zhang"]
date: 2026-12-28
arxiv_id: "2612.34288v1"
url: "https://arxiv.org/abs/2612.34288"
score: 0.87
topics: [reinforcement learning, agentic RL, RL training, RLHF, GRPO]
status: unread
---

# Isothermal Policy Gradients: Eliminating Cross-Task Mode-Sharpening Collapse in Continual LLM Self-Improvement

## Summary

Sequential RLVR training causes catastrophic forgetting because fixed-prefix entropy gradients align strongly across tasks — mean cross-domain cosine similarity reaches 0.668 in Qwen2.5-1.5B's final RMSNorm — allowing entropy collapse in one task to spill into others via a derived first-order cross-task entropy spillover law. Layer-Wise Isothermal Policy Gradients (L-IPG) projects each layer's gradient onto the subspace orthogonal to the entropy gradient, preserving conditional entropy to first order without replay data or a reference policy. Compared to GRPO, L-IPG improves mean Pass@1 by 9.44pp on Qwen2.5-1.5B and 9.77pp on Qwen2.5-3B across three sequential tasks with an unseen coding probe.

## Key Contributions

- Empirical finding: fixed-prefix token-level entropy gradients align across arithmetic search, math, science QA, and coding tasks; cross-domain cosine similarity 1.05–2.63x higher in late transformer layers than early layers
- First-order cross-task entropy spillover law: radial logit scaling couples entropy across tasks when gradients align, explaining why mode sharpening in one task degrades another
- L-IPG: per-layer gradient projection onto the subspace orthogonal to the entropy gradient — preserves conditional entropy to first order while retaining a descent direction whenever the projected gradient is nonzero; requires no replay data or reference policy
- Tested on Countdown-3, GSM8K, and ARC-Challenge sequentially with MBPP as unseen probe; +6.09 to +8.46pp over KL-regularized GRPO across three models

## Relevance

Addresses a fundamental failure mode of sequential RLVR: entropy collapse that generalizes across task boundaries. This is distinct from the domain forgetting studied in continual learning because the mechanism is a gradient alignment property, not a parameter interference property. Connects to the broader RLVR training stability thread (the same entropy/exploration concerns that motivated CLIP entropy analysis in Oct 2026) but provides a mechanistic explanation and a principled fix via orthogonal projection rather than a hyperparameter constraint.

## My Thoughts

<!-- Add your own notes here -->
