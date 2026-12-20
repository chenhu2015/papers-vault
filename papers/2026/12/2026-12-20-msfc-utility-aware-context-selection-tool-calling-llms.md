---
title: "MSFC: Learning Utility-Aware Context Selection for Tool Calling in Large Language Models"
authors: ["Shiwei Chen", "Qian Chen"]
date: 2026-12-13
arxiv_id: "2612.20687v1"
url: "http://arxiv.org/abs/2612.20687v1"
score: 0.82
topics: [tool use, agentic, LLM agent]
status: unread
---

# MSFC: Learning Utility-Aware Context Selection for Tool Calling in Large Language Models

## Summary

MSFC addresses the mismatch between semantic similarity and actual utility of in-context demonstrations for tool calling, using a learned reranker to estimate structured-call utility (function-name correctness and argument grounding) over retrieved memory candidates rather than surface similarity. On a unified benchmark combining ToolACE, Hammer, and xLAM, MSFC outperforms all retrieval baselines (zero-memory, static, dense, BM25, cluster-based) across three Qwen3.5 model sizes.

## Key Contributions

- Utility-aware reranker trained to estimate structured-call utility: function-name correctness (Acc-L0) and argument-level grounding (Acc-L1)
- Parameter-efficient inference-time framework: memory bank + learned reranker, no fine-tuning of base LLM
- Unified benchmark combining ToolACE, Hammer, xLAM with complementary exact-match and argument-level metrics
- Optimal at 4 demonstrations (Qwen3.5-9B pool of 32): outperforms 1-shot and 8-shot

## Relevance

Directly addresses the applicability-vs-relevance distinction explored in the SkillApt follow-up search (Dec 20): semantic similarity is insufficient for tool/skill selection, and MSFC's learned utility reranker is the function-calling analogue of SkillApt's WITH/WITHOUT execution evidence approach.

## My Thoughts

<!-- Add your own notes here -->
