---
title: "Rethinking Reasoning Effort Training in Large Language Models: On-Policy Distillation or Reinforcement Learning?"
authors: ["Tianliang Lv", "Hao Li", "Xinchao Xu", "Zhengkun Zhang", "Ju Huo"]
date: 2026-11-29
arxiv_id: "2611.32131v1"
url: "http://arxiv.org/abs/2611.32131v1"
score: 0.85
topics: [RL training, RLHF, reinforcement learning, agentic RL]
status: unread
---

# Rethinking Reasoning Effort Training in Large Language Models: On-Policy Distillation or Reinforcement Learning?

## Summary

Comparing length-penalized RL and multi-teacher on-policy distillation (OPD) for reasoning effort control, this paper finds RL reliably compresses a single policy (70% thinking-token reduction on AIME25 without accuracy loss) but collapses effort tiers when trained jointly — because a sequence-level reward cannot distinguish tier-specific from shared behavior. Multi-teacher OPD separates tiers cleanly via state-level targets; a single token-level KL anchor on the high tier during one RL stage achieves comparable separation, and natural-language effort instructions make the separation emerge from the start of training.

## Key Contributions

- Identifies a fundamental limitation of sequence-level RL rewards for multi-tier effort control: cannot separate tier-specific from shared behavior
- Multi-teacher OPD achieves 58%/43% fewer thinking tokens for low/medium tiers vs high, with +3.1pp accuracy on 33 benchmarks
- A single token-level KL anchor on the high tier unifies compression and separation in one RL stage — practical recipe
- Shows that the RL-induced separation does not transfer to unseen agentic tasks (effort acts through interaction turns, not thinking length)

## Relevance

Directly connects to the RLHF training dynamics thread and the adaptive reasoning thread: explains why RL is insufficient for effort-tier separation and proposes a hybrid recipe. The OOD agentic transfer failure is a critical warning: reasoning compression built on static-task RL may not hold on agentic tasks.

## My Thoughts

<!-- Add your own notes here -->
