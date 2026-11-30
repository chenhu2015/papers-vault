---
title: "ReCast: Attribution-Oriented Step Representation Learning for LLM-Based Agent Systems"
authors: ["Weilin Jin", "Mingyu Wang", "Taiyu Zhu", "Ziqi Zhou", "Wenbo Li", "Haoyang Huang", "Nan Duan", "Yifan Wu", "Ying Li", "Zhonghai Wu"]
date: 2026-11-30
arxiv_id: "2610.11334"
url: "http://arxiv.org/abs/2610.11334v1"
score: 0.82
topics: [agentic RL, LLM agent, tool use]
status: unread
---

# ReCast: Attribution-Oriented Step Representation Learning for LLM-Based Agent Systems

## Summary

ReCast transforms frozen LLM hidden states into attribution-oriented step representations by selecting relevant layers and constructing complementary pattern and deviation features, trained with contrastive and ranking objectives to maximally separate root-cause failure steps from benign ones. Evaluated on the new ReCast-2K dataset and four benchmarks, it surpasses the strongest baseline by 5.65–9.19 percentage points on Hit@1 for identifying the earliest failure-causing step.

## Key Contributions

- **Attribution-oriented step representations**: contrastive + ranking training objective explicitly optimizes hidden-state projections for the failure attribution task, rather than using raw hidden states
- **Pattern + deviation features**: two complementary feature types—pattern captures the step's own content, deviation captures how it diverges from prior context
- **ReCast-2K**: new training dataset for failure attribution in LLM agent systems
- **Strong attribution accuracy**: +5.65pp and +9.19pp Hit@1 improvement on two benchmarks vs best baseline

## Relevance

Extends the agentic credit assignment cluster with a post-hoc attribution angle: rather than online credit during RL, ReCast identifies which completed step caused failure. Complements CO-GRAFT (role-level attribution of RL gains) and CARE (counterfactual credit at decision time) by targeting retrospective failure diagnosis — useful for data curation and RL curriculum design.

## My Thoughts

<!-- Add your own notes here -->
