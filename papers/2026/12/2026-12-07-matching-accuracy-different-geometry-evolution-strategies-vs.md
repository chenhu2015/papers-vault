---
title: "Matching Accuracy, Different Geometry: Evolution Strategies vs GRPO in LLM Post-Training"
authors: ["William Hoy", "Binxu Wang", "Xu Pan"]
date: 2026-04-02
arxiv_id: "2604.01499"
url: "https://arxiv.org/abs/2604.01499"
score: 0.84
topics: [RL training, reinforcement learning, GRPO]
status: unread
---

# Matching Accuracy, Different Geometry: Evolution Strategies vs GRPO in LLM Post-Training

## Summary

This paper finds that ES and GRPO reach comparable accuracy on four LLM post-training tasks but via geometrically distinct solutions: ES makes large off-task KL drift while GRPO makes smaller, localized updates, yet their final solutions are linearly connected with no loss barrier despite nearly orthogonal update directions. An analytical theory explains how ES accumulates large movement on weakly informative directions while converging on task-relevant ones, with implications for catastrophic forgetting and knowledge preservation in sequential fine-tuning.

## Key Contributions

- ES matches or exceeds GRPO accuracy in single-task settings and remains competitive sequentially with matched iteration budget
- ES and GRPO produce nearly orthogonal update directions yet their solutions are linearly connected — same loss landscape neighborhood, different paths through it
- ES induces significantly broader off-task KL drift; this explains catastrophic forgetting advantage of GRPO in continual learning
- Analytical theory provides a unified framework showing ES accumulates large movement on weakly informative parameter directions while gradient-based methods constrain drift via the gradient signal

## Relevance

Fills the ES/population-based LLM post-training gap (previously 4 entries). Provides the first systematic geometric comparison between gradient-free (ES) and gradient-based (GRPO) LLM fine-tuning, explaining why ES is competitive in accuracy but worse in forgetting — a key factor for the user's interest in population-based methods as GRPO alternatives.

## My Thoughts

<!-- Add your own notes here -->
