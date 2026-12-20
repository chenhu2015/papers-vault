---
title: "Group-in-Group Policy Optimization for LLM Agent Training"
authors: ["Lang Feng", "Zhenghai Xue", "Tingcong Liu", "Bo An"]
date: 2025-05-16
arxiv_id: "2505.10978v3"
url: "http://arxiv.org/abs/2505.10978v3"
score: 0.83
topics: [GRPO, agentic RL, agentic, LLM agent, RL training]
status: unread
---

# Group-in-Group Policy Optimization for LLM Agent Training

## Summary

GiGPO introduces a two-level group-based RL structure for LLM agent training: episode-level macro advantage from complete trajectory groups, plus step-level micro advantage via anchor state grouping that retroactively identifies repeated environment states across trajectories. This hierarchical design achieves fine-grained credit assignment without auxiliary models or extra rollouts, gaining >12% on ALFWorld and >9% on WebShop over GRPO at equal GPU memory overhead.

## Key Contributions

- Two-level advantage estimation: macro (episode-level trajectory groups) and micro (step-level anchor state groups)
- Anchor state grouping: retroactively constructs step groups by identifying identical environment states across trajectories — no extra rollouts needed
- Critic-free, low-memory design preserving all benefits of group-based RL
- Evaluated on ALFWorld, WebShop (agent benchmarks), and search-augmented QA with Qwen2.5-1.5B/3B/7B

## Relevance

Directly advances the user's core interest in GRPO and agentic RL by solving the sparse-reward, long-horizon credit assignment problem without the variance of history-mixing in standard step-level methods. Follows naturally from the WER/PACE/SkillApt cluster (Dec 19) on execution-feedback and step-level RL signals.

## My Thoughts

<!-- Add your own notes here -->
