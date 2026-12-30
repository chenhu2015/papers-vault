---
title: "Learning to Surpass: Training Tool-Using Agents with Anchored Feedback"
authors: ["John Gkountouras", "Fengjun Wang", "Angelantonio Castelli", "Satendra Kumar"]
date: 2026-12-22
arxiv_id: "2612.36912v1"
url: "http://arxiv.org/abs/2612.36912v1"
score: 0.80
topics: [agentic RL, RL training, GRPO, LLM agent, tool use, reward model]
status: unread
---

# Learning to Surpass: Training Tool-Using Agents with Anchored Feedback

## Summary

Instead of imitating imputed tool-use traces, anchored comparative feedback trains the agent to surpass a reference plan under a comparative LLM judge while satisfying hard constraints; identical rendering of both plans neutralizes surface-level judge biases. Anchored GRPO achieves 80.1% final success on TripTailor vs 43.7% for imitation learning on imputed traces, with a fivefold improvement on the held-out TravelPlanner benchmark, and gains generalize across judge families and rubrics.

## Key Contributions

- Anchored comparative feedback: agent trained to surpass a reference plan rather than imitate it
- Identical rendering of anchor and candidate plans removes surface-level LLM judge biases
- 80.1% vs 43.7% imitation learning on TripTailor tool-augmented travel planning
- 5× improvement on held-out TravelPlanner; gains stable across judge families, rubrics, and held-out reward model

## Relevance

Extends the DuetHarness (Dec 28) and tool-use RL thread from December. Where DuetHarness treats the prompt harness as a co-optimizer, Learning to Surpass focuses on the reward signal — replacing imitation from outcome-only demonstrations with direct comparative optimization. The approach addresses a common bottleneck in agentic RL: high-quality intermediate traces are unavailable, but outcome-only supervision is insufficient to learn tool-using planners from scratch.

## My Thoughts

<!-- Add your own notes here -->
