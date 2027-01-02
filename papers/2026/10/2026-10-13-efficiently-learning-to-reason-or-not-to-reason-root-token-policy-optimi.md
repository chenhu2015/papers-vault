---
title: "Efficiently Learning To Reason or Not to Reason: Root-token Policy Optimization for Adaptive Thinking"
authors: ["Taehyeon Kim", "Hyunsoo Lee", "Youngsoo Jang", "Moontae Lee"]
date: 2026-10-13
arxiv_id: "2610.17767v1"
url: "http://arxiv.org/abs/2610.17767v1"
score: 0.76
topics: [RL training, agentic RL, GRPO, LLM agent]
status: unread
---

# Efficiently Learning To Reason or Not to Reason: Root-token Policy Optimization for Adaptive Thinking

## Summary

RPO (Root-token Policy Optimization) trains only the initial <think> root token via group relative reward and group-wise advantages, enabling LRMs to self-determine when to reason rather than allocating uniform chain-of-thought computation regardless of query difficulty. By focusing RL on this single pivotal branching point, RPO reduces training overhead and VRAM to ~2% of prior adaptive-reasoning methods while learning difficulty-aware adaptive thinking across multiple model families and scales.

## Key Contributions

- Frames adaptive reasoning as a single binary token decision: whether to invoke the <think> tag, enabling all RL training to focus on this branching point
- Uses group relative reward and group-wise advantages (GRPO-style) applied to root-token decisions across rollouts sampled at varying difficulty levels
- Achieves ~2% training compute and VRAM of prior adaptive-reasoning methods while matching or improving difficulty-aware performance across multiple model families and scales
- Demonstrates that the when-to-reason decision is learnable efficiently without full policy optimization over the entire reasoning trace

## Relevance

RPO represents a third token-level RL intervention family alongside EG-SPO (token entropy gates gradient routing throughout a sequence) and SN-Bridge (shadow token normalization for off-policy stability): where EG-SPO and SN-Bridge operate on all tokens during generation, RPO collapses the RL target to a single routing token at the very start. Together they suggest a continuum from single-decision RL to per-token RL, with efficiency-quality tradeoffs at each point.

## My Thoughts

<!-- Add your own notes here -->
