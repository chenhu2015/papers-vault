---
title: "Loupe: Reinforcing Knowledge-Intensive Video Generation Agents"
authors: ["(see arxiv 2611.31895)"]
date: 2026-11-29
arxiv_id: "2611.31895v1"
url: "http://arxiv.org/abs/2611.31895v1"
score: 0.75
topics: [agentic RL, GRPO, tool use, multimodal, VLM]
status: unread
---

# Loupe: Reinforcing Knowledge-Intensive Video Generation Agents

## Summary

Loupe trains a video generation agent to retrieve and verify textual and visual evidence via Rubric-Based Credit (RBC), which evaluates intermediate search and planning decisions against prompt-specific factual, visual, and temporal requirements before video rendering. RBC-GRPO assigns step-level credits alongside a final planning reward without rendering videos during RL training, outperforming standard SFT + trajectory-level GRPO by 5.27 points and raising MiniMax-H3's overall score from 32.80 to 70.67.

## Key Contributions

- Rubric-Based Credit (RBC): step-level evaluation of search/planning decisions against prompt-specific factual, visual, and temporal criteria before rendering
- RBC-SFT reweights assistant-token learning by step quality; RBC-GRPO adds step credits alongside a final planning reward
- Avoids video rendering during RL by evaluating the evidence/planning steps directly — practically important for efficiency
- Constructs Search-VBench (150 held-out prompts across 7 categories) for evaluating search-oriented video generation

## Relevance

Connects the tool-use RL thread and the dense/intermediate reward thread: RBC is a step-level credit mechanism for agentic search decisions, applied to video generation rather than text reasoning. The key insight — evaluating intermediate steps against prompt-specific rubrics rather than waiting for final output — parallels ViStep-RL and CARE but in a multimodal generation context.

## My Thoughts

<!-- Add your own notes here -->
