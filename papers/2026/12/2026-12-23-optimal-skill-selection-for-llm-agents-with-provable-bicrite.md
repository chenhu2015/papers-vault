---
title: "Optimal Skill Selection for LLM Agents with Provable Bicriteria Guarantees"
authors: ["Yu Chen", "Ruishuo Chen", "Xun Wang", "Zhuoran Li", "Longbo Huang"]
date: 2026-12-23
arxiv_id: "2608.19993"
url: "https://arxiv.org/abs/2608.19993"
score: 0.83
topics: [agentic RL, LLM agent, tool use]
status: unread
---

# Optimal Skill Selection for LLM Agents with Provable Bicriteria Guarantees

## Summary

This paper gives the first theory-grounded framework for budgeted skill selection in LLM agents: skill sets are modeled with a monotone submodular benefit (complementary coverage, diminishing redundancy returns) and a linear token penalty under a hard context budget. The resulting Best Prefix Selection (BPS) algorithm achieves a (1-1/e, 1) bicriteria approximation — optimal in polynomial time — and on a BigCodeBench-based testbed reaches 0.65 success rate while the strongest baseline needs 28% more tokens to reach 0.60.

## Key Contributions

- First formal model of skill set quality: monotone submodular benefit capturing complementary coverage + diminishing redundancy returns, with linear token penalty under hard context budget
- Best Prefix Selection (BPS): polynomial-time algorithm with (1-1/e, 1) bicriteria approximation guarantee (benefit coefficient is optimal in polynomial time)
- Controlled BigCodeBench-based testbed isolating skill selection effect from model capability
- BPS + learned capability encoder: 0.65 success rate vs. strongest baselines at 28% more tokens for 0.60

## Relevance

Extends the skill lifecycle cluster (VALVE, SkillSpec, Skill-SEC, Cortex) with a theoretical foundation for the selection step itself. Where recent work addresses when to admit, evolve, or gate skills, BPS addresses which skills to load — providing the first optimality guarantee for this first-order determinant of agent token cost and task performance.

## My Thoughts

<!-- Add your own notes here -->
