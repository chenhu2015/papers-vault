---
title: "AdaOPD: Multi-Turn Adaptive On-Policy Distillation of LLM Agents with Prefix Replay"
authors: ["Xiaolin Zhou", "Jinbo Liu", "Zheng Luo", "Xiyang Hu"]
date: 2026-11-30
arxiv_id: "2612.00078"
url: "https://arxiv.org/abs/2612.00078"
score: 0.78
topics: [agentic RL, RL training, tool use, LLM agent]
status: unread
---

# AdaOPD: Multi-Turn Adaptive On-Policy Distillation of LLM Agents with Prefix Replay

## Summary

AdaOPD improves on-policy distillation for multi-turn LLM agents by correcting two distribution mismatches in prefix replay: replayed histories the student rarely reaches, and teacher assignments of low probability to student-generated tokens in the current turn. Both corrections derive from a KL projection over replay states, yielding adaptive history sampling and adaptive token weighting, reducing rollout cost by ~75% while achieving state-of-the-art on six math reasoning benchmarks.

## Key Contributions

- Formally derives two mismatch sources in prefix replay: (1) state-distribution mismatch (replayed histories off the student's on-policy trajectory), (2) token-prefix mismatch (teacher assigns low prob to student's preceding tokens in the current turn)
- Both corrections factorize from the same KL projection: history weight = tempered student-to-teacher likelihood ratio on teacher outputs; token-prefix weight = tempered teacher-to-student ratio on student's preceding tokens
- ~75% rollout time reduction vs. fully online OPD (amortized over replay-pool scoring)
- State-of-the-art macro-average on six benchmarks for Qwen3-8B distilled from Qwen3-30B-A3B-Instruct with Python interpreter

## Relevance

Advances the agentic RL training efficiency thread: prefix replay avoids costly environment interaction for multi-turn agents, and AdaOPD's principled correction of the two distribution mismatches makes replay much more effective. Connects to the GRPO training efficiency gap (Precog-RM, DeepRubric) and the tool-use RL training cluster.

## My Thoughts

<!-- Add your own notes here -->
