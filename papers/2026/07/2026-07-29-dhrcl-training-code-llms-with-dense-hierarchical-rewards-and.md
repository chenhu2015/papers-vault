---
title: "DHRCL: Training Code LLMs with Dense Hierarchical Rewards and Curriculum Learning"
authors: ["Shuhang Wang", "Ziming Li", "Hui Cheng"]
date: 2026-07-29
arxiv_id: "2607.26457"
url: "https://arxiv.org/abs/2607.26457"
score: 0.80
topics: [RL training, reinforcement learning, GRPO, reward model, agentic]
status: unread
---

# DHRCL: Training Code LLMs with Dense Hierarchical Rewards and Curriculum Learning

## Summary

DHRCL organizes four code-quality reward signals (syntax validity, executability, functional correctness, structural organization) into a predefined curriculum with validation-adaptive stage durations and stage-aware token weighting, addressing the sparsity of binary test-pass rewards in code RL. On Qwen3-8B under KodCode protocol, DHRCL outperforms VeRPO by 1.1pp and requires 45% fewer GPU hours than GRPO to reach the same validation target. Stage-order ablations confirm that curriculum ordering matters: skipping execution before pass stages degrades all metrics.

## Key Contributions

- Four hierarchically ordered reward signals for code: Syntax → Execution → Pass & Structural stages; functional correctness retained throughout as persistent signal
- Validation-adaptive stage duration: each stage runs until a held-out validation target is met, avoiding fixed epoch budgets that stall on easy stages or rush hard ones
- Stage-aware token weighting: emphasizes established decisions early, distributes execution feedback uniformly, upweights novel decisions late
- 45% GPU-hour reduction vs. GRPO to reach the same validation accuracy; +1.1pp over VeRPO on Qwen3-8B

## Relevance

DHRCL is a direct complement to Dec 31's Step-Opt++ follow-up: where Step-Opt++ repairs zero-gradient rollouts reactively (resampling truncated trajectories), DHRCL avoids the zero-reward cold-start regime by constructing a dense curriculum where syntax and execution rewards are always positive — ensuring the policy receives gradient signal before it can generate correct final outputs. The 45% GPU efficiency gain is notable given the Dec 2026 discussion of compute cost in dense-signal RL approaches.

## My Thoughts

<!-- Add your own notes here -->
