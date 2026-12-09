---
title: "Failure Broadens, Success Sharpens: Continual Adaptation of Tool-Use Agents Across Diverse Tasks with Dual-Polarity Memory"
authors: ["Tianmai M. Zhang", "Hoda Shajari", "Amr Hendy", "Xiaohu Liu", "Piyush Behre", "Omar Zia Khan", "Ankur Gupta"]
date: 2026-11-25
arxiv_id: "2611.33612"
url: "https://arxiv.org/abs/2611.33612"
score: 0.80
topics: [agentic RL, tool use, LLM agent]
status: unread
---

# Failure Broadens, Success Sharpens: Continual Adaptation of Tool-Use Agents Across Diverse Tasks with Dual-Polarity Memory

## Summary

DualPM (Dual-Polarity Memory with Periodic Maintenance) is a retrieval-free memory workflow for continual tool-use agent adaptation that generates procedural memory from both successes and failures within each trajectory, then consolidates memory periodically to prevent explosion under a fixed capacity budget. Online prequential evaluation reveals that failure memory broadens task coverage while success memory streamlines execution, and combining both polarities captures both benefits; DualPM further enables cross-domain memory generalization and is portable enough to improve external benchmarks like EvoMemBench.

## Key Contributions

- Empirical characterisation of dual-polarity memory utility: failures broaden coverage, successes sharpen execution — both are necessary
- Retrieval-free architecture: no external database or similarity search at inference; memory accessed as direct context
- Periodic maintenance under fixed capacity budget prevents memory explosion in long heterogeneous task streams
- Cross-domain memory generalization demonstrated across heterogeneous multi-domain tool-use tasks; EvoMemBench portability confirms general applicability

## Relevance

Directly on the LifeMem follow-up thread: LifeMem (Dec 8) clusters trajectories into workflow-level skills for cross-environment transfer; DualPM takes a complementary approach — instead of clustering, it maintains two typed memory pools (success/failure) and merges them via reflection, preventing catastrophic forgetting without explicit skill abstraction. Together they characterize two design axes for lifelong procedural agent memory: skill abstraction (LifeMem) vs. polarity-aware episodic retention (DualPM).

## My Thoughts

<!-- Add your own notes here -->
