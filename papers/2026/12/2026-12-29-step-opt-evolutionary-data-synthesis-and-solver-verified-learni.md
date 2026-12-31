---
title: "Step-Opt++: Evolutionary Data Synthesis and Solver-Verified Learning for LLM-Based Optimization Modeling"
authors: ["Junran Pan", "Yang Wu", "Yifan Zhang", "Yang Huang", "Ning Xu", "Jian Cheng"]
date: 2026-12-29
arxiv_id: "2612.46786"
url: "https://arxiv.org/abs/2612.46786"
score: 0.75
topics: [GRPO, RLVR, agentic RL, reward model, tool use]
status: unread
---

# Step-Opt++: Evolutionary Data Synthesis and Solver-Verified Learning for LLM-Based Optimization Modeling

## Summary

Step-Opt++ addresses three failure modes in LLM-based optimization modeling (simple training corpora, semantic validation gaps, and sparse RLVR signal on hard problems) through Evolutionary Data Synthesis and Self-Imitation GRPO. Self-Imitation GRPO locally repairs failed rollouts by resampling from execution-guided truncation points and imitating solver-verified fixes with difficulty-aware weights — a direct solution to the zero-gradient regime where all rollouts fail and standard GRPO stalls. Built on Qwen3-8B, it achieves 81.76% average accuracy across seven benchmarks vs. 70.24% for the previous state-of-the-art.

## Key Contributions

- Evolutionary Data Synthesis: meta-controller Planner evolves a small seed pool into a structurally diverse corpus by progressively introducing complex modeling elements
- Dual-Reflector: verifies both problem descriptions and solver implementations, filtering executable-but-semantically-wrong instances
- Self-Imitation GRPO: repairs failed rollouts by resampling from execution-guided truncation points; imitates solver-verified fixes with difficulty-aware weights
- Qwen3-8B to 81.76% average accuracy across seven OR benchmarks, +11.5pp over prior SOTA

## Relevance

Self-Imitation GRPO directly addresses the same zero-advantage-zone failure mode that TRACE (Dec 29) solved with in-context self-guidance, but via a different mechanism: rather than generating a continuation from failed drafts, it finds execution-guided truncation points and resamples locally. These two papers form a pair of complementary solutions to the fundamental problem that hard prompts produce zero gradient in standard GRPO training.

## My Thoughts

<!-- Add your own notes here -->
