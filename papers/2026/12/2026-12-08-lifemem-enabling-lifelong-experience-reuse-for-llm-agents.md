---
title: "LifeMem: Enabling Lifelong Experience Reuse for LLM Agents"
authors: ["Yuli Qiu", "Yutong Li", "Wei Su", "Zeming Liu", "Wanxiang Che", "Heyan Huang", "Haifeng Wang", "Yuang Guo"]
date: 2026-12-08
arxiv_id: "2609.12655"
url: "https://arxiv.org/abs/2609.12655v1"
score: 0.73
topics: [agentic RL, LLM agent, agentic]
status: unread
---

# LifeMem: Enabling Lifelong Experience Reuse for LLM Agents

## Summary

LifeMem enables LLM agents to continuously accumulate and reuse experience across diverse environments by clustering interaction trajectories into workflow-level skills that resist catastrophic forgetting. At inference time, the agent retrieves relevant skills and trajectories as context; experiments across 10 environments and 13k tasks show improved cross-task transfer and reduced forgetting compared to memory-based baselines.

## Key Contributions

- Clusters accumulated interaction trajectories by underlying workflow to extract transferable, environment-agnostic skills (addresses the cross-environment generalization gap)
- Skill + trajectory retrieval at inference time provides the agent with both procedural knowledge and concrete examples
- Addresses two failure modes simultaneously: catastrophic forgetting on seen tasks AND poor cross-environment transfer
- Evaluated at scale: 10 environments, 13k tasks, 2k newly annotated interaction trajectories

## Relevance

Extends the agentic memory with RL training cluster (E2Mem Dec 7, AdaOPD Dec 7) to the lifelong/continual learning setting: where E2Mem focuses on memory unit structure (semantic-boundary segments) and AdaOPD on efficient trajectory reuse during training, LifeMem addresses the orthogonal problem of how accumulated experience transfers across environments over an agent's lifetime. The workflow-level skill clustering connects to AdaOPD's prefix replay abstraction (both operate on trajectory structure rather than raw token sequences).

## My Thoughts

<!-- Add your own notes here -->
