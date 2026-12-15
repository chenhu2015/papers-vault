---
title: "What Makes Effective Supervision in Latent Chain-of-Thought: An Information-Theoretic Analysis"
authors: ["Xinghao Chen", "Chak Tou Leong", "Wenjin Guo", "Jian Wang", "Wenjie Li", "Xiaoyu Shen"]
date: 2026-12-15
arxiv_id: "2606.20075"
url: "http://arxiv.org/abs/2606.20075v1"
score: 0.84
topics: [RL training, RLHF, reward model, agentic RL]
status: unread
---

# What Makes Effective Supervision in Latent Chain-of-Thought: An Information-Theoretic Analysis

## Summary

This paper analyses latent chain-of-thought supervision from an information-theoretic perspective, identifying a "dual collapse": gradient attenuation along the optimisation path and representational drift in the latent space. It decomposes process supervision into Trajectory Supervision (dense stepwise signals) and Space Supervision (geometric structure preservation), introduces the Unified Latent Probe (ULP) measuring mutual information between latent trajectories and explicit reasoning steps, and establishes an Information-Performance Binding: reasoning accuracy is directly tied to the information fidelity retained in the latent chain.

## Key Contributions

- Dual-collapse diagnosis: gradient attenuation + representational drift as the two failure modes of latent CoT
- Decomposition of process supervision into Trajectory Supervision and Space Supervision components
- Unified Latent Probe (ULP): a probe measuring mutual information between latent trajectories and explicit reasoning steps
- Information-Performance Binding: empirical demonstration that reasoning accuracy tracks information fidelity

## Relevance

Directly on the V-information thread opened by the Dec 14 automatisation paper (which used V-information to measure how much usable information student reasoning provides about the correct answer). That paper measured V-information at the output level; this paper introduces ULP to measure mutual information within latent trajectories, extending the information-theoretic characterisation to the intermediate representation level. The generative-reconstruction vs geometric-compression finding (generative reconstruction better preserves information capacity) also connects to the Space Supervision result.

## My Thoughts

<!-- Add your own notes here -->
