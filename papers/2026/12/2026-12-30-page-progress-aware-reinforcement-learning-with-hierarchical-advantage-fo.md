---
title: "PAGE: Progress-Aware Reinforcement Learning with Hierarchical Advantage for Long-Horizon GUI Agents"
authors: ["Qingliang Zhang", "Yongqian Sun", "Yuanhong Cai", "Xiaohui Nie", "Jiaju Wang", "Yu Luo", "Jiamin Jiang", "Zhekang Chen", "Yaozheng Fang", "Meng Wang", "Chaobo Xian", "Peng Li", "Dan Pei"]
date: 2026-12-30
arxiv_id: "2612.48089v1"
url: "http://arxiv.org/abs/2612.48089v1"
score: 0.87
topics: [agentic RL, RL training, GRPO, reward model, VLM, vision-language]
status: unread
---

# PAGE: Progress-Aware Reinforcement Learning with Hierarchical Advantage for Long-Horizon GUI Agents

## Summary

PAGE addresses GRPO's binary outcome reward and uniform advantage limitations for long-horizon GUI tasks by constructing continuous progress rewards from successful trajectory criteria and computing hierarchical advantages: inter-rollout (progress-based) combined with intra-rollout subtask-level advantages via LVLM-driven segmentation. Applied to 8B SVLMs across three GUI scenarios, PAGE achieves 79.3% average success rate—16pp over GRPO baseline—with competitive performance against closed-source models.

## Key Contributions

- Derives structured evaluation criteria from successful trajectories via iterative extraction, producing stable continuous progress rewards through multi-round aggregation — no manual reward engineering
- Computes hierarchical advantage: inter-rollout progress-based (which rollout made more progress?) combined with intra-rollout subtask-level (which subtask steps were critical?) via LVLM-driven segmentation and verification
- Applies to 8B SVLM for cost-effective local GUI deployment, closing the gap to larger closed-source models; +16pp over GRPO baseline across three long-horizon GUI scenarios
- Automatic progress reward construction generalises to any trajectory-based agent task without predefined step-level labels

## Relevance

PAGE is the direct VLM/GUI counterpart to DHRCL's hierarchical code reward from Dec 2026: both decompose the reward signal across subtask boundaries and use multi-stage advantage computation beyond flat sequence-level GRPO. PAGE extends this to vision-language GUI agents with automatic reward derivation, confirming that hierarchical advantage design is a generalisable pattern across task domains.

## My Thoughts

<!-- Add your own notes here -->
