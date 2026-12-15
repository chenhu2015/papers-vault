---
title: "Safety Alignment for Reasoning Models via Segment-aware Reinforcement Learning with On-Policy Self-Reflective Distillation"
authors: ["Yichen Sun", "Qirui Liu", "Licheng Pan", "Xuekun Zhang", "Lei Liu", "Yue Shen", "Zhixuan Chu"]
date: 2026-12-15
arxiv_id: "2612.12990"
url: "http://arxiv.org/abs/2612.12990v1"
score: 0.80
topics: [RLHF, RL training, agentic RL, reward model, RLAIF]
status: unread
---

# Safety Alignment for Reasoning Models via Segment-aware Reinforcement Learning with On-Policy Self-Reflective Distillation

## Summary

VISOR proposes safety alignment for large reasoning models by combining segment-aware RL with on-policy self-reflective distillation. Separate verifiers score reasoning-trace and final-answer segments independently, applying segment-specific advantages only to their corresponding tokens; a reflector constructs instance-wise privileged information from the sampled response and verifier reward to condition the same policy in teacher mode, providing dense token-level updates within each segment. The method improves safety alignment while better preserving helpfulness and reasoning capability compared to baselines that treat the full trajectory uniformly.

## Key Contributions

- Segment-aware RL: separate verifiers for reasoning and final-answer segments; advantages applied only to their own tokens
- Instance-wise privileged information: reflector constructs teacher conditioning from sampled response + verifier reward (not fixed/manual privileged info)
- Dense token-level updates within each segment via distribution gap between teacher and student
- Empirical: improves safety while preserving reasoning capability, unlike uniform-trajectory baselines

## Relevance

Connects to three live threads: (1) OPSD dynamics — VISOR uses on-policy self-distillation for reasoning models, introducing segment-aware segmentation as a structural analogue to the sparsity result in "Learning without Overwriting" (today); (2) segment/masked supervision — the segment-aware advantage is a principled version of the masked-supervision question from SyntheticAgentTraceQA (Dec 13) and "Trajectory Supervision" (today's search), applied now at the safety-alignment level; (3) RLHF training dynamics — instance-wise privileged information from sampled behavior echoes H-Search's harness-grounded self-distillation architecture.

## My Thoughts

<!-- Add your own notes here -->
