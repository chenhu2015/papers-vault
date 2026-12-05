---
title: "From Outcomes to Steps: Reliable Success-Aware Critic Learning for Long-Horizon Language Agents"
authors: ["Jiaxi Liu", "Shixiong Kai", "Zhentao Tang", "Yang Li", "Yuqi Cui", "Mingxuan Yuan", "Junchi Yan"]
date: 2026-10-20
arxiv_id: "2610.27623"
url: "https://arxiv.org/abs/2610.27623"
score: 0.83
topics: [agentic RL, RL training, reward model, LLM agent]
status: unread
---

# From Outcomes to Steps: Reliable Success-Aware Critic Learning for Long-Horizon Language Agents

## Summary

SCALE augments a conventional return-estimation critic with explicit success-probability prediction at each intermediate step, converting changes in success probability into multi-step action credit via Success-GAE and modulating contributions by predictor reliability. Tested on 5 agent benchmarks and 3 model backbones, SCALE achieves up to 4.1pp gain in task success rate while improving critic estimation stability over PPO baselines.

## Key Contributions

- Introduces Success Value (SV): probability that the task will eventually be completed from a given trajectory prefix
- Success-GAE: converts Success Value changes into multi-step credit signal, modulated by predictor reliability
- Augments conventional return-value critic without replacing it; both signals compose at the PPO objective
- Demonstrates improved critic estimation and training stability alongside task performance gains across 5 benchmarks

## Relevance

Directly extends the agentic credit assignment thread (now 17 entries): where ConCal (Dec 4) targets continuation-variance distortion and MCGPO (Dec 3) uses context-matched comparisons, SCALE introduces success-probability as an intermediate dense signal that fills the gap between sparse outcome rewards and per-action credit — a complementary axis of the same problem. The Success-GAE formulation is structurally analogous to the advantage estimation in GRPO but applied to a learned success predictor.

## My Thoughts

<!-- Add your own notes here -->
