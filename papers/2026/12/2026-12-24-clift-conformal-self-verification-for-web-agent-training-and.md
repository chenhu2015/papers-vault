---
title: "CLIFT: Conformal Self-Verification for Web Agent Training and Test-Time Scaling"
authors: ["Yifan Zhang", "Yutong Dai", "Viraj Prabhu", "Zhiyuan Hu", "Ran Xu", "Zeyuan Chen"]
date: 2026-10-05
arxiv_id: "2610.06829"
url: "https://arxiv.org/abs/2610.06829"
score: 0.87
topics: [agentic RL, reward model, RLAIF, LLM agent]
status: unread
---

# CLIFT: Conformal Self-Verification for Web Agent Training and Test-Time Scaling

## Summary

CLIFT introduces conformal self-verification for web agents: the agent answers natural-language verification questions about its own rollouts, and a Compositional Conformal Certifier filters question signals whose URL-conditional evidence agrees with a training-time judge, assigning signed trust weights via polarity-aware lift. The certified bank doubles as a judge-free test-time scaling signal through Conformal Trajectory Selection, enabling state-of-the-art results on WebArena Infinity and VisualWebArena — including cross-model transfer from an open model to GPT-5.5. The core insight directly extends RESCUE's cross-implementation certification: conformal self-verification is a principled statistical machinery for converting costly judge feedback into reusable, transferable reward signals across agents.

## Key Contributions

- **Compositional Conformal Certifier (CCC)**: filters self-verification question signals by requiring URL-conditional evidence to agree with training-time judge; computes signed trust weights via polarity-aware lift
- **Training integration**: certified verifier scores blend into per-step rewards without ever subtracting from the judge baseline — a one-sided additive constraint
- **Conformal Trajectory Selection (CTS)**: at test time, frozen certified bank evaluates greedy + diverse retry rollouts via conservative majority-vote rule, eliminating judge calls
- **Cross-model transfer**: bank trained on open model transfers zero-shot to GPT-5.5 on VisualWebArena, achieving state-of-the-art under canonical harness

## Relevance

This follows the RESCUE certification thread from Dec 23: RESCUE recycles failed GRPO groups via cross-implementation behavioral transfer; CLIFT generalizes this to web agents using conformal prediction to certify which self-verification signals reliably proxy for judge feedback. Both papers share the core insight that cross-environment reproducibility is a principled way to convert expensive oracle labels into scalable reward signals.

## My Thoughts

<!-- Add your own notes here -->
