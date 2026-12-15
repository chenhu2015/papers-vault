---
title: "Learning without Overwriting: A Theory of Self-Distillation and Supervised Fine-Tuning in Continual Reasoning"
authors: ["Shinichi Uemura", "Taiji Suzuki"]
date: 2026-12-15
arxiv_id: "2610.05200"
url: "http://arxiv.org/abs/2610.05200v2"
score: 0.86
topics: [RLHF, agentic RL, RL training, RLAIF]
status: unread
---

# Learning without Overwriting: A Theory of Self-Distillation and Supervised Fine-Tuning in Continual Reasoning

## Summary

This paper gives a unified theoretical analysis of OPSD and SFT dynamics in continual reasoning by modelling LLM reasoning as search over a DAG. The key result is that OPSD with hints from correct outputs avoids catastrophic forgetting via sparse gradient updates induced by hint structure, whereas SFT can overwrite prior knowledge via dense updates along training paths. Pre-training diversity is identified as a third necessary condition: it determines whether a post-trained model can reach a correct output when a rollout starts from an intermediate state.

## Key Contributions

- DAG model of LLM reasoning that unifies analysis of OPSD and SFT post-training dynamics
- Proof that OPSD with hints induces sparse gradient updates → continual learning without forgetting
- Proof that SFT induces dense updates along training paths → catastrophic forgetting of unvisited paths
- Pre-training diversity result: determines whether rollouts from intermediate states can reach correct outputs post-training

## Relevance

Directly extends the Dec 13 (activation offset) and Dec 14 (automatisation/V-information) OPSD papers with a theoretical foundation: where those papers identified symptoms and mechanisms of OPSD failure, this paper provides an optimisation-level characterisation of why OPSD avoids forgetting (sparsity) while SFT does not (density). The hint structure sparsity result also resonates with VISOR's segment-aware training (today), both pointing to the importance of targeted rather than uniform gradient updates in post-training.

## My Thoughts

<!-- Add your own notes here -->
