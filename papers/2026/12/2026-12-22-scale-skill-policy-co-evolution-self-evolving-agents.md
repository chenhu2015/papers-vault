---
title: "Learning to Evolve: Skill-Policy Co-Evolution for Self-Evolving Agents"
authors: ["Xingyuan Hua", "Sheng Yue", "Yuyao Wang", "Ju Ren"]
date: 2026-12-19
arxiv_id: "2612.32082"
url: "https://arxiv.org/abs/2612.32082"
score: 0.80
topics: [LLM agent, agentic RL, RL training, agentic]
status: unread
---

# Learning to Evolve: Skill-Policy Co-Evolution for Self-Evolving Agents

## Summary

SCALE addresses evolutionary stagnation in self-evolving LLM agents by evaluating candidate skills through their effect on long-term policy evolution: a skill-conditioned velocity field models how each skill transforms the trajectory distribution, and an evolution-aware reward is constructed via Wasserstein distance to a reward-reweighted target distribution. Evaluated on nine benchmarks spanning scientific reasoning, coding, agentic tasks, GUI control, and real-world environments, SCALE consistently surpasses existing methods across diverse model scales.

## Key Contributions

- Identifies evolutionary stagnation as a failure mode where skill-extraction quality degrades and skill extraction becomes misaligned with policy optimization across successive evolution rounds
- Skill-conditioned velocity field models how each candidate skill transforms the trajectory distribution, enabling evaluation by long-term policy evolution effect rather than immediate task performance
- Evolution-aware reward via Wasserstein distance to a reward-reweighted target distribution grounds skill selection in distributional shift toward high-reward trajectories
- Demonstrates strong active learning capability from interaction across 9 benchmarks spanning coding, agentic, GUI, and scientific domains

## Relevance

Extends the skill-aware RL adaptation thread (SPACE, MERA) with an explicit velocity field formulation—where SPACE uses programmatic skills as chunk-boundary supervision and MERA uses SkillBook distillation cycles, SCALE introduces a distributional criterion for skill admission that evaluates skills by their evolution effect rather than immediate task gain. The velocity field connects to the SPACE action chunking follow-up query, suggesting that trajectory distribution shaping is a unifying principle across both chunking and skill selection.

## My Thoughts

<!-- Add your own notes here -->
