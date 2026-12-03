---
title: "Matched-Context Group Policy Optimization for LLM Agent Training"
authors: ["Chenxu Zhang", "Yaorui Shi", "Wenlong Zhang", "Jianchao Tan", "Zihan Wang", "Yiming Cheng"]
date: 2026-10-09
arxiv_id: "2610.13755v1"
url: "http://arxiv.org/abs/2610.13755v1"
score: 0.86
topics: [GRPO, agentic RL, RL training, reward model, agentic, LLM agent]
status: unread
---

# Matched-Context Group Policy Optimization for LLM Agent Training

## Summary

MCGPO improves GRPO credit assignment for long-horizon agents by constructing weighted action preferences from already-collected trajectories with matched comparison contexts (pre-action state summaries + rubric progress). Fixed folds separate candidate decisions from terminal outcomes, with support-dependent evidence weights scaling an auxiliary pairwise objective alongside shared GraphGPO task learning. Improves over GRPO by 0.47–5.16pp on ALFWorld and WebShop across Qwen2.5 and Qwen3 model families.

## Key Contributions

- Context matching for action comparisons: comparisons only valid when comparison contexts (state + rubric progress) match between rollouts
- Two-action support with ordered exact/coarse matching rules ensures only high-quality pairwise comparisons contribute
- Fixed folds prevent outcome contamination of candidate-decision selection
- Reuses rollout data without re-rollout, keeping training critic-free

## Relevance

Extends the agentic credit assignment thread (13 entries) by targeting a specific failure mode of GRPO for long-horizon tasks: naive group comparisons ignore whether the compared actions faced comparable contexts. Directly complements MemComposer (ExPO/GRPO for memory assembly) and ProbePO (probe-guided credit redistribution) by tackling the comparison validity problem rather than the advantage weighting or value estimation problem.

## My Thoughts

<!-- Add your own notes here -->
