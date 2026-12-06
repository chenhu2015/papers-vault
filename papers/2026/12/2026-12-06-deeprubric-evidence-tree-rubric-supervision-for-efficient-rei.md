---
title: "DEEPRUBRIC: Evidence-Tree Rubric Supervision for Efficient Reinforcement Learning of Deep Research Agents"
authors: ["Minghang Zhu", "Chuyang Wei", "Junhao Xu", "Yilin Cheng", "Zhumin Chen", "Jiyan He"]
date: 2026-06-15
arxiv_id: "2606.17029v2"
url: "https://arxiv.org/abs/2606.17029"
score: 0.78
topics: [agentic RL, reward model, GRPO, RLHF, LLM agent]
status: unread
---

# DEEPRUBRIC: Evidence-Tree Rubric Supervision for Efficient Reinforcement Learning of Deep Research Agents

## Summary

DeepRubric constructs query–rubric training data for GRPO-trained research agents by reversing the standard rubric-generation process: it builds an evidence tree of verifiable sub-questions and synthesizes aligned query–rubric pairs from the tree's atomic leaves. This evidence-grounded construction ensures rubric criteria match the information actually requested in the training query, fixing the problem of LLM-generated rubrics that miss underlying information needs. Training DeepRubric-8B with 9K such examples and rubric-based GRPO achieves comparable performance to open SOTA deep research models using 13× fewer RL GPU-hours.

## Key Contributions

- Evidence-tree rubric synthesis: start from seed topic → build recursive evidence-backed sub-question tree → extract atomic verifiable evaluation targets as rubric criteria → synthesize query to match the tree
- Reverses the standard LLM-generate-rubric-for-query approach; ensures criterion completeness relative to actual information needs
- 9K query–rubric examples; DeepRubric-8B achieves SOTA-comparable performance at 13× lower RL GPU-hours
- Addresses the efficiency bottleneck in rubric-based GRPO: low reward variance from incomplete rubrics

## Relevance

Pairs with RubricSearch (this digest) as a complementary angle on rubric rewards for agentic RL: RubricSearch addresses how to use rubric rewards during online RL training (partial completion credit + experience distillation), while DeepRubric addresses how to construct high-quality rubric supervision data to avoid coverage gaps. Together they form a data-then-training pipeline for rubric-based GRPO of research/search agents.

## My Thoughts

<!-- Add your own notes here -->
