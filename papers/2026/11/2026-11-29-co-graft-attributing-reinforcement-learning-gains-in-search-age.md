---
title: "CO-GRAFT: Attributing Reinforcement Learning Gains in Search Agents via Role-Level Policy Grafting"
authors: ["(see arxiv 2611.31185)"]
date: 2026-11-29
arxiv_id: "2611.31185v1"
url: "http://arxiv.org/abs/2611.31185v1"
score: 0.88
topics: [agentic RL, RL training, LLM agent, tool use]
status: unread
---

# CO-GRAFT: Attributing Reinforcement Learning Gains in Search Agents via Role-Level Policy Grafting

## Summary

CO-GRAFT is a reward-agnostic attribution framework that grafts RL-trained and pre-RL policy components into shared trajectories to decompose RL gains across four agent roles: reasoning, search/answer decision, query generation, and answer extraction. Using Shapley values across all 2^4 role assignments, it finds that query generation contributes at most 15% of total RL gain — instead, gains are governed by pre-RL answer validity, search retention, and model scale, shifting credit toward answer extraction in larger models and toward reasoning-decision coupling in smaller base models.

## Key Contributions

- Introduces CO-GRAFT: closed-loop co-execution of RL-trained and pre-RL policies on mutually exclusive role subsets, covering all 2^4 = 16 assignments without retraining
- Applies Shapley values + Möbius interaction terms to separate standalone role improvements from multi-role coupling
- Shows query generation is NOT the main beneficiary of RL training in search agents (≤15% of gain)
- Finds that credit distribution depends on pre-RL answer validity, model scale, and task-level search budget — not a fixed pattern

## Relevance

Directly answers the question raised by the agentic credit assignment thread: which components of a search agent benefit most from RL? Complements TACA, CO-GRAFT, and ViCARD (which assign credit during training) by diagnosing credit distribution after training via intervention, revealing structural bottlenecks invisible to end-to-end evaluation.

## My Thoughts

<!-- Add your own notes here -->
