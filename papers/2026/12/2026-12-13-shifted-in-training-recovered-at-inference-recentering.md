---
title: "Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation"
authors: []
date: 2026-12-03
arxiv_id: "2612.04920v1"
url: "http://arxiv.org/abs/2612.04920v1"
score: 0.75
topics: [RLHF, reinforcement learning, RL training]
status: unread
---

# Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation

## Summary

This paper identifies an activation offset in students trained via on-policy self-distillation (OPSD) on thinking models with long chain-of-thought reasoning, manifesting as performance degradation, reference hallucination, and suppressed reconsideration. The offset is measured by comparing student and base model activations on shared prefixes with held-out questions; its removal via recentering mitigates all three failure modes while preserving the efficiency benefits of self-distillation. The work provides a mechanistic explanation for why direct OPSD application to thinking models fails and offers a simple correction via inference-time activation recentering.

## Key Contributions

- Identifies a systematic activation offset introduced by OPSD training in thinking models with long CoT
- Three distinct failure modes: performance degradation, reference hallucination, suppressed reconsideration
- Measurement protocol: compare student vs base model activations on shared held-out prefixes to quantify offset
- Recentering correction: removing the offset at inference restores thinking-model quality without retraining

## Relevance

Extends the RLHF training dynamics cluster with a mechanistic diagnosis of a failure mode specific to self-distillation on thinking models. As the field moves toward distillation-based alternatives to full RL training (e.g., AdaOPD in the existing cluster), understanding and correcting OPSD pathologies is directly relevant to on-policy post-training methodology.

## My Thoughts

<!-- Add your own notes here -->
