---
title: "What Makes a Good Rubric Reward? Reinforcement Learning for Coding Agents Beyond Correctness"
authors: ["Daniel Scalena", "Leon Engländer", "Sarra Habchi", "Patrick Lewis", "Ahmet Üstün", "Sophia Althammer"]
date: 2026-12-10
arxiv_id: "2612.16829v1"
url: "http://arxiv.org/abs/2612.16829v1"
score: 0.85
topics: [agentic RL, RL training, GRPO, reward model, agentic, LLM agent]
status: unread
---

# What Makes a Good Rubric Reward? Reinforcement Learning for Coding Agents Beyond Correctness

## Summary

This work systematically studies rubric construction strategies for coding agent RL, ranging from simple universal rubrics written once per quality dimension, through pairwise comparisons from a stronger reference agent, up to an agent that generates task-specific rubrics — applied to both patch rewards and trajectory rewards. Universal rubrics prove effective enough to steer trajectory behavior in distribution, while task-specific rubrics generalise better out-of-distribution; both approaches preserve pass@1 while significantly improving quality (e.g., reducing leftover scratch artifacts on SWE-bench Verified from 29.5% to 5.4%).

## Key Contributions

- Systematic study of rubric construction effort (universal, reference-pairwise, task-specific) for coding RL
- Applies rubric rewards at both patch level (final submission) and trajectory level (per-action)
- Higher-effort rubric construction improves OOD generalisation when grading submissions; universal rubrics suffice for in-distribution trajectory shaping
- Concrete quality improvements on SWE-bench Verified without sacrificing pass@1

## Relevance

This paper directly addresses the "rubric reward construction for GRPO" cluster (now 3 entries), providing the first empirical study of how much rubric specification effort matters for learned behavior generalisation. It frames ProCAP/TRCA/Dr.Credit's behavioral dimension designs as points on a rubric-effort spectrum, clarifying when to invest in task-specific rubric design vs. simpler universal dimensions.

## My Thoughts

<!-- Add your own notes here -->
