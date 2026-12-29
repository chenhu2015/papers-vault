---
title: "GRIT: Gradient Masking for Visually Misgrounded Tokens in Text-Rich Reasoning"
authors: ["Chanseul Cho", "Noori Bae", "Dongheon Lee", "Youngmin Ro"]
date: 2026-12-29
arxiv_id: "2610.41629v1"
url: "http://arxiv.org/abs/2610.41629v1"
score: 0.82
topics: [GRPO, multimodal models, vision language models, VLM, reward model, RLHF]
status: unread
---

# GRIT: Gradient Masking for Visually Misgrounded Tokens in Text-Rich Reasoning

## Summary

Standard RLVR rewards only final-answer correctness, reinforcing both well-grounded and misgrounded visual reasoning equally; the paper defines Correct-but-Visually-Misgrounded Reasoning (CVMR) and shows these tokens have systematically distinct attention patterns detectable at token level. GRIT masks gradient contributions from CVMR tokens during RLVR, forcing the model to rely on genuine visual evidence; it also introduces GRIT-Bench for systematic evaluation across text length and reasoning depth, demonstrating improved reasoning accuracy and grounding fidelity over existing RLVR methods.

## Key Contributions

- CVMR definition: correct final answer despite visually misperceived intermediate steps — standard RLVR reinforces these equally with correctly-grounded reasoning
- Token-level attention analysis reveals CVMR tokens have distinct, separable attention patterns from well-grounded tokens
- GRIT: gradient masking of CVMR tokens forces optimization pressure toward visually grounded trajectories
- GRIT-Bench: new benchmark with systematic variation of text length and visual reasoning depth for evaluation

## Relevance

A mechanistic complement to VEP-RL (also in today's digest): both identify and suppress problematic visual reasoning patterns in RLVR, but from different directions — VEP-RL finds which visual tokens are causally important and amplifies them, while GRIT finds which reasoning steps are misgrounded and suppresses their gradients. Together they frame the core challenge of text-rich RLVR for VLMs: ensuring the model uses visual evidence rather than text-side shortcuts.

## My Thoughts

<!-- Add your own notes here -->
