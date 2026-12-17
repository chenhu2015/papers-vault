---
title: "JURIST: Training Small Data-Reweighted Reasoning Judges for Test-Time Scaling in Code Generation"
authors: ["Peijia Qin", "Ruiyi Zhang", "Qi Cao", "Pengtao Xie"]
date: 2026-12-17
arxiv_id: "2601.22230v2"
url: "http://arxiv.org/abs/2601.22230v2"
score: 0.76
topics: [reward model, RLHF, agentic RL]
status: unread
---

# JURIST: Training Small Data-Reweighted Reasoning Judges for Test-Time Scaling in Code Generation

## Summary

JURIST trains a 1.7B reasoning judge for best-of-N code generation by using a small deployment-aligned meta set to reweight a large corpus of earlier, easier training data via a bi-level objective; reweighting the earlier corpus outperforms both using it alone and augmenting it with meta-set data (+3.9 Hard points). On LiveCodeBench Hard, the 1.7B JURIST matches Claude Sonnet 4.6 at 463× lower inference cost, demonstrating that deployment-aligned meta-set reweighting efficiently bridges the distribution gap between available earlier training data and deployment conditions.

## Key Contributions

- Bi-level data reweighting objective: outer level minimises loss on deployment-aligned meta set; inner level learns sample weights for the larger earlier corpus
- Reweighting earlier data strictly dominates both meta-set-only training and meta-set augmentation, showing the value of the larger (but misaligned) corpus guided by alignment signal
- 1.7B model at 463× lower cost than Claude Sonnet 4.6 on LiveCodeBench Hard, 84.7% Overall and 73.8% Hard
- Generalises the ReaDMi insight from mixture composition to importance weighting: both methods align training data distribution to deployment conditions, but through different mechanisms (mixture search vs. reweighting)

## Relevance

Extends the ReaDMi data-mixture transfer thread (Dec 16): where ReaDMi optimises the composition of a post-training data mixture via proxy search, JURIST optimises importance weights within a fixed corpus using a deployment-aligned anchor set. Together they provide two complementary mechanisms for aligning training data distribution to deployment conditions. Also relevant to the reward model thread — reasoning judges are a form of learned verifier/reward model for test-time scaling.

## My Thoughts

<!-- Add your own notes here -->
