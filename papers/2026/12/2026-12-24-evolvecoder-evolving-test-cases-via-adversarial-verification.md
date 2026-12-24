---
title: "EvolveCoder: Evolving Test Cases via Adversarial Verification for Code Reinforcement Learning"
authors: ["Chi Ruan", "Dongfu Jiang", "Huaye Zeng", "Ping Nie", "Wenhu Chen"]
date: 2026-03-13
arxiv_id: "2603.12698"
url: "https://arxiv.org/abs/2603.12698"
score: 0.78
topics: [RLHF, RLAIF, agentic RL, reward model, GRPO]
status: unread
---

# EvolveCoder: Evolving Test Cases via Adversarial Verification for Code Reinforcement Learning

## Summary

EvolveCoder proposes solution-conditioned adversarial test case evolution for code RL: test cases are iteratively mutated based on execution behaviors of candidate solutions to increase difficulty, discriminative power, and reduce redundancy; the resulting EvolveCoder-22k dataset reduces pass@1 from 43.80 to 31.22. RL training on EvolveCoder-22k improves Qwen3-4B by an average of 4.2 points across four benchmarks, outperforming strong 4B baselines. The adversarial, solution-conditioned verification is a natural complement to RESCUE's cross-implementation certification, strengthening the reward signal from both the test and the solution side.

## Key Contributions

- **Solution-conditioned evolution**: test cases are mutated specifically based on execution behaviors of current candidate solutions — not generic difficulty metrics, so mutations target actual failure modes
- **Three-axis adversarial refinement**: increases difficulty (harder to pass), improves discriminative power (better separates correct from incorrect), reduces redundancy (fewer tests carry equivalent signal)
- **EvolveCoder-22k dataset**: large-scale RL training corpus from multiple evolution rounds; pass@1 drops 12.58pp (43.80→31.22) showing substantially harder verification
- **RL training gain**: +4.2pp average on Qwen3-4B across 4 benchmarks; stable optimization vs. static test suites

## Relevance

This follows the RESCUE certification thread from Dec 23: RESCUE improves code RL by recycling failed GRPO groups via behavioral change certification. EvolveCoder addresses the complementary problem — not how to use failed rollouts but how to make verification strong enough that successful rollouts genuinely mean success. Together they bracket the code RL reward quality problem: stronger tests (EvolveCoder) + better use of failed groups (RESCUE).

## My Thoughts

<!-- Add your own notes here -->
