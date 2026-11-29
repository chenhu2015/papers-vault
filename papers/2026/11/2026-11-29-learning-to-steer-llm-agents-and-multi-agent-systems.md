---
title: "Learning to Steer LLM Agents and Multi-Agent Systems"
authors: ["Leyang Shen", "Yaxin Gong", "Yang Zhang", "Chenxiao Fan", "Jiakai Wang", "Dong Wang", "Yang Liu", "Fuli Feng", "Chun Kai Ling", "Tat-Seng Chua"]
date: 2026-11-29
arxiv_id: "2610.22316v1"
url: "http://arxiv.org/abs/2610.22316v1"
score: 0.78
topics: [agentic RL, GRPO, LLM agent, tool use]
status: unread
---

# Learning to Steer LLM Agents and Multi-Agent Systems

## Summary

A steering agent trained jointly with pairwise ranking and GRPO monitors running LLM agent/multi-agent execution and intervenes to correct goal drift — using a low-cost fast path for mild drift and a high-cost slow path for severe cases. Evaluated on information-seeking search tasks, the steering agent improves both single-agent and multi-agent performance and efficiency, with learned steering intelligence generalizing to OOD tasks, unseen executor agents, and controllable intervention frequency without retraining.

## Key Contributions

- Frames goal drift correction as a Markov decision problem; trains a two-path steering agent via pairwise ranking + GRPO
- Steering generalizes to out-of-domain tasks and transfers to unseen executor agents without retraining
- Supports controllable intervention frequency (a hyperparameter at inference, not a training parameter)
- Demonstrates effectiveness for both single-agent and multi-agent LLM systems on search tasks

## Relevance

Extends the agentic RL thread in an orthogonal direction: rather than improving the executor agent's training, this trains a supervisor agent to correct drift at runtime. Complements SPLICE (which fixes all-fail GRPO groups) and SGR-OPSD (which uses subgoal planning to guide training) by addressing drift as an inference-time problem.

## My Thoughts

<!-- Add your own notes here -->
