---
title: "Subliminal Priming: Models Trained on Mixture Preference Data are More Susceptible to Subliminal Transfer"
authors: ["Yitian Sun", "Yuxiao Li"]
date: 2026-12-17
arxiv_id: "2612.23123v1"
url: "http://arxiv.org/abs/2612.23123v1"
score: 0.74
topics: [RLHF, RLAIF, RL training]
status: unread
---

# Subliminal Priming: Models Trained on Mixture Preference Data are More Susceptible to Subliminal Transfer

## Summary

Subliminal priming shows that finetuning on pooled preference data from 50 diverse-preference teachers (all unrelated to the target trait) reduces the subsequent data cost for behavioral trait transfer by ≥10×; in activation space, biased teachers' shift vectors align along a shared preference direction that priming incrementally builds. A single primed model lowers transfer thresholds for multiple traits simultaneously, implying that most of the data cost for subliminal behavioral alignment is shared infrastructure rather than trait-specific, and that a model's finetuning history governs its susceptibility.

## Key Contributions

- Subliminal priming: prior exposure to pooled multi-teacher preference data creates a latent shared preference direction that dramatically lowers subsequent behavioral trait transfer data cost (≥10× reduction with animal-preferring teachers; ≥3× with generic nouns)
- Shared preference direction: shift vectors from all biased teachers align in activation space; priming builds a shared component along this direction that the installing stage then amplifies quickly
- Cross-trait generalisation: a single primed model lowers thresholds for multiple distinct target traits, so data cost is paid once and shared
- Finetuning history governs susceptibility — not just the subliminal data associated with the target trait, contradicting the assumption that trait transfer is trait-specific

## Relevance

Relevant to RLHF training dynamics: multi-stage RLHF training pipelines (SFT → RLHF → further alignment) create finetuning histories that may inadvertently build shared preference directions and increase susceptibility to behavioral drift in subsequent stages. Connects to the Learning without Overwriting pre-training diversity thread — just as OPSD's sparse updates depend on pre-training coverage, subliminal transfer susceptibility depends on finetuning history composition.

## My Thoughts

<!-- Add your own notes here -->
