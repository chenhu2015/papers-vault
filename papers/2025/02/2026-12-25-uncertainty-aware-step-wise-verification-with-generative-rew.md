---
title: "Uncertainty-Aware Step-wise Verification with Generative Reward Models"
authors: ["Zihuiwen Ye", "Luckeciano Carvalho Melo", "Younesse Kaddar", "Phil Blunsom", "Sam Staton", "Yarin Gal"]
date: 2025-02-16
arxiv_id: "2502.11250"
url: "http://arxiv.org/abs/2502.11250v1"
score: 0.73
topics: [reward model, RLHF, agentic RL]
status: unread
---

# Uncertainty-Aware Step-wise Verification with Generative Reward Models

## Summary

This work proposes CoT Entropy, a novel uncertainty quantification method for generative process reward models (PRMs) in step-wise verification of multi-step reasoning, which outperforms existing UQ approaches for quantifying PRM uncertainty. Incorporating uncertainty estimates into judge-LM PRMs improves robustness against reward hacking, as uncertain verification steps can be down-weighted or flagged rather than treated as hard labels. Applied to mathematical reasoning tasks, uncertainty-aware PRMs yield more reliable step-wise verification.

## Key Contributions

- CoT Entropy: novel UQ method for generative PRMs that outperforms existing approaches in quantifying step-wise verification uncertainty
- Demonstrates that incorporating UQ improves PRM robustness against reward hacking in multi-step reasoning settings
- Applied to mathematical reasoning — uncertain PRM judgments treated as soft labels rather than hard supervision

## Relevance

Found via the CLIFT conformal certification follow-up (Dec 24): CLIFT uses conformal prediction to certify agent verification signals; this paper uses uncertainty quantification to improve PRM reliability — a complementary approach to the same problem of unreliable learned reward signals. Relevant to the core reward model interest.

## My Thoughts

<!-- Add your own notes here -->
