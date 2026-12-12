---
title: "Echoverse: Deep, Evolving Environments for Training Computer-Use Agents at Scale"
authors: ["Yash Pandya", "Sahil Gupta", "Sarthak Harne", "Archana Yadav", "Kavyansh Chourasia", "Hussein Mozannar", "Vibhav Vineet", "Sara Abdali", "Corby Rosset", "Yash Lara", "Ahmed Awadallah", "Ece Kamar", "Akshay Nambi"]
date: 2026-12-12
arxiv_id: "2607.28074v1"
url: "https://arxiv.org/abs/2607.28074"
score: 0.78
topics: [agentic RL, LLM agent, tool use]
status: unread
---

# Echoverse: Deep, Evolving Environments for Training Computer-Use Agents at Scale

## Summary

Echoverse compiles specifications into stateful applications graded against their own databases, with a co-evolution loop that reads every graded rollout as both repairs to the environment and training signal for the model. The key insight is that returns come from behavioural depth, weakness targeting, and co-evolution rather than environment quantity alone. A 9B model trained on twelve such environments improves from 36.5% to 67.1% across fourteen evaluation splits, within fourteen points of the frontier model it was distilled from.

## Key Contributions

- Applications graded against their own database state rather than a separate verifier, making reward computation intrinsic to the environment
- Co-evolution loop reads each graded rollout twice: as environment/task/verifier repair and as model training signal — the two feedback loops share the same graded trajectory
- Three dimensions of environment quality identified: behavioural depth (how much an environment supports), weakness targeting (tailoring to agent failure modes), and co-evolution
- 9B model achieves 67.1% across 14 splits from a 36.5% baseline using only 12 environments, suggesting quality >> quantity

## Relevance

Complements SENTINEL's adaptive curriculum axis with a co-evolution axis: where SENTINEL adapts the task distribution to policy weaknesses during training, Echoverse adapts the environments themselves. Both address the same fundamental problem (uninformative tasks waste rollouts), but Echoverse embeds the feedback loop into environment construction rather than task selection.

## My Thoughts

<!-- Add your own notes here -->
