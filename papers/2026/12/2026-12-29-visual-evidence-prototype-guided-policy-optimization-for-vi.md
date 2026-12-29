---
title: "Visual Evidence Prototype-Guided Policy Optimization for Visual Reasoning"
authors: ["Wenyi Xiao", "Xinchi Xu", "Cong Qian", "Zexin Hu", "Leilei Gan", "Fei Wu"]
date: 2026-12-29
arxiv_id: "2611.40402v1"
url: "http://arxiv.org/abs/2611.40402v1"
score: 0.82
topics: [GRPO, multimodal models, vision language models, VLM, reward model, agentic RL]
status: unread
---

# Visual Evidence Prototype-Guided Policy Optimization for Visual Reasoning

## Summary

VEP-RL derives Visual Evidence Prototypes by aggregating attention distributions over visual tokens from correct vs. incorrect on-policy rollouts, contrasting them to identify which image tokens drive correct reasoning — masking only the top 10% of VEP-identified tokens reduces accuracy by 20–28pp. These prototypes reweight trajectory-level updates and redistribute token-level credit in RLVR without requiring external region annotations, improving average accuracy by 2.44–3.24pp over the strongest baselines across 14 visual reasoning benchmarks including OOD evaluation.

## Key Contributions

- Visual Evidence Prototypes: per-question success/failure attention aggregates contrasted to identify key visual tokens — derived entirely from on-policy rollouts, no region labels
- Empirical proof of token importance: intervening on top 10% VEP tokens drops accuracy 20–28pp, confirming VEPs identify causally relevant image regions
- Trajectory reweighting + token-level credit redistribution using VEP signal in RLVR optimization
- Consistent OOD improvement: gains hold on external benchmarks not seen during training

## Relevance

Closely related to the Dec 26 "Seeing is Not Necessary" finding — that paper showed RLVR gains are often language-side rather than visual. VEP-RL directly addresses the mechanism: by identifying and privileging genuinely visual tokens in gradient updates, it forces visual grounding to actually improve. Also connects to the Dec 28 FocalRL thread (token-level credit assignment from trajectory outcomes).

## My Thoughts

<!-- Add your own notes here -->
