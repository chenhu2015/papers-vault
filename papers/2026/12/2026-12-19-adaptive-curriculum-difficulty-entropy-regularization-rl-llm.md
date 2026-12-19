---
title: "Adaptive Curriculum Learning with Difficulty-Conditioned Entropy Regularization for RL Fine-Tuning of Large Language Models"
authors: ["Mahmoud Elgenedy"]
date: 2026-12-19
arxiv_id: "2612.08005"
url: "https://arxiv.org/abs/2612.08005"
score: 0.82
topics: [reinforcement learning, RL training, GRPO]
status: unread
---

# Adaptive Curriculum Learning with Difficulty-Conditioned Entropy Regularization for RL Fine-Tuning of Large Language Models

## Summary

This paper combines adaptive curriculum RL training with difficulty-conditioned entropy regularization for the RLOO algorithm, progressively moving from easier to harder tasks while applying higher entropy regularisation to difficult examples and less to easy ones. The approach achieves smoother training dynamics and better generalisation, reaching 44.7%/51.2% pass@1 on medium/hard Countdown arithmetic tasks while outperforming flat entropy baselines and preserving the pass@16 knowledge ceiling. It directly addresses the difficulty routing mechanism underlying Skill0.5's tiered training optimisation.

## Key Contributions

- Adaptive curriculum that increases complexity based on training accuracy: model warms up on easier examples first, then transitions to harder reasoning tasks
- Difficulty-conditioned entropy regularization: larger entropy penalty for hard examples (more exploration), smaller for easy ones (avoid noise)
- Applied to RLOO (Reinforce Leave-One-Out), showing the technique is compatible with group-relative reward algorithms in the GRPO family
- Demonstrates that flat entropy tuning trades off reliability vs. knowledge ceiling; difficulty-conditioned approach improves reliability while maintaining ceiling

## Relevance

Directly follows the Skill0.5 difficulty routing follow-up: Skill0.5 routes tasks to mastery tiers for differentiated optimization (internalization vs. utilization); this paper shows that the same difficulty-tier principle applied to entropy regularization yields measurable gains in RLOO-based RL fine-tuning. It isolates difficulty-conditioned exploration as an independent mechanism orthogonal to the routing decision itself.

## My Thoughts

<!-- Add your own notes here -->
