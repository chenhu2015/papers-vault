---
title: "C-Vis: Targeted Self-Evolution of Vision-Language Models via Autonomous Curriculum Synthesis"
authors: ["Shenglang Zhang", "Xiang Ding", "Zhongjian Qiao", "Yaoyu Chang", "Junxi Huang", "Linghua Zhang", "Lingfeng Li", "Yan Huang", "Shuang Qiu"]
date: 2026-12-27
arxiv_id: "2612.15338v1"
url: "http://arxiv.org/abs/2612.15338v1"
score: 0.82
topics: [VLM, multimodal models, agentic RL, RL training, vision-language]
status: unread
---

# C-Vis: Targeted Self-Evolution of Vision-Language Models via Autonomous Curriculum Synthesis

## Summary

C-Vis steers VLM self-evolution by first diagnosing topic/difficulty gaps via a probe set, then allocating data generation budget toward weaknesses with a curriculum scheduler. A proposer+coder pipeline—both using the same backbone VLM as the solver—synthesizes targeted image-QA pairs with executable plotting code, requiring no external labels or models. C-Vis consistently outperforms strong self-evolution baselines and matches supervised RL methods at lower training cost across seven multimodal reasoning benchmarks.

## Key Contributions

- Curriculum scheduler evaluates the solver on a probe set, then allocates generation budget by topic × difficulty, prioritizing weak areas
- Proposer-coder pipeline: proposer outlines image + question; coder renders visual content via executable code — fully self-contained data synthesis
- Same backbone VLM serves as proposer, coder, and solver, eliminating dependence on larger or external models
- Matches supervised RL methods across 7 benchmarks at lower training cost

## Relevance

A key instantiation of the GUI-GENESIS self-improvement thread for VLMs: C-Vis implements the "harder-environment synthesis" loop in the multimodal visual reasoning domain. While GUI-GENESIS uses code-native GUI environments and Cirrus-Search uses web evidence graphs, C-Vis uses executable plotting code — all three independently converge on programmatic synthesis as the key to verifiable, scalable self-improvement.

## My Thoughts

<!-- Add your own notes here -->
