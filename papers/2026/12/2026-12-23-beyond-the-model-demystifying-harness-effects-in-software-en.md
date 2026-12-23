---
title: "Beyond the Model: Demystifying Harness Effects in Software Engineering Agents"
authors: ["Haichuan Hu", "Quanjun Zhang", "Shengcheng Yu", "Zhifei Chen", "Tianyu Luo", "Chunrong Fang", "Zhenyu Chen", "Liang Xiao"]
date: 2026-12-23
arxiv_id: "2609.32459"
url: "https://arxiv.org/abs/2609.32459"
score: 0.82
topics: [agentic RL, LLM agent, tool use]
status: unread
---

# Beyond the Model: Demystifying Harness Effects in Software Engineering Agents

## Summary

A systematic empirical study of harness effects in SE agents comparing two harnesses across 10 models on three benchmarks, then isolating five harness components (tool registry, context compression, explicit planning, subagents, lazy skills) via NanoHarness ablations. Key findings: complex harnesses show diminishing marginal gains on issue repair as model capability grows, but help stronger models on open-ended repository tasks; structured tool use and task-specific subagents provide the most stable improvements while context compression can hurt; NanoHarness recovers most product-level gains (+7.37/+6.21pp on Qwen3.7-Max/DeepSeek-V4-Pro).

## Key Contributions

- Cross-harness evaluation of mini-SWE-agent and OpenCode across 10 Qwen/DeepSeek models on SWE-bench Pro, ProgramBench, GitTaskBench
- NanoHarness: lightweight modular harness built on mini-SWE-agent enabling clean component-level ablations of 5 harness dimensions
- Key finding: structured tool use and task-specific subagents give most stable gains; context compression and general subagents can hurt on repository-generation tasks
- Complex harnesses show diminishing returns on issue repair as model capability improves, but benefit stronger models on open-ended tasks

## Relevance

Directly follows the Cortex finding (Dec 22 digest) that rules dominate over skills in harness effectiveness. This paper provides the most comprehensive empirical decomposition of harness components in SE agents to date, explaining *which* harness dimensions matter and under *which* conditions — filling in the "why" behind the Cortex / Ecdysis empirical patterns.

## My Thoughts

<!-- Add your own notes here -->
