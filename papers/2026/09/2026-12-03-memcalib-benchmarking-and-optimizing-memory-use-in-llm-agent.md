---
title: "MemCalib: Benchmarking and Optimizing Memory Use in LLM Agents"
authors: ["Ruike Cao", "Fanyu Zhao", "Fugen Yao", "Liang Dong", "Jian Xu", "Yifei Zhao", "Han Zhang", "Li Xiao"]
date: 2026-09-21
arxiv_id: "2609.24259v3"
url: "http://arxiv.org/abs/2609.24259v3"
score: 0.82
topics: [GRPO, agentic, LLM agent, RLAIF, reward model]
status: unread
---

# MemCalib: Benchmarking and Optimizing Memory Use in LLM Agents

## Summary

MemCalib benchmarks whether LLMs correctly calibrate how much influence each memory item should have on a response; frontier models systematically over- or under-use memory. Standard GRPO and on-policy distillation fix one direction while degrading the other. MemCalib-RL uses ordered bidirectional counterfactual credit assignment with exact atom ablation to separate over- and under-use signals, achieving best overall performance on Qwen3-8B, Ministral-3-8B, and Qwen3.5-35B-A3B with gains that transfer beyond MemCalib.

## Key Contributions

- MemCalib benchmark: realistic memory-system scenarios testing whether LLMs assign appropriate influence to each memory proposition (not just retrieval correctness)
- Diagnosis: frontier models over-use or under-use memory; standard GRPO + on-policy distillation create directional skew (fix one, break the other)
- MemCalib-RL: ordered bidirectional counterfactual credit assignment with exact atom ablation separates over-use and under-use signals and localizes credit to response tokens
- Gains transfer OOD beyond MemCalib evaluation

## Relevance

Extends the agentic memory with RL training thread (opened with MemComposer on Dec 1) but addresses a distinct failure mode: not *which* memories to assemble but *how much weight* to give each. MemCalib-RL's bidirectional counterfactual credit assignment is a novel contribution to both the memory thread and the broader agentic credit assignment thread — exact atom ablation for token-level credit is a technique not seen in the existing 13-entry agentic credit assignment gap.

## My Thoughts

<!-- Add your own notes here -->
