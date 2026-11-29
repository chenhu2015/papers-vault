---
title: "The Thinking Leakage in Reinforcement Learning for LLMs"
authors: ["(see arxiv 2610.14270)"]
date: 2026-11-29
arxiv_id: "2610.14270v1"
url: "http://arxiv.org/abs/2610.14270v1"
score: 0.82
topics: [RL training, RLHF, GRPO, reinforcement learning]
status: unread
---

# The Thinking Leakage in Reinforcement Learning for LLMs

## Summary

Training Qwen3 models with GRPO in NO-THINK mode produces responses that grow longer and more reflective, with internal activations shifting toward THINK mode — the paper terms this "thinking leakage." Analysis of weights, activations, and attention heads shows that RL gains in NO-THINK mode largely reflect reactivation of THINK-mode reasoning already present in the base model: scaling the RL update approaches but never exceeds THINK-mode accuracy, and replacing a low-dimensional THINK-related activation subspace removes most of the RL gain.

## Key Contributions

- Documents "thinking leakage": GRPO in NO-THINK mode gradually reactivates THINK-mode capabilities rather than learning new reasoning behavior
- Shows via activation subspace analysis that a low-dimensional THINK-related subspace accounts for most of the RL gain
- Identifies a mechanism: GRPO's advantage-weighted update preferentially selects THINK-like responses, which moves gradients toward the THINK state
- Finds that gains approach but never exceed THINK-mode accuracy, implying a ceiling set by the base model's existing capabilities

## Relevance

A critical finding for the RLHF training dynamics thread: challenges the common interpretation of RL gains as "learned reasoning" — at least for hybrid THINK/NO-THINK models. Connects to "Dimension Is Free" (ES vs PG crossover) and the adaptive reasoning thread; the ceiling effect implies that RL alone cannot exceed what the base model already knows how to do.

## My Thoughts

<!-- Add your own notes here -->
