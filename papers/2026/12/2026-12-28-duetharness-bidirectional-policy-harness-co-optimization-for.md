---
title: "DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents"
authors: ["Wenxin Xu", "Chen Jason Zhang", "Xiao-Yong Wei", "Yuanfeng Song"]
date: 2026-12-28
arxiv_id: "2612.30014v1"
url: "https://arxiv.org/abs/2612.30014"
score: 0.82
topics: [agentic RL, LLM agent, tool use, RL training]
status: unread
---

# DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents

## Summary

DuetHarness frames the LLM agent policy and its executable harness (the runtime mediating environment interaction) as two players in a common-payoff game, targeting a mutual best-response Nash equilibrium via alternating approximate best-response steps. With the policy frozen, a harness editor learns to revise prompts and tool interfaces from rollout feedback; with the harness fixed, the policy adapts to both current and historical harnesses to prevent oscillation. Across three agent benchmarks with Qwen3.5-9B, DuetHarness consistently outperforms the vanilla agent, with ablations confirming gains come from the alternating co-optimization rather than simply optimizing both sides independently.

## Key Contributions

- Frames agent capability as joint function of policy and harness; existing work optimizes at most one side per round, leaving the other fixed and creating one-sided learning
- Common-payoff game formulation: idealized fixed point is a mutual best-response (Nash equilibrium); alternating approximate best-response steps converge toward it
- Harness editor: with policy frozen, learns to revise prompts, tool schemas, and execution logic from rollout feedback without manual engineering
- Policy adapts to historical harness distribution (not just current) to prevent oscillation; ablations isolate the alternating structure as the source of gains

## Relevance

Introduces a new co-optimization axis for agentic RL: rather than treating the harness as fixed infrastructure and optimizing only the policy, DuetHarness treats harness design itself as a learnable parameter. This connects to the Dec 2026 Argus (runtime supervision) and When Tools Drift threads, but from a training rather than monitoring perspective — making the agent robust to harness variation by learning both sides jointly.

## My Thoughts

<!-- Add your own notes here -->
