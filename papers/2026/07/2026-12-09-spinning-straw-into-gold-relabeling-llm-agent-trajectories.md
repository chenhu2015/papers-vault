---
title: "Spinning Straw into Gold: Relabeling LLM Agent Trajectories in Hindsight for Successful Demonstrations"
authors: ["Zichao Li", "Gang Wu", "Zichao Wang", "Ruiyi Zhang", "Wanrong Zhu", "Ryan A. Rossi", "Vlad I Morariu", "Jihyung Kil"]
date: 2026-07-05
arxiv_id: "2607.04235"
url: "https://arxiv.org/abs/2607.04235"
score: 0.82
topics: [agentic RL, LLM agent, trajectory data augmentation]
status: unread
---

# Spinning Straw into Gold: Relabeling LLM Agent Trajectories in Hindsight for Successful Demonstrations

## Summary

Hindsight Supervised Learning (HSL) uses an auxiliary LLM to review each completed trajectory and relabel it with all natural-language goals the agent actually achieved — turning unintended successes into supervised training pairs. Two complementary techniques, irrelevant-action masking and sample reweighting, mitigate suboptimality in the relabeled data. HSL is plug-in compatible with SFT and DPO, delivering larger gains on long-horizon tasks with diverse goal spaces, and on ALFWorld it surpasses baselines trained on the full dataset while using only one quarter of ground-truth demonstrations.

## Key Contributions

- HSL supervision source: unintended yet successful goals embedded within agent rollouts — an overlooked supervision signal that existing methods discard
- Auxiliary LLM as a goal annotator: reviews completed trajectory and relabels with all goals actually achieved, not just the intended one
- Irrelevant-action masking and sample reweighting to suppress suboptimal actions in relabeled data
- Plug-in compatible with SFT and DPO; 4× sample efficiency on ALFWorld versus full-dataset baselines

## Relevance

Directly on the AgentHER follow-up thread: AgentHER relabels failed trajectories with achievable alternative goals (goal relabeling); HSL relabels completed trajectories with all achieved goals (success mining). Together they represent two directions for hindsight trajectory augmentation — HSL mines upside from successes, AgentHER recycles downside from failures. Both are sample-efficient alternatives to collecting more ground-truth demonstrations.

## My Thoughts

<!-- Add your own notes here -->
