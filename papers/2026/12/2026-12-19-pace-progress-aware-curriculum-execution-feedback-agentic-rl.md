---
title: "PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning"
authors: ["Hongyu Wang", "Li Wang", "Zhechen He", "Haotian Zhou", "Haoxuan Ma", "Haoran Xu", "Huiming Wang", "Lei Lv", "Feng Hong", "Mengyu Zhou", "Dexin Wang", "Ruihui Li", "Xiaoxi Jiang", "Guanjun Jiang"]
date: 2026-12-19
arxiv_id: "2612.23090"
url: "https://arxiv.org/abs/2612.23090"
score: 0.84
topics: [agentic RL, RL training, agentic, LLM agent]
status: unread
---

# PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning

## Summary

PACE proposes a hierarchical curriculum for agentic RL that pools partial rollouts from pre-error contexts grouped by task type and diagnosed error type, prioritising categories with the largest recent reductions in error incidence. Within each category it favours contexts with low prefix policy drift, low recent reuse, and high predictive entropy differences, then trains jointly on fresh partial and full-task rollouts via skill-conditioned on-policy self-distillation with error-incidence-scaled advantages. Evaluated on ALFWorld, WebShop, and search-based QA across two model sizes.

## Key Contributions

- Hierarchical curriculum that groups pre-error contexts by task type and diagnosed error type, scheduling by recent error-incidence reduction
- Context prioritisation within categories by prefix policy drift, recency penalty, and predictive entropy difference relative to initial task context
- Skill-conditioned on-policy self-distillation combining outcome advantages (full rollout) and skill-derived token-level advantages (partial rollout), scaled by current category error incidence
- Full-task rollouts run continuously to refresh error statistics and context pool, preventing stale curriculum priorities

## Relevance

Directly follows from the Skill-α rollback reward thread: Skill-α uses rollback reward to measure the execution delta when editing a skill; PACE uses pre-error partial rollout contexts as fine-grained execution feedback to concentrate RL exploration near failures. Together they represent two complementary mechanisms for making execution outcomes actionable training signal in agentic RL — Skill-α applies it to skill editing, PACE applies it to policy update prioritisation.

## My Thoughts

<!-- Add your own notes here -->
