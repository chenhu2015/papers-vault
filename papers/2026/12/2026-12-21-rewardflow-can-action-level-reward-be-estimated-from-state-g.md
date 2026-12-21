---
title: "RewardFlow: Can Action-Level Reward Be Estimated from State-Graph Topology in Agentic RL?"
authors: ["Xiao Feng", "Bo Han", "Zhanke Zhou", "Jiaqi Fan", "Jiangchao Yao", "Ka Ho Li", "Dahai Yu", "Michael Kwok-Po Ng"]
date: 2026-12-21
arxiv_id: "2603.18859"
url: "https://arxiv.org/abs/2603.18859"
score: 0.84
topics: [agentic RL, RL training, reward model, LLM agent]
status: unread
---

# RewardFlow: Can Action-Level Reward Be Estimated from State-Graph Topology in Agentic RL?

## Summary

RewardFlow estimates action-level rewards for agentic RL by connecting multiple trajectories for the same task through shared states (grouped by task-relevant equivalence or semantic similarity), then propagating reward backward from success states via shortest-path distance in the resulting directed state graph. State potentials decrease with graph distance to success; potential differences reward actions that bring the agent closer to success without requiring a learned process reward model or manual annotations. Graph-derived action-level advantages complement trajectory-level advantages during policy optimization, with gains on ALFWorld, WebShop, Sokoban, and search tasks at 1.47–2.39 seconds per training step on 3B policies.

## Key Contributions

- State graph construction: shared states identified across trajectories by task-relevant equivalence or semantic similarity, forming a directed graph
- Backward reward propagation: success states act as sinks; state potentials assigned by shortest-path distance; potential differences yield action-level rewards
- Critic-free: no learned process reward model required — graph topology provides the dense supervision signal
- Lightweight computation: 1.47–2.39s per training step on 3B policies; tested on ALFWorld, WebShop, Sokoban, and search benchmarks

## Relevance

Closely related to GiGPO (anchor state grouping for step-level GRPO) and G2PO (graph-structured TD credit from Dec 20): RewardFlow uses a similar shared-state graph construction but derives action-level rewards via potential differences rather than group-relative advantages or edge-centric TD errors. The three papers form a coherent cluster probing how graph structure over multi-trajectory state spaces can replace learned process reward models for agentic RL credit assignment.

## My Thoughts

<!-- Add your own notes here -->
