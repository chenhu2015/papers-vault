---
title: "Learning CLI Agents with Structured Action Credit under Selective Observation"
authors: ["Haoyang Su", "Ying Wen"]
date: 2026-12-21
arxiv_id: "2605.08013"
url: "https://arxiv.org/abs/2605.08013"
score: 0.80
topics: [agentic RL, tool use, RL training, LLM agent]
status: unread
---

# Learning CLI Agents with Structured Action Credit under Selective Observation

## Summary

A³ (Action Advantage Assignment) addresses credit assignment for CLI agents by decomposing turn-level advantages into three components: episode-level relative feedback, action sub-chain residuals derived from abstract syntax tree (AST) structure, and tree-level trajectory margins that compare trajectories at the same execution depth. It is paired with σ-Reveal, an inference-time mechanism for token-budgeted selective observation in large codebases, and evaluated on ShellOps, a new verifiable benchmark for CLI tasks in repository environments. The method preserves the algorithmic complexity of standard agentic RL while exploiting native CLI action structure as an additional learning signal.

## Key Contributions

- A³: three-component turn-level advantage: episode-level relative feedback + AST-based action sub-chain residuals + tree-level trajectory margins
- σ-Reveal: inference-time selective observation that selects token-budgeted context for a CLI agent navigating large codebases
- ShellOps: new verifiable benchmark for shell-driven information extraction and file editing in repository environments
- Maintains O(n) algorithmic complexity of standard agentic RL while adding structure from CLI action syntax

## Relevance

Extends the GiGPO/G2PO/Self-Credit cluster (agentic RL credit assignment) to CLI agents with native action structure: where GiGPO uses observation-matched anchor states and G2PO uses state-transition graphs, A³ exploits AST structure of shell commands as a local sub-chain credit signal. The σ-Reveal component addresses the complementary problem of partial observability in large codebases, connecting to the exploration efficiency thread in long-horizon agentic RL.

## My Thoughts

<!-- Add your own notes here -->
