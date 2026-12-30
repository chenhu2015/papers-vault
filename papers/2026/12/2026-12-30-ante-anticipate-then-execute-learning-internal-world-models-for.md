---
title: "ANTE: Anticipate, Then Execute -- Learning Internal World Models for Coding Agents from Verified Beliefs"
authors: ["Yi Ge", "Kangrui Ruan", "Jifan Chen", "Manish Prajapat", "Christian Bock", "Xiaoyang Wang", "Rein Houthooft", "Aritra Sengupta", "Varun Kumar"]
date: 2026-10-11
arxiv_id: "2610.15368v1"
url: "http://arxiv.org/abs/2610.15368v1"
score: 0.85
topics: [agentic RL, RL training, GRPO, LLM agent, reward model]
status: unread
---

# ANTE: Anticipate, Then Execute -- Learning Internal World Models for Coding Agents from Verified Beliefs

## Summary

ANTE introduces Belief-Anchored Policy Optimization (BAPO), which requires a coding agent to state a belief about execution outcome before each action; real execution verifies the belief and converts it into per-step credit for GRPO. The learned world model accuracy climbs from 44% to 69% during RL, and ANTE raises Qwen3-32B from 25.0% to 57.2% pass@1 on SWE-bench Verified — 6.2pp above a matched GRPO baseline trained without beliefs. Foresight transfers across harnesses and OOD domains.

## Key Contributions

- Belief-Anchored Policy Optimization (BAPO): pre-action belief verified by execution becomes per-step GRPO credit
- World model co-trains with policy, improving from 44% to 69% accuracy during RL
- ANTE-TTO (test-time optimization) uses learned forecasts to rank candidates without external scorer
- 57.2% SWE-bench Verified with Qwen3-32B; foresight generalizes across harnesses and OOD

## Relevance

Addresses the same credit assignment problem as FocalRL (Dec 28) and DeltaTTG (Dec 28), but via a world model approach rather than error localization or progress metering. BAPO turns the agent's own predictions about execution into dense per-step supervision — analogous to how TRACE (Dec 29) uses self-generated continuations for zero-advantage prompts. Together these form a cluster of approaches that generate local training signal from the policy's own internal predictions or rollouts.

## My Thoughts

<!-- Add your own notes here -->
