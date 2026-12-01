---
title: "DeFA: Dependency-Guided Failure Attribution for LLM Agents"
authors: ["Bo Deng", "Xinlei Zheng", "Yi Wei", "Kang Zhou", "Chongyang Tao", "Renzhao Liang", "Xuanren Chen", "Lifan Guo", "Chi Zhang"]
date: 2026-12-01
arxiv_id: "2610.01256v1"
url: "http://arxiv.org/abs/2610.01256v1"
score: 0.78
topics: [agentic RL, LLM agent, tool use, multimodal, vision-language]
status: unread
---

# DeFA: Dependency-Guided Failure Attribution for LLM Agents

## Summary

DeFA builds an event dependency graph over agent trajectories combining protocol relations and semantic dependencies, traces failure propagation, and identifies decisive errors with segmentation support for long trajectories; it also applies to multimodal (image/video) trajectories. Using DeFA's diagnoses as feedback for skill evolution in Trace2Skill improves downstream task accuracy by 6-15 percentage points over the native pipeline — the first paper in this thread to close the attribution→RL-training feedback loop explicitly.

## Key Contributions

- Event dependency graph combining protocol relations and semantic dependencies across trajectory steps
- Failure propagation graph traces decisive errors vs. downstream symptoms; segmentation handles long trajectories
- Multimodal applicability: image and video trajectory attribution, not just text
- Attribution-to-skill-evolution feedback loop: DeFA diagnoses feed into Trace2Skill, improving future task performance by 6-15pp

## Relevance

DeFA closes the loop from the attribution thread back to the agentic RL thread: failure diagnoses become training signal for skill evolution. This is the most explicit demonstration that attribution methods have direct downstream value for agent training, following the thread from ReCast (contrastive step representations), CO-GRAFT (Shapley attribution of RL gains), and SIRCA (static intervention attribution). The multimodal support extends the thread into the VLM/multimodal thread.

## My Thoughts

<!-- Add your own notes here -->
