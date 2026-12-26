---
title: "Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs"
authors: ["Argus Authors"]
date: 2026-12-26
arxiv_id: "2612.30197"
url: "http://arxiv.org/abs/2612.30197v1"
score: 0.73
topics: [LLM agent, tool use, agentic RL, multimodal models]
status: unread
---

# Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs

## Summary

Argus is a runtime control plane for tool-using LLMs that pairs a large task agent with a small supervisor model and a deterministic rule layer, using continuous action history to catch multistep drift — where the same action is benign in one context but violates policy in another. Three-gate inspection (allowlist fast-path, semantic risk evaluation, hard-block categories) lowers violation rates below 1%; continuous history raises multistep drift capture from 10.5% to 89.5%; adaptive policy injection cuts slow-path traffic by 35.86% with zero hard-block leakage. Fine-tuning lifts a 1B supervisor's balanced accuracy from 30.09% to 74.22% with false allow rate falling from 87.91% to 5.58%.

## Key Contributions

- Three-gate architecture decoupling capability (large model) from control (small supervisor + rule layer) for tool-using agents
- Continuous action history tracking raises multistep drift detection from 10.5% to 89.5%
- Adaptive policy injection: recurring safe patterns promoted to fast-path after offline conflict-check + replay
- Fine-tuning a 1B supervisor achieves 74.22% balanced accuracy vs 30.09% zero-shot

## Relevance

Extends the tool-use reliability thread from When Tools Drift (Dec 25): while that paper focused on silent behavioral drift in tool interfaces and training self-recovery, Argus approaches the complementary problem of detecting emergent policy violations as an agent's tool-use sequences accumulate — the continuous history mechanism is a direct runtime analog to the CCSD self-recovery training signal.

## My Thoughts

<!-- Add your own notes here -->
