---
title: "Counterfactual Distillation: Internalizing Reflective Experience into LLM Agent"
authors: ["Rui Ge", "Yichao Fu", "Yu-Yang Qian", "Junda Su", "Yiming Zhao", "Hao Zhang"]
date: 2026-03-17
arxiv_id: "2603.16843"
url: "https://arxiv.org/abs/2603.16843"
score: 0.78
topics: [agentic RL, GRPO, LLM agent, reinforcement learning]
status: unread
---

# Counterfactual Distillation: Internalizing Reflective Experience into LLM Agent

## Summary

Counterfactual Distillation organises exploration as tree-structured search where the agent reflects on past decision points and generates alternative branches with experience-guided decisions; these revised actions are then distilled as counterfactual targets — the model learns to predict the corrected action from the original history without seeing the experience, expanding out-of-distribution behaviour patterns. Across interactive coding and agentic tasks, it beats GRPO and experience-based baselines by up to 14 percentage points on Pass@128; interleaved with RL updates it further raises Pass@1 on Sokoban by 8pp over extended GRPO.

## Key Contributions

- Diagnoses distribution sharpening in RLVR: sparse-reward outcome-driven RL reinforces already-successful behaviours without improving broader problem-solving capacity (Pass@k)
- Tree-structured exploration from past decision points: agent re-enters trajectory at a branching point with accumulated experience and makes an experience-guided revised decision
- Counterfactual distillation: trains model to predict revised action from the original history without seeing the experience — internalizes exploration into the policy
- Complementary to RL: interleaving with GRPO updates raises Pass@1 ceiling, showing the two objectives address different coverage vs. precision tradeoffs

## Relevance

Intersects the agentic credit assignment and GRPO training threads: whereas LHCA (today) modifies the per-action reward weighting, Counterfactual Distillation modifies the training data itself — generating counterfactual supervision that covers decision points GRPO's sharpening would otherwise ignore. Together they attack the sparse-reward coverage problem from complementary angles.

## My Thoughts

<!-- Add your own notes here -->
