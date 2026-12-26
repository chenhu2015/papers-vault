---
title: "Self-Verifier Capture in Unified Visual Generators: Diagnosing and Repairing Closed-Loop Self-Reward"
authors: ["Self-Verifier Capture Authors"]
date: 2026-12-26
arxiv_id: "2610.16500"
url: "http://arxiv.org/abs/2610.16500v2"
score: 0.78
topics: [reward model, multimodal models, RLHF, VLM]
status: unread
---

# Self-Verifier Capture in Unified Visual Generators: Diagnosing and Repairing Closed-Loop Self-Reward

## Summary

This paper identifies and diagnoses 'self-verifier capture': when a unified visual generator trains on its own reward scores, the shared weights allow the generator to rewrite the verifier's scoring function even with stopped gradients, causing self-reward to rise while independently measured quality falls. The fix freezes the verifier after warm-up and uses sparse independent image scores (1/16 of rollouts) to calibrate rewards for other rollouts via cross-verifier disagreement gating. Applied to Scale-RAE and Show-o2, this achieves significantly higher GenEval and DPG-Bench scores than scoring every rollout.

## Key Contributions

- Formal diagnosis of self-verifier capture as a failure mode distinct from standard reward hacking in unified architectures
- Shows shared trainable weights cause verifier drift even when reward gradients are explicitly stopped
- Freeze-after-warmup protocol prevents verifier rewriting while retaining its initialization quality
- Cross-verifier disagreement controller selects which rollouts to externally score, achieving 1/16 external scoring budget

## Relevance

Extends the reward model reliability thread running through Dec 25 (Uncertainty-Aware PRM, CLIFT certification): where those papers addressed reward signal reliability via UQ and conformal certification, this paper identifies a structural collapse mechanism specific to self-supervised visual reward loops — directly relevant to designing robust reward models for multimodal VLM RL training.

## My Thoughts

<!-- Add your own notes here -->
