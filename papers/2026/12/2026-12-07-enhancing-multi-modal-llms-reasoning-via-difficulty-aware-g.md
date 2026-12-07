---
title: "Enhancing Multi-Modal LLMs Reasoning via Difficulty-Aware Group Normalization"
authors: ["Jinghan Li", "Junfeng Fang", "Jinda Lu", "Yuan Wang", "Xiaoyan Guo", "Tianyu Zhang", "Xiang Wang", "Xiangnan He"]
date: 2026-02-25
arxiv_id: "2602.21743"
url: "https://arxiv.org/abs/2602.21743"
score: 0.80
topics: [multimodal models, vision-language, VLM, GRPO, RLVR]
status: unread
---

# Enhancing Multi-Modal LLMs Reasoning via Difficulty-Aware Group Normalization

## Summary

Durian identifies that std-based group normalization in GRPO/RLVR is destabilized by extreme samples in multimodal settings where rewards are distorted by both perceptual and reasoning errors simultaneously. It recharacterizes each sample by visual entropy (perceptual complexity) and model confidence (reasoning uncertainty), then re-groups samples by difficulty level to share std within groups, eliminating normalization sensitivity to outliers while preserving GRPO's intra-group relative signals.

## Key Contributions

- Diagnoses the instability source: in multimodal settings, extreme samples with near-uniformly positive or negative rewards arise from perception failures, not just reasoning failures, making std-based normalization fragile
- Difficulty characterization: visual entropy measures perceptual complexity; model confidence measures reasoning uncertainty; their combination defines sample difficulty
- Difficulty-aware group normalization: re-partitions the GRPO group by difficulty level and shares std within each difficulty tier rather than the whole batch
- Consistent performance gains across multiple multimodal reasoning benchmarks without changing the GRPO objective itself

## Relevance

Extends the GRPO normalization stability arc from text-only to multimodal VLMs — complementing the RLHF training dynamics cluster. Connects the multimodal VLM interest thread (the user follows VLM/vision-language) with the GRPO/RLVR training dynamics thread, specifically addressing why text-domain GRPO improvements may fail to transfer to multimodal settings.

## My Thoughts

<!-- Add your own notes here -->
