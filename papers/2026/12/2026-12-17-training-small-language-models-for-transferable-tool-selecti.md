---
title: "Training Small Language Models for Transferable Tool Selection"
authors: ["Zhaoyi Zhou", "Akshayaa Magesh", "Jeongyeol Kwon", "Artem Kuriksha", "Daniel Jiang", "Andrea Zanette", "Ayush Jain"]
date: 2026-12-17
arxiv_id: "2610.31483v1"
url: "http://arxiv.org/abs/2610.31483v1"
score: 0.78
topics: [tool use, agentic, LLM agent, reinforcement learning, GRPO]
status: unread
---

# Training Small Language Models for Transferable Tool Selection

## Summary

A Qwen3-8B model post-trained via RL to select tools from large corpora (10,000+) under complex multi-step instructions outperforms Llama-4-Maverick (402B) on ToolBench and transfers directly to different retriever architectures and new tool corpora in different domains. The result demonstrates that RL training for tool selection generalises across retriever and domain boundaries without domain-specific retraining, suggesting tool-selection capability is a separable, transferable skill.

## Key Contributions

- RL post-training recipe on Qwen3-8B for large-scale tool selection (10,000+ tool corpora) with complex multi-step instructions
- 8B model outperforms 402B Llama-4-Maverick on ToolBench, demonstrating strong parameter efficiency from RL specialisation
- Direct transfer to different retriever architectures without retraining shows robustness to retrieval front-end changes
- Cross-domain generalisation to new tool corpora (different domains from training) without domain-specific adaptation

## Relevance

Direct addition to the tool-use RL training thread (now 15 entries). The transferability finding is significant — most prior tool-use RL work trains domain/task-specifically; this demonstrates that the tool-selection policy itself can be a general, transferable component trained once and deployed across retriever and domain configurations, which matters for modular agentic system design.

## My Thoughts

<!-- Add your own notes here -->
