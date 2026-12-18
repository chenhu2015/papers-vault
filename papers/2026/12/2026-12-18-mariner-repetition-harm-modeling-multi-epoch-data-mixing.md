---
title: "MARINER: Measuring and Modeling Repetition Harm for Multi-Epoch Data Mixing"
authors: ["Pinlin Xu", "Suhas Kotha", "Kaiyue Wen", "William Held", "Percy Liang"]
date: 2026-12-18
arxiv_id: "2612.28402"
url: "http://arxiv.org/abs/2612.28402v1"
score: 0.80
topics: [RLHF, reinforcement learning, reward model]
status: unread
---

# MARINER: Measuring and Modeling Repetition Harm for Multi-Epoch Data Mixing

## Summary

MARINER is a data-mixing model for pre-training LLMs that captures the non-monotonic relationship between source upweighting and training loss by explicitly modelling each source's contribution as a benefit that levels off and a harm that grows with repetition across epochs. Unlike log-linear regression that predicts monotonic loss changes, MARINER fits small proxy runs at the full-scale repetition rate, outperforming both log-linear and boosted tree baselines on three proxy run sets across 39 sources. MARINER reduces the compute needed to match proportional mixing by 3.2–5.9× at 10^21 FLOPs and raises mean downstream accuracy to 36.4% vs. 30.1% (proportional) and 35.1% (tuned log-linear).

## Key Contributions

- Parametric model decomposing each source's loss contribution into a benefit term (diminishing) and a harm term (growing with repetition) — unlike log-linear models that miss the non-monotonic optimum
- Proxy runs designed to match the full-scale repetition rate, so harm is visible in the proxy even though the full run hasn't been executed
- No hyperparameter tuning needed for regularisation (caps, divergence penalties) since the benefit/harm decomposition naturally limits upweighting
- 3.2–5.9× compute savings over proportional mixing at 10^21 FLOPs; from Percy Liang's Stanford group

## Relevance

MARINER extends the data mixture optimisation thread (ReaDMi for post-training mixture composition, DeMix for pre-training mixture search via model merging) with a new angle: modelling the repetition harm directly within pre-training proxy runs. Where DeMix decouples search cost from training cost by using model merging as a proxy, MARINER decouples the non-monotonic optimum signal from scale by designing proxy runs that replicate the full-scale repetition rate. Together these three papers form a complete picture of data mixture optimisation: pre-training non-monotonic selection (MARINER), pre-training large-scale search (DeMix), and post-training task-aware optimisation (ReaDMi).

## My Thoughts

<!-- Add your own notes here -->
