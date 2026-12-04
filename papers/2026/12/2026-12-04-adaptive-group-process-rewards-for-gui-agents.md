---
title: "Adaptive-Group Process Rewards for GUI Agents"
authors: ["Zirui Shang", "Yang Liu", "Xin Shu", "Zhi Gao", "Xinxiao Wu", "Lifeng Fan"]
date: 2026-12-04
arxiv_id: "2610.17710v3"
url: "http://arxiv.org/abs/2610.17710v3"
score: 0.86
topics: [agentic RL, GRPO, reinforcement learning, LLM agent]
status: unread
---

# Adaptive-Group Process Rewards for GUI Agents

## Summary

Proposes an adaptive-group process reward framework that dynamically partitions GUI agent trajectories into semantically coherent subgoal groups, enabling action-level and group-level reward estimation. GRPO's outcome advantage is augmented with these process rewards to provide finer-grained credit assignment, addressing sparse outcome reward limitations in long-horizon GUI agent training.

## Key Contributions

- Dynamic trajectory partitioning into semantically coherent subgoal groups (adaptive grouping)
- Two-level reward estimation: action-level (visual changes + subsequent actions within group) and group-level (subgoal completion + trajectory context)
- Group-level refinement uses all-group context to reassess subgoal contributions
- GRPO augmentation: outcome advantage + process rewards for GUI agent RL training

## Relevance

Extends the GRPO augmentation thread (MemCalib-RL, MCGPO, World-Model Errors) into the GUI domain. The dynamic subgoal grouping approach addresses the same sparse-reward credit assignment problem as other Dec 3 papers but via process reward estimation rather than credit redistribution — a complementary angle that could inform the agentic credit assignment cluster.

## My Thoughts

<!-- Add your own notes here -->
