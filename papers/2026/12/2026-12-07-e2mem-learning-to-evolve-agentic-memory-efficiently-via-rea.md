---
title: "E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries"
authors: ["Haoyue Zhang", "Zeyu Liu", "Jinghe Zhao", "Hualei Zhang", "Jie Zhang", "Song Guo"]
date: 2026-12-03
arxiv_id: "2612.05645"
url: "https://arxiv.org/abs/2612.05645"
score: 0.76
topics: [agentic RL, RL training, agentic, LLM agent]
status: unread
---

# E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries

## Summary

E2Mem tackles redundancy and fragmentation in RL-trained memory agents caused by chunk-based memory that ignores cross-turn semantic dependencies. It redefines the memory unit as semantic-boundary segments to preserve continuity across turns, uses reasoning-driven construction to let agents autonomously discover optimal memory strategies, and applies RL to refine the memory management policy. On LongMemEval, this achieves a 2.7× context compression ratio with 4.1–47% accuracy gains over strong baselines.

## Key Contributions

- Identifies the root cause of RL memory agent inefficiency: memory management operates on isolated chunks, breaking cross-turn semantic continuity and causing redundancy and fragmentation
- Redefines the basic memory unit from fixed-length chunks to semantically coherent segments partitioned by semantic boundaries
- Reasoning-driven memory construction: agents autonomously explore optimal strategies rather than following pre-defined rigid rules
- RL integration for memory refinement: the RL training targets the memory management policy directly, not just the downstream task

## Relevance

Grows the "agentic memory with RL training" cluster (previously 2 entries). Unlike prior entries that focus on credit assignment or task performance, E2Mem targets the memory unit design itself — the structure that RL operates over — making it a complementary angle to end-to-end memory agent training.

## My Thoughts

<!-- Add your own notes here -->
