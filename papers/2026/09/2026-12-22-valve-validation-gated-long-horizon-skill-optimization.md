---
title: "Certified Long-Horizon Code Agent Evolution via Validation-Gated Skill Optimization"
authors: ["Yifan Wang", "Hao Cheng", "Xiaomin Li", "Yuexing Hao", "Hemanth Neelgund Ramesh", "Dongwon Jung", "Hao Tang", "Keru Wang", "Chenliang Zhou", "Qianhui Wu", "Wenlin Yao", "Ananth Grama", "Andrzej Banburski-Fahey", "Baolin Peng", "Jaron Lanier", "Jianfeng Gao"]
date: 2026-09-26
arxiv_id: "2609.32990"
url: "https://arxiv.org/abs/2609.32990"
score: 0.88
topics: [agentic RL, LLM agent, RL training, agentic]
status: unread
---

# Certified Long-Horizon Code Agent Evolution via Validation-Gated Skill Optimization

## Summary

VALVE formalizes in-context self-evolution as skill optimization and introduces a validation gate that accepts skill updates only when held-out evidence shows significant improvement without regression on earlier regimes. Applied to 1,000+ SWE tasks across GPT-5.5, Claude-4.6, and MiniMax-M2.7, VALVE achieves 14.9/16.5 average/peak success gains, reduces drawdown by 75%, and produces an 11× more compact skill bank than ungated evolution—with finite convergence guarantees.

## Key Contributions

- Formalizes in-context self-evolution with finite convergence guarantees and theoretical bounds on future-task gain and performance drawdown
- Validation gate derives required holdout sizes for a prescribed tolerance level; accepts updates only when expected-gain gate detects significant held-out improvement without loss on earlier regimes
- Reduces average drawdown by 75% and produces 11× more compact skill bank than ungated evolution across 1,000+ SWE tasks
- Demonstrates stable self-improvement over an extended evolution horizon with three frontier models (GPT-5.5, Claude-4.6, MiniMax-M2.7)

## Relevance

Directly addresses the MERA quality-gated skill admission follow-up query from Dec 21: where MERA's quality gate is empirical and task-specific, VALVE generalizes it with convergence guarantees and formal derivation of validation set sizes for prescribed drawdown tolerance. Extends the skill lifecycle stack's admission/maintenance cluster (SkillOps, Skill-α, SkillSpec) with the first certified, long-horizon formulation for SWE-scale deployments.

## My Thoughts

<!-- Add your own notes here -->
