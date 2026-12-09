---
title: "Learned Hindsight Credit Assignment for Long-Horizon LLM Agents"
authors: ["Varun Yerram", "Gaurav Gupta", "Jerry Kong", "Abhijeet Awasthi", "Luke Huan", "Narayanan Sadagopan"]
date: 2026-12-06
arxiv_id: "2612.09361"
url: "https://arxiv.org/abs/2612.09361"
score: 0.90
topics: [agentic RL, RL training, agentic credit assignment, GRPO, reinforcement learning]
status: unread
---

# Learned Hindsight Credit Assignment for Long-Horizon LLM Agents

## Summary

LHCA trains a lightweight parameter-efficient estimator of the hindsight conditional — given an outcome and state, how likely was the action taken — and compares it to current policy likelihood to produce fine-grained action attribution scores. These scores are integrated into the GRPO objective to amplify or suppress each action's share of reward proportionally to its realized causal contribution. Across ALFWorld, Sokoban, and BabyAI at 1.5B/3B/7B scale, LHCA beats outcome-based GRPO in >80% of pairwise seed comparisons, foresight methods in 88%, and prompted hindsight in ~70%; combining LHCA with a state-matching approach attains the best mean success in every setting at 3B/7B.

## Key Contributions

- Frames hindsight credit assignment as a learnable estimation problem: trains a hindsight conditional model p(action | outcome, state) separately from the policy, avoiding repeated prompting
- Action-level attribution computed as ratio of hindsight conditional to current policy likelihood, integrated directly into GRPO as a per-action weight
- Lightweight parameter-efficient estimator is model-size agnostic; evaluated at 1.5B, 3B, 7B
- Shows LHCA is complementary to state-matching-based approaches; combined method achieves best mean success in every ALFWorld and Sokoban setting at 3B/7B

## Relevance

Directly advances the agentic credit assignment cluster (18 prior entries): unlike hindsight prompting (AgentHER) or prospective credit methods, LHCA explicitly learns the causal attribution signal as a small side model, making it cheap to deploy at inference time. The integration into GRPO connects this directly to the GRPO training efficiency and off-policy stability threads.

## My Thoughts

<!-- Add your own notes here -->
