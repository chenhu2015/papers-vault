---
title: "Probe-Guided Reinforcement Learning for Vision-Language Models"
authors: ["(SPIRO authors)"]
date: 2026-12-12
arxiv_id: "2612.20130v1"
url: "http://arxiv.org/abs/2612.20130v1"
score: 0.88
topics: [agentic RL, reward model, GRPO, VLM, vision-language, RLHF, multimodal]
status: unread
---

# Probe-Guided Reinforcement Learning for Vision-Language Models

## Summary

SPIRO trains lightweight probes on a frozen VLM's activations and uses them as token-span intrinsic rewards for GRPO fine-tuning — the first framework to repurpose interpretability probes as RL rewards. Across five VLMs, SPIRO reduces hallucinations by 37.14% on MSCOCO and 32.23% on out-of-distribution DOCCI, using only 1,200 images and 300 training steps. Probes transfer across datasets (42.59% on Open Images) and the approach extends to VQA object-existence and multimodal reasoning tasks.

## Key Contributions

- Lightweight probes trained on frozen VLM activations, used as dense token-span reward signals for GRPO
- Cross-dataset probe transfer: probes trained on MSCOCO transfer to DOCCI and Open Images without retraining
- 37.14% hallucination reduction on MSCOCO with only 1,200 images and 300 training steps
- Extends beyond captioning to VQA object-existence prediction and multimodal reasoning

## Relevance

Directly extends the Dec 29 visual grounding cluster (FT-GRPO, VEP-RL, GRIT), all of which address VLM RL grounding failures. SPIRO approaches the same problem from a mechanistic interpretability angle — probes read internal representations to generate intrinsic reward — complementing FT-GRPO's attention probe approach and VEP-RL's on-policy attention contrast. Together, these form a coherent paradigm: internal VLM activations contain reliable grounding signal that can substitute for costly external verifiers.

## My Thoughts

<!-- Add your own notes here -->
