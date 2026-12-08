---
title: "PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090"
authors: ["Stephen Chung", "Wenyu Du"]
date: 2026-12-08
arxiv_id: "2611.37942"
url: "https://arxiv.org/abs/2611.37942v1"
score: 0.78
topics: [GRPO training efficiency, RLHF training dynamics, RL training, GRPO]
status: unread
---

# PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090

## Summary

PocketRL reduces RLVR training memory by 84% via two techniques: ActGRA projects gradients and optimizer states onto activation-space QR bases (retaining far more gradient signal than random projections), and 16-bit weight training with per-weight rounding-error tracking prevents small RL updates from vanishing. Together these enable training a competitive 7B model on a single RTX 5090 in under 8 hours for $4.71, cutting 27B per-step costs by 77% and removing the multi-GPU requirement from RLVR research.

## Key Contributions

- **ActGRA**: projects each layer's gradient and optimizer state onto a small basis fitted to the layer's input activations via QR factorization; retains more gradient signal than random projections used in prior memory-efficient methods
- **Rounding-error weight training**: stores an extra half-byte per 16-bit weight to carry rounding error, preventing small RL gradient updates from being lost to quantization
- 84% memory reduction for 7B training; $4.71 per 7B training run on a single RTX 5090
- 77% reduction in per-step cost for 27B models vs comparable codebases

## Relevance

Directly extends the GRPO training efficiency cluster (Precog-RM early stopping, Durian normalization stability) to the hardware/memory axis: Precog-RM reduces FLOPs via early stopping, Durian reduces wasted gradient from normalization instability, and PocketRL removes the multi-GPU requirement entirely. Connects to the Dec 7 search thread on GRPO/RLVR training economics.

## My Thoughts

<!-- Add your own notes here -->
