---
title: "Advantage Matching: A General Reinforcement Learning Framework for LLM Reasoning"
authors: ["Kien Do", "Tu Nguyen", "Vu-An Hoang", "Cuong Pham", "Trung Le", "Khoat Than", "Dieu Hoang Vu", "Tuc Nguyen"]
date: 2026-11-28
arxiv_id: "2611.38931v1"
url: "https://arxiv.org/abs/2611.38931"
score: 0.82
topics: [agentic RL, RL training, RLHF, GRPO, PPO]
status: unread
---

# Advantage Matching: A General Reinforcement Learning Framework for LLM Reasoning

## Summary

Advantage Matching derives a family of KL-regularized RL objectives from the principled insight that the optimal policy ratio equals the exponentiated soft advantage, yielding a training target that directly aligns these two quantities. The framework supports critic-free optimization, trajectory-level (rather than token-level) reasoning, and seamless integration of off-policy and offline data, addressing core limitations of GRPO/PPO-style surrogate objectives. Empirical improvements are demonstrated on diverse mathematical reasoning and code generation benchmarks across multiple model families.

## Key Contributions

- Policy ratio = exponentiated soft advantage in KL-regularized RL; Advantage Matching directly minimizes their gap as a training objective
- Yields a family of stable, flexible objectives supporting: critic-free optimization, trajectory-level dependencies, off-policy/offline data integration
- Addresses GRPO's reliance on group-relative approximation and PPO's reliance on surrogate objectives and clipping
- Demonstrated improvements on math reasoning and code generation benchmarks across model families

## Relevance

Extends the RLHF training dynamics cluster with a principled unification that connects GRPO's group-relative advantage approximation and PPO's value-function-based advantage under the same KL-regularized RL lens. The trajectory-level optimization angle is a complementary axis to Advantage Matching's token-level predecessors (TACA, ConCal) and the critic-free design connects to Precog-RM's early-stopping (Dec 5) — both reduce critic dependence, but through different mechanisms.

## My Thoughts

<!-- Add your own notes here -->
