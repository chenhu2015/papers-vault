---
title: "Skill0.5: Joint Skill Internalization and Utilization for Out-of-Distribution Generalization in Agentic Reinforcement Learning"
authors: ["Jiapeng Zhu", "Jianxiang Yu", "Yibo Zhao", "Chengcheng Han", "Qi Gu", "Xunliang Cai", "Xiang Li", "Weining Qian"]
date: 2026-12-18
arxiv_id: "2605.28424"
url: "http://arxiv.org/abs/2605.28424v2"
score: 0.82
topics: [agentic RL, RL training, reinforcement learning, LLM agent, tool use]
status: unread
---

# Skill0.5: Joint Skill Internalization and Utilization for Out-of-Distribution Generalization in Agentic Reinforcement Learning

## Summary

Skill0.5 is an agentic RL framework that explicitly differentiates skill treatment by internalizing general skills via privileged distillation and enforcing task-specific skill utilization through diagnostic probing on easy tasks. A difficulty-aware router streams tasks to distinct mastery tiers: hard tasks build a cognitive foundation by internalizing general skills into model weights, while easy tasks use diagnostic probing to penalise shortcuts and enforce specific skill use. Experiments on ALFWorld and WebShop show Skill0.5 outperforms both memory-based and skill-based RL baselines on both in-distribution and out-of-distribution scenarios.

## Key Contributions

- Difficulty-aware router that segregates tasks into mastery tiers for differentiated optimization
- General skill internalization via privileged distillation (weights encode general knowledge; external context reserved for task-specific skills)
- Diagnostic probing on easy tasks to detect and penalise shortcut behaviour that bypasses specific skill utilization
- OOD generalization improvements on ALFWorld and WebShop vs. memory-based and skill-based RL baselines

## Relevance

This paper bridges the ongoing agentic RL and skill lifecycle threads: Skill0.5 explicitly addresses the externalization/internalization dichotomy that prior skill-based RL ignores, and the difficulty-aware routing mechanism connects to the credit assignment work (DR-Credit, ProCap) by assigning different training treatments based on estimated task mastery. The OOD focus is a direct response to the gap left by B-Skill (which uses behavioural feedback but doesn't address transfer) and complements Skill Drift (which monitors external environment drift but not internal generalization).

## My Thoughts

<!-- Add your own notes here -->
