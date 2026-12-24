---
title: "SPICE: Submodular Penalized Information-Conflict Selection for Efficient Large Language Model Training"
authors: ["Powei Chang", "Jinpeng Zhang", "Bowen Chen", "Chenyu Wang", "Chenlu Guo", "Yixing Zhang", "Yukang Gao", "JianXiang Xiang", "Yue Gao", "Chaoqun Sun", "Yiyi Chen", "Dongying Kong"]
date: 2026-01-30
arxiv_id: "2601.23155"
url: "https://arxiv.org/abs/2601.23155"
score: 0.82
topics: [agentic RL, GRPO, RL training, reward model]
status: unread
---

# SPICE: Submodular Penalized Information-Conflict Selection for Efficient Large Language Model Training

## Summary

SPICE exploits the monotone submodular structure of Fisher log-determinant information for data selection in LLM instruction tuning, while introducing an ε-decomposition analysis showing that gradient conflicts slow marginal-gain decay and degrade the (1-1/e) approximation guarantee. A conflict-aware penalty that suppresses gradient misalignment recovers the guarantee tightness; with early-stopping and proxy-model efficiency features, SPICE selects 10% of training data while matching or exceeding full-data tuning across 8 benchmarks with LLaMA2-7B and Qwen2-7B. This directly extends BPS's submodular theory from skill selection to data-domain selection, linking the same (1-1/e) guarantee to a novel information-conflict decomposition.

## Key Contributions

- **ε-decomposition**: formalizes how gradient conflicts cause the Fisher log-det information gain to decay slowly — quantifying the deviation from ideal submodularity as a function of conflict statistics
- **Conflict-aware penalization**: SPICE selector maximizes information while penalizing gradient misalignment; conflict reduction tightens data-dependent approximation factors toward (1-1/e)
- **Efficiency**: supports early stopping (via empirical convergence of marginal gains) and proxy models for scalable selection without full-model oracle calls
- **10% data, full performance**: matches or exceeds 6 methods including full-data tuning across 8 benchmarks with two 7B models

## Relevance

This follows the BPS submodular skill set thread from Dec 23: BPS establishes (1-1/e,1) bicriteria guarantees for budgeted skill selection via a monotone submodular benefit function. SPICE shows the same (1-1/e) machinery applies to data selection via Fisher log-det, and that the guarantee tightness depends on gradient conflict statistics — a new data-dependent approximation analysis that BPS's work could potentially incorporate on the skill side.

## My Thoughts

<!-- Add your own notes here -->
