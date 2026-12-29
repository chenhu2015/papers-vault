---
title: "Break the Loop with Good Attention: Visual-Attention-Based Probes in GRPO Rewards to Mitigate Repetition Collapse"
authors: ["Isabella Shapland", "Hardy Chen", "Cihang Xie", "Yuyin Zhou"]
date: 2026-12-29
arxiv_id: "2612.06666v1"
url: "http://arxiv.org/abs/2612.06666v1"
score: 0.82
topics: [GRPO, multimodal models, vision language models, VLM, reward model]
status: unread
---

# Break the Loop with Good Attention: Visual-Attention-Based Probes in GRPO Rewards to Mitigate Repetition Collapse

## Summary

VLMs trained with GRPO exhibit repetition collapse on hard or OOD inputs when attention drifts from image tokens to previously generated text; layer-head attention patterns predict response correctness but are imperfect signals for direct reward shaping. FT-GRPO uses a frozen attention probe that intervenes only within reward-tied rollouts via order-preserving advantage perturbation, leaving non-tied rollouts vanilla-equivalent; on Qwen3-VL-8B-Thinking it improves in-domain accuracy 3.4pp and 7-benchmark OOD mean 2.4pp while reducing 4-gram repetition by roughly one-third.

## Key Contributions

- Identifies attention drift from image → generated text as the mechanistic cause of GRPO repetition collapse in VLMs
- Frozen attention probe (no new grounding annotations) predicts correctness reliably enough to use as tie-breaking signal
- Order-preserving advantage perturbation: only acts within reward-tied rollout groups, leaving vanilla GRPO otherwise unchanged
- Ablations show random or repetition-only controls don't replicate the joint accuracy+repetition gain — attention specificity matters

## Relevance

Connects to the Dec 26 "Seeing is Not Necessary" paper (attention-based analysis of VLM RLVR gains) and the Dec 28 Isothermal PG paper (gradient-level intervention to prevent training collapse). FT-GRPO offers a lightweight, training-compatible alternative to entropy-based orthogonal projection for preventing GRPO failure modes in VLMs specifically.

## My Thoughts

<!-- Add your own notes here -->
