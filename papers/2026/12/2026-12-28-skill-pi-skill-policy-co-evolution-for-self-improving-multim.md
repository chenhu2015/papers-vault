---
title: "Skill-π: Skill-Policy Co-Evolution for Self-Improving Multimodal Reasoning"
authors: ["Pingyi Miao", "Xianliang Chen", "Yunbo Wang", "Yuxin Peng"]
date: 2026-12-28
arxiv_id: "2612.32245v1"
url: "https://arxiv.org/abs/2612.32245"
score: 0.85
topics: [agentic RL, multimodal models, vision-language models, VLM, GRPO, reward model]
status: unread
---

# Skill-π: Skill-Policy Co-Evolution for Self-Improving Multimodal Reasoning

## Summary

Skill-π frames multimodal self-improvement as skill-policy co-evolution: a shared MLLM policy jointly performs skill selection, utilization, and evolution, turning self-generated experience into a growing reusable skill library rather than discarding trajectories after a single use. Stage-specific credit assignment provides learning signals based on the downstream consequences of each skill-selection and skill-execution decision, breaking the stagnation of trajectory-centric methods on persistently unresolved samples. Skill-π achieves 3x higher evolutionary efficiency and 2.7x greater data efficiency than existing self-improvement methods across mathematical, chart/document, and general multimodal reasoning benchmarks.

## Key Contributions

- Identifies a failure mode of trajectory-centric self-improvement: persistently unresolved samples receive little learning signal because successful trajectories are never reused; each round discards its own experience after one consumption
- Skill library: reusable skills extracted from self-generated successful experience; policy learns skill selection and utilization, and also evolves the library as new strategies emerge
- Stage-specific credit assignment: learning signals are conditioned on the downstream consequences of each stage's decisions (selection vs. execution) rather than treating the whole trajectory uniformly
- 3x evolutionary efficiency, 2.7x data efficiency vs. trajectory-centric baselines; stronger performance across mathematical, chart/document, and general multimodal benchmarks

## Relevance

Extends the Dec 27 self-improving synthesis thread (Cirrus-Search, C-Vis, DAEDALUS) in a qualitatively different direction: rather than synthesizing new training tasks, Skill-π reuses successful experience by abstracting it into a parameterized skill library. This addresses the fundamental waste in trajectory-centric methods — each successful trajectory is used once then forgotten — which is precisely the stagnation problem the Dec 27 papers implicitly face when the capability frontier stops advancing.

## My Thoughts

<!-- Add your own notes here -->
