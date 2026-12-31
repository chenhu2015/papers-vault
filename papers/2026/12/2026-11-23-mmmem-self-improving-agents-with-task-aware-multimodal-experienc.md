---
title: "MMMem: Self-Improving Agents with Task-Aware Multimodal Experience Consolidation"
authors: ["Yuxuan Chen", "Changwei Lv", "Yunfei Li", "Zhongjing Du", "Kehui Tan", "Zijun Liao", "Ruochong Zheng", "Hao Chen", "Can Deng", "Zheni Zeng", "Chang Liu", "Jie Chen"]
date: 2026-11-23
arxiv_id: "2611.30287"
url: "https://arxiv.org/abs/2611.30287"
score: 0.76
topics: [multimodal models, vision-language, VLM, LLM agent, agentic]
status: unread
---

# MMMem: Self-Improving Agents with Task-Aware Multimodal Experience Consolidation

## Summary

MMMem proposes a task-aware multimodal memory framework that consolidates experience from completed tasks through four strategies: source-linked multi-view memory organizing text, images, and scene images; source-generated tasks for knowledge alignment via warm-up and self-training; experience distillation into task contexts with support links; and task-aware retrieval for verification and reuse. With Qwen3.5-9B, MMMem achieves relative gains of 36.9%, 17.6%, and 15.2% over best baselines on LoCoMo, Mem-Gallery, and LooGLE v2. The framework is the first to consolidate completed-task experience into multimodal long-term memory rather than just storing and retrieving raw records.

## Key Contributions

- Source-linked multi-view memory: organizes original records alongside generated scene images that combine cross-record clues for retrieval
- Two-level knowledge alignment: memory warm-up consolidates source knowledge; self-training adapts parametric knowledge to task demands
- Experience distillation pipeline: completed tasks → (task context, conclusion, support links) structured experience entries
- 36.9% relative gain on LoCoMo (long-context multimodal reasoning benchmark)

## Relevance

MMMem extends the Darwin-Claw and SkillGLoW themes to the multimodal setting: rather than consolidating agentic action trajectories, it consolidates multimodal question-answering experiences. The self-training component for parametric knowledge adaptation connects to the Dec 2026 theme of using internal signals (here, distilled task completions) to improve future performance without expensive re-labeling.

## My Thoughts

<!-- Add your own notes here -->
