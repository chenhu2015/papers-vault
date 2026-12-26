---
title: "Agentic Reward Modeling: Verifying GUI Agent via Progressive Trajectory-Grounded Interaction"
authors: ["VAGEN Authors"]
date: 2026-12-26
arxiv_id: "2602.00575"
url: "http://arxiv.org/abs/2602.00575v2"
score: 0.85
topics: [agentic RL, reward model, LLM agent, tool use, RLHF]
status: unread
---

# Agentic Reward Modeling: Verifying GUI Agent via Progressive Trajectory-Grounded Interaction

## Summary

VAGEN introduces a progressive verification paradigm for GUI agent RLVR: a tool-augmented verifier agent follows a surface-to-latent, cheap-to-expensive design to first extract trajectory evidence then actively probe environment states, overcoming the partial observability limitations of passive LLM-as-a-Judge methods. This trajectory-grounded interactive verification achieves significantly improved evaluation accuracy with a favorable performance-efficiency trade-off on OSWorld-Verified and AndroidWorld benchmarks. The progressive mechanism balances direct evidence utilization against targeted probing, avoiding the over-reliance on probing that degrades earlier active methods.

## Key Contributions

- Progressive Verification Mechanism: surface-to-latent, cheap-to-expensive design unifies trajectory evidence extraction and active environment probing
- Tool-augmented verifier agent that can interact with the environment to resolve partial observability
- Addresses the complementary limitations of rule-based (poor scalability), LLM-as-a-Judge (passive, partial observability), and active-only (over-probing) reward paradigms
- Demonstrated on OSWorld-Verified and AndroidWorld with improved accuracy and efficiency trade-off

## Relevance

Directly follows from the verifiable reward design thread initiated by VeriWeb-RL (Dec 25): where VeriWeb-RL and GUI-GENESIS focused on deterministic rule-based verifiable rewards, VAGEN shows how an agentic verifier can handle open-ended tasks where such rules are unavailable, using progressive trajectory grounding to close the observability gap.

## My Thoughts

<!-- Add your own notes here -->
