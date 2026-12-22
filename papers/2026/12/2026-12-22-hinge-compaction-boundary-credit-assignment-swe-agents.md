---
title: "Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries"
authors: ["Chenghao Sun", "Yingcheng Shi", "Yongbin Li", "Xinmin Liu", "Yihong Dong", "Jibao Xie", "Xander Xu", "Hu Wei", "Shiwen Ni", "Min Yang", "Yu Ding"]
date: 2026-12-15
arxiv_id: "2612.23859"
url: "https://arxiv.org/abs/2612.23859"
score: 0.85
topics: [agentic RL, LLM agent, RL training, agentic]
status: unread
---

# Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries

## Summary

Hinge exploits context compaction boundaries as natural comparison points for credit assignment in long-horizon SWE agents: sampling alternative continuations from a shared pre-compaction history separates credit for accumulated history from credit for subsequent decisions, localizing efficiency feedback to the behavior being compared. With Qwen3.5-9B, Hinge achieves 37.66%/52.40%/36.80% on SWE-rebench/Verified/Multilingual, outperforming CompactionRL and GRPO while using 30.7–39.1% fewer environment actions and 7.6–21.7% fewer tokens.

## Key Contributions

- Treats context compaction boundaries as natural comparison points, decoupling credit for pre-compaction accumulated history from credit for post-compaction decisions
- Localizes efficiency credit to the specific behavior being compared rather than diffusing it across the full trajectory
- Achieves SoTA on three SWE benchmarks (SWE-rebench 37.66%, SWE-bench Verified 52.40%, Multilingual 36.80%) while using fewer actions and tokens than CompactionRL and GRPO
- Shows that efficiency-aware credit localization reduces both token and environment-action overhead on solved tasks

## Relevance

Extends the agentic credit assignment thread (GiGPO, G2PO, Self-Credit, RewardFlow, A³, ProCAP) with a novel structural anchor for credit decomposition: rather than state graphs or citation-based turn labeling, Hinge uses context compaction events—events that naturally occur in long-horizon agents—as the comparison boundary. This complements the state-graph credit approaches and applies specifically to SWE-scale agents with bounded context windows.

## My Thoughts

<!-- Add your own notes here -->
