---
title: "Training Needs Trustworthy Worlds: Verified Synthetic Web Environments for Agent Learning"
authors: ["Chenghao Zhang", "Yuxi Cheng", "Saisai Hu", "Canran Xiao", "Yikai Mao", "Dan Roth"]
date: 2026-12-12
arxiv_id: "2608.21898v2"
url: "https://arxiv.org/abs/2608.21898"
score: 0.80
topics: [agentic RL, LLM agent, tool use]
status: unread
---

# Training Needs Trustworthy Worlds: Verified Synthetic Web Environments for Agent Learning

## Summary

This work addresses the gap between scalable synthetic environment generation and trustworthy agent training by verifying and repairing structural, semantic, consistency, and feasibility defects before policy training. Each environment is a scaffold of pages, navigation links, database records, state-change markers, and task constraints; dense rewards are compiled from verified task-progress predicates. The method improves feasible-task rate from 48.6% to 94.8% across 500 synthetic environments and produces PPO policies that transfer to WebArena, WebShop, and MiniWoB++.

## Key Contributions

- Structured environment scaffold with state-change markers separates deterministic UI transitions from persistent backend updates that must be validated before execution
- Automated defect detection and repair pipeline covering four defect classes: structural, semantic, consistency, and feasibility
- Dense rewards compiled from verified task-progress predicates rather than binary episode success, enabling finer-grained credit assignment
- Feasible-task rate improvement from 48.6%→94.8%; trained PPO policies transfer to real benchmarks without LLM calls at evaluation time

## Relevance

Extends the verifiable-environment cluster (StateForge, Davinci-Tool) to web navigation domains, introducing the specific insight that environment quality (trustworthiness) is a bottleneck distinct from environment quantity. The state-change markers mechanism closely parallels StateForge's state-change supervision unit, applied now to synthetic web scaffolds rather than structured tool APIs.

## My Thoughts

<!-- Add your own notes here -->
