---
title: "Decouple Searching from Training: Scaling Data Mixing via Model Merging for Large Language Model Pre-training"
authors: ["Shengrui Li", "Fei Zhao", "Kaiyan Zhao", "Jieying Ye", "Haifeng Liu", "Fangcheng Shi", "Zheyong Xie", "Yao Hu", "Shaosheng Cao"]
date: 2026-12-17
arxiv_id: "2602.00747v3"
url: "http://arxiv.org/abs/2602.00747v3"
score: 0.73
topics: [RL training, reinforcement learning]
status: unread
---

# Decouple Searching from Training: Scaling Data Mixing via Model Merging for Large Language Model Pre-training

## Summary

DeMix decouples pre-training data mixture search from training cost by using weighted model merging as a proxy for models trained on specific data mixtures: component models are trained once on candidate datasets, and arbitrary mixture proxies are derived via model-weight interpolation without additional training. This enables evaluation of an unlimited number of sampled mixtures at negligible marginal cost, achieving better mixture discovery than small-scale proxy-training approaches; a 22T-token DeMix Corpora with validated mixtures is released alongside.

## Key Contributions

- Model merging as mixture proxy: trains N component models once, then evaluates any candidate mixture by interpolating weights — no marginal training cost per mixture candidate
- Decoupled search: separates the mixture search phase from the training phase entirely, enabling many more search trials without proportional cost increases
- Outperforms small-scale proxy-training approaches (which suffer from train/large-scale mismatch) by using full-scale component models
- DeMix Corpora: 22T-token dataset with validated mixtures released to support open research

## Relevance

Extends the data mixture optimisation thread started by ReaDMi (Dec 16). Where ReaDMi optimises post-training data composition via 200+ proxy training runs, DeMix covers pre-training with a fundamentally different mechanism (model merging replaces proxy training altogether). Together they show that data mixture optimisation for both pre-training and post-training benefits from decoupling the search cost from full training cost, though through different technical approaches.

## My Thoughts

<!-- Add your own notes here -->
