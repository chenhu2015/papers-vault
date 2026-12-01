---
title: "Thinking Sparks!: Emergent Attention Heads in Reasoning Models During Post Training"
authors: ["Yein Park", "Minbyul Jeong", "Jaewoo Kang"]
date: 2026-12-01
arxiv_id: "2509.25758v2"
url: "http://arxiv.org/abs/2509.25758v2"
score: 0.87
topics: [agentic RL, RL training, GRPO, reinforcement learning, RLHF]
status: unread
---

# Thinking Sparks!: Emergent Attention Heads in Reasoning Models During Post Training

## Summary

Circuit analysis reveals that GRPO post-training operates in a 'dynamic search mode': a small set of attention heads is iteratively activated, evaluated, and pruned, with head survival tightly tracking the task reward signal — unlike SFT/distillation, which cumulatively adds stable heads. Controllable 'think on/off' models have no dedicated thinking heads; turning off reasoning triggers a broader but less efficient set of compensatory heads. The resulting strengthened heads enable complex problem-solving but introduce over-thinking failure modes on simpler tasks.

## Key Contributions

- Circuit analysis shows GRPO creates a dynamic search/prune cycle over attention heads, while SFT/distillation accumulates stable heads cumulatively
- Head survival under GRPO directly tracks reward signal fluctuations — a mechanistic link between RL optimization and circuit-level structure
- 'Think on/off' models lack dedicated thinking heads; reasoning is a distributed, broader-activation phenomenon
- Strengthened heads cause 'over-thinking' failure modes on simple tasks — an inherent trade-off from complex reasoning training

## Relevance

This is mechanistic evidence for how GRPO reshapes internal circuits, following directly from the Fixed-SAE Track paper (Nov 30) showing RL enhances existing formatting scaffolds. Where Fixed-SAE Track identified which features RL amplifies, Thinking Sparks! identifies how the optimization process selects and prunes attention heads in real time. Together they build a mechanistic picture: RL doesn't create new circuits, it dynamically selects and reinforces existing ones.

## My Thoughts

<!-- Add your own notes here -->
