---
title: "PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents"
authors: ["Enbo Wang", "Xinpeng Liu", "Bing Xu", "Hailong Cao", "Conghui Zhu", "Tiejun Zhao", "Muyun Yang", "Wenhao Jiang"]
date: 2026-12-21
arxiv_id: "2612.35059"
url: "http://arxiv.org/abs/2612.35059v1"
score: 0.78
topics: [agentic RL, LLM agent, tool use]
status: unread
---

# PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents

## Summary

PAP-ACE is a training-free intra-round early stopping rule for reasoning agents that periodically probes the complete next action and halts when consecutive proposals agree and cross-entropy indicates stable certainty. Applied uniformly to Qwen3.5-9B and gpt-oss-20b across six QA benchmarks, it reduces token generation by 70.8% and 30.5% respectively while improving macro F1, and lies on the Pareto frontier among six adaptive stopping policies evaluated.

## Key Contributions

- Training-free PAP-ACE rule: periodic action probing with agreement check + mean cross-entropy certainty gate within each reasoning round
- Model-agnostic: same interval and threshold work across Qwen3.5-9B and gpt-oss-20b
- 70.8% / 30.5% token reduction with F1 improvement — only method on the F1–token Pareto frontier on both models
- Lowest mean latency among all six adaptive stopping methods evaluated

## Relevance

Extends the optimal stopping / self-refinement thread from Dec 24 (Optimal Stopping of Self-Refining Foundation Models) into the specific domain of search agents with tool-calling reasoning. PAP-ACE provides a complementary training-free mechanism for the same diminishing-returns problem addressed there via stochastic approximation.

## My Thoughts

<!-- Add your own notes here -->
