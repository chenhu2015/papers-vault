---
title: "HiMPO: Hindsight-Informed Memory Policy Optimization for Less-Entangled Credit in Long-Horizon Agents"
authors: ["Jiangze Yan", "Yi Shen", "Wenjing Zhang", "Jieyun Huang", "Ping Chen", "Zhaoxiang Liu", "Ning Wang", "Kai Wang", "Shiguo Lian"]
date: 2026-12-12
arxiv_id: "2606.16285v3"
url: "https://arxiv.org/abs/2606.16285"
score: 0.86
topics: [agentic RL, reward model, RLHF]
status: unread
---

# HiMPO: Hindsight-Informed Memory Policy Optimization for Less-Entangled Credit in Long-Horizon Agents

## Summary

HiMPO supplements trajectory-level RL with memory-specific credit by comparing the target answer's log-likelihood under previous and updated memories while holding the remaining context fixed. A soft gate based on group-relative hindsight relevance weights this local utility advantage, disentangling memory-writing credit from tool failures and reasoning errors. On Local Wiki Search, HiMPO improves F1 and EM over MemPO by 2.6 and 2.2 pp respectively, with controlled interventions confirming reduced blame leakage.

## Key Contributions

- Decomposes credit into trajectory-level (all tokens) and memory-specific (memory tokens only) components, preventing blame leakage to memory from downstream tool failures
- Hindsight relevance gate uses group-relative comparison of memory utility to weight the auxiliary advantage without requiring a separate learned estimator
- Demonstrates that the credit estimator is robust to target noise with the policy held fixed, suggesting stability properties beyond standard RL approaches
- Controlled memory-reversion studies provide causal evidence of alignment between memory credit and behavioral effects

## Relevance

Directly follows the TRCA cluster's interest in decomposing credit across different behavioral dimensions — where TRCA splits per-transition Evidence vs. Execution, HiMPO splits memory-writing credit from other trajectory credit in long-horizon agents. Extends the agentic credit assignment arc from scalar attribution toward structured disentanglement at the memory granularity.

## My Thoughts

<!-- Add your own notes here -->
