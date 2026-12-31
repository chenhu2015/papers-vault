---
title: "Darwin-Claw: Environment-Adaptive Experience Consolidation for Recursively Self-Evolving Agents"
authors: ["Mingze Yin", "Xiaohan Wang", "Dian Li", "Longfei Luo", "Jiahong Yan", "Yiheng Zhu", "Chang-Yu Hsieh"]
date: 2026-10-16
arxiv_id: "2610.23574"
url: "https://arxiv.org/abs/2610.23574"
score: 0.80
topics: [agentic RL, LLM agent, RL training, agentic]
status: unread
---

# Darwin-Claw: Environment-Adaptive Experience Consolidation for Recursively Self-Evolving Agents

## Summary

Darwin-Claw addresses the failure of indiscriminate trajectory injection in self-evolving agents by introducing a Hierarchical Experience Consolidation System that extracts fine-grained error attributions and generalizes them into dynamically updated prototype vectors used as context-sensitive interaction patches and explicit skill refinement signals. Grounded in iterative agent-actor and evolver-critic co-adaptation, the framework provides controllable, stable continual evolution without manual curation and is compatible with mainstream agent systems. Extensive experiments on WildClawBench demonstrate substantial performance improvements and establish a pathway for user-centric agent adaptation in real-world ecosystems.

## Key Contributions

- Hierarchical Experience Consolidation System: extracts error attributions from episodic experience and generalizes them into prototype vectors
- Agent-actor and evolver-critic co-adaptation loop for controllable, recursively self-improving evolution
- Prototype vectors serve dual purpose: context-sensitive perception patches and explicit skill refinement optimization signals
- Zero manual curation required; compatible with mainstream agent frameworks; evaluated on WildClawBench

## Relevance

Darwin-Claw is a direct follow-up to the SkillGLoW theme from Dec 30: where SkillGLoW used a commit gate to prevent skill library degradation, Darwin-Claw uses prototype vectors from error attribution to systematically distill what's worth keeping. Both papers address the same failure mode — raw trajectory injection degrades self-improving agents — but via complementary mechanisms.

## My Thoughts

<!-- Add your own notes here -->
