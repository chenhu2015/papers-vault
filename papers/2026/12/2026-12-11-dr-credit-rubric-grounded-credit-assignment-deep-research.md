---
title: "Dr.Credit: Rubric-Grounded Process Credit Assignment for Deep Research Agents"
authors: ["Yingjian Zhu", "Zhenyi Wang", "Jiaxin Guo", "Kun Ding", "Ying Wang", "Shen Huang", "Xunjie Zhu", "Pengjun Xie", "Shiming Xiang"]
date: 2026-09-28
arxiv_id: "2609.34296v1"
url: "http://arxiv.org/abs/2609.34296v1"
score: 0.87
topics: [agentic RL, RL training, GRPO, reward model, agentic, LLM agent]
status: unread
---

# Dr.Credit: Rubric-Grounded Process Credit Assignment for Deep Research Agents

## Summary

Dr.Credit applies rubric-grounded process supervision to deep research agents without ground-truth answers by using task rubrics as a shared reference for both final-answer evaluation and per-tool-turn credit. Each tool turn's retrieved information is scored by how much new support it provides toward satisfying each rubric relative to the rubric's accumulated evidence history, distinguishing new support from already-present evidence. Dr.Credit combines these process advantages with GRPO outcome advantages and outperforms all evaluated open deep research baselines on four in/out-of-domain benchmarks, with an 8B backbone matching frontier proprietary models on average.

## Key Contributions

- Rubric-grounded credit: task rubric as shared reference for both final-report scoring and per-tool-turn process supervision
- Rubric history tracking: credit is marginal — new support toward a rubric, not evidence already in trajectory, gets rewarded
- Partial support recognition: credit acknowledges degrees of fulfillment per rubric, not binary
- Combined GRPO outcome + process advantages; 8B backbone competitive with frontier proprietary models on deep research benchmarks

## Relevance

Dr.Credit applies rubric decomposition to open-ended research tasks where canonical answers don't exist — directly extending the ProCAP behavioral-dimension credit assignment thread into the multi-turn retrieval-augmented research agent domain. The rubric-history mechanism (marginal credit for new evidence) is an interesting complement to ProCAP's exclusive CAP dimensions and TRCA's breakthrough detection.

## My Thoughts

<!-- Add your own notes here -->
