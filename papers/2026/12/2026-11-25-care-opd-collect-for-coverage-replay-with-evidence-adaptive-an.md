---
title: "Collect for Coverage, Replay with Evidence: Adaptive and Efficient On-Policy Distillation for Long-Horizon Agents"
authors: ["Haowen Hou", "Gen Li", "Ruilin Li", "Yicheng Liu", "Zhen Huang", "Shuai Dong", "Congcong Wang", "Kaiwen Tuo", "Hongrui Wu", "Zelin Peng", "Kanghui Tian", "Ji Zhao", "Dianyi Wang", "Jiaqi Wang"]
date: 2026-11-25
arxiv_id: "2611.34756"
url: "https://arxiv.org/abs/2611.34756"
score: 0.82
topics: [agentic RL, LLM agent, tool use, RL training]
status: unread
---

# Collect for Coverage, Replay with Evidence: Adaptive and Efficient On-Policy Distillation for Long-Horizon Agents

## Summary

CARE-OPD addresses the high cost of fully online on-policy distillation for long-horizon agents by combining student-seeded teacher completions with confidence gating for history coverage, then using hindsight replay allocation to select the most consequential trajectory turns via downstream execution evidence. On SWE-bench Verified it achieves 59.5% task success while cutting end-to-end training time by 45% and environment actions by 44% relative to asynchronous online OPD. The key insight is that hindsight — knowing which turns actually mattered — enables far more efficient trajectory reuse than fixed position-based replay schedules.

## Key Contributions

- Student-seeded teacher completions expand history coverage beyond teacher-only trajectories while confidence gating filters unreliable updates
- Hindsight replay allocation uses downstream execution evidence to identify and preferentially replay consequential trajectory turns
- 59.5% SWE-bench Verified with 45% training time reduction and 44% fewer environment actions vs. asynchronous online OPD
- Demonstrates that history coverage quality (what goes into the replay buffer) matters as much as replay strategy (what to resample)

## Relevance

CARE-OPD is a natural complement to EGAS (Dec 30): both use historical experience to reduce the cost of on-policy sampling for long-horizon agents, but CARE-OPD focuses on distillation efficiency while EGAS focuses on action selection. The hindsight replay allocation mechanism parallels the Dec 30 theme of generating dense training signal from internal/historical sources rather than expensive oracle calls.

## My Thoughts

<!-- Add your own notes here -->
