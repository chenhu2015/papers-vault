---
title: "SHE: Trajectory-driven Safety Harness Evolution for LLM Agents"
authors: ["Wanying Qu", "Qinghua Mao", "Yu Li", "Jiyao Liu", "Xin Zhang", "Dadi Guo", "Yanxu Zhu", "Qingyu Liu", "Leitao Yuan", "Xi Lin", "Shanfeng Zhu", "Yanwei Fu", "Jing Shao", "Xia Hu", "Dongrui Liu"]
date: 2026-08-10
arxiv_id: "2608.09885"
url: "https://arxiv.org/abs/2608.09885"
score: 0.78
topics: [tool use, agentic, LLM agent]
status: unread
---

# SHE: Trajectory-driven Safety Harness Evolution for LLM Agents

## Summary

SHE decomposes the agent harness into four explicit safety artifacts (System Prompt, Rule Bank, Safety Memory, Tool Policy) and runs an attribution-guided evolution loop that converts trajectory failures into structured diagnoses, refines artifact-specific safety boundaries, and validates evolved harnesses. Achieves 3.1× ASR reduction versus static SafeHarness while improving benign utility, generalizing to unseen risks and transferring across agent models without additional evolution.

## Key Contributions

- Harness decomposed into four artifacts with explicit safety responsibilities and clear functional boundaries
- Attribution-guided evolution: trajectory failures → structured diagnosis → artifact-specific refinement → safety-utility validation
- 3.1× ASR reduction versus static SafeHarness; benign utility also improves
- Cross-model and cross-risk generalization: evolved harness transfers without re-evolution

## Relevance

Extends the Dec 4 harness enforcement cluster (SilentGuard, APEXA, "When Tools Fail") but from an adaptive angle: where SilentGuard uses static invariant testing and APEXA uses deterministic guards, SHE makes the harness itself a learning artifact that evolves from failure evidence. This is structurally analogous to REFLECT (Dec 3, diagnose-verify-refine loop for attribution) but applied to harness evolution rather than failure localization — both use trajectory evidence to improve agent safety.

## My Thoughts

<!-- Add your own notes here -->
