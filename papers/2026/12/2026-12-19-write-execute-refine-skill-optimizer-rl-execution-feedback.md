---
title: "Write, Execute, Refine: From Skill Follower to Skill Optimizer via Reinforcement Learning from Execution Feedback"
authors: ["Kang Peng", "Zhiwei Zhang", "Yichen Zhang", "Zezhong Wang", "Yiming Du", "Geng Tu", "Baojun Wang", "Bin Liang", "Ruifeng Xu", "Kam-Fai Wong"]
date: 2026-12-19
arxiv_id: "2608.17587"
url: "https://arxiv.org/abs/2608.17587"
score: 0.83
topics: [agentic RL, RL training, tool use, LLM agent, reward model]
status: unread
---

# Write, Execute, Refine: From Skill Follower to Skill Optimizer via Reinforcement Learning from Execution Feedback

## Summary

WER trains a Skill Optimizer outside a frozen executor using group-relative rewards from programmatic execution verification, filtering for mixed-outcome instances where the model can learn from contrasting successes and failures. Matched successful and failed trajectories form subsequent refinement training states, so the optimizer directly learns from consequences of its own earlier outputs. On BFCL v4 multi-turn and tau2-bench, WER improves Pass@1 by 7.80 and 6.06 points; a 4B optimizer outperforms all evaluated off-the-shelf general-purpose LLMs in the same role.

## Key Contributions

- Multi-phase framework that separates skill optimizer training from agent execution: optimizer proposes, frozen executor runs, verifier scores, scores become group-relative rewards
- Filtering for mixed-outcome instances (some successes, some failures) to construct informative training states; purely successful or purely failed batches are discarded
- Matched success/failure trajectory pairs as refinement states, so the optimizer learns from the execution consequences of its own earlier skill proposals
- 4B Skill Optimizer trained with WER achieves 76.63% on BFCL v4, outperforming larger off-the-shelf LLMs in the same skill-optimizer role

## Relevance

Directly in the rollback reward / execution-feedback-as-RL-signal thread. Skill-α trains a skill-generation policy using rollback reward measuring downstream execution delta; WER trains a skill-optimizer policy using group-relative execution verification rewards. The key structural parallel: both use execution outcomes on the modified skill as the training signal, rather than format or reference-answer rewards. Together they generalise rollback reward from single-skill editing (Skill-α) to iterative skill refinement across a diverse corpus (WER).

## My Thoughts

<!-- Add your own notes here -->
