---
title: "SENTINEL: Weakness-Targeted Task Evolution for Training Multi-Turn Tool-Using LLM Agents"
authors: ["Ziyi Wang", "Yuxuan Lu", "Yimeng Zhang", "Yiming Qian", "Chen Luo", "Jiri Gesi", "Hanqing Lu", "Yisi Sang", "Huimin Zeng", "Manling Li", "Kai-Wei Chang", "Dakuo Wang"]
date: 2026-06-11
arxiv_id: "2606.12908v2"
url: "http://arxiv.org/abs/2606.12908v2"
score: 0.82
topics: [agentic RL, RL training, tool use, LLM agent, GRPO]
status: unread
---

# SENTINEL: Weakness-Targeted Task Evolution for Training Multi-Turn Tool-Using LLM Agents

## Summary

SENTINEL addresses the static task distribution problem in RL for tool-using LLM agents by dynamically evolving the training task set based on per-task rollout outcomes: mastered tasks become harder, never-solved tasks are decomposed into easier variants at failure loci, and partially-solved failures become new tasks. This keeps the task distribution aligned with the policy's current capability level, avoiding uninformative rollouts throughout training. With SFT followed by SENTINEL-based RL, Qwen3.5-27B improves from 25.0% to 60.8% on τ-Knowledge with consistent gains on τ²-Bench.

## Key Contributions

- Tracks per-task rollout outcome to maintain a live difficulty-annotated task pool throughout RL training
- Three adaptive operations: (1) hardening mastered tasks, (2) decomposing never-solved tasks into easier variants near failure loci, (3) converting partial-success failure steps into new tasks
- Avoids rollout budget waste on uninformative easy or impossibly hard tasks; task distribution evolves continuously with policy
- SFT + SENTINEL on Qwen3.5-27B: 25.0% → 60.8% on τ-Knowledge; tested on τ²-Bench across three domains

## Relevance

SENTINEL advances the tool-use RL training cluster by solving the static-curriculum problem that affects DualPM and similar continual adaptation methods. Where DualPM (Dec 9) adapts memory polarity to execution patterns, SENTINEL adapts the task distribution itself — complementary axes of curriculum design for multi-domain tool-use agents. The 25→60.8% gain on τ-Knowledge is among the strongest absolute gains seen in this cluster.

## My Thoughts

<!-- Add your own notes here -->
