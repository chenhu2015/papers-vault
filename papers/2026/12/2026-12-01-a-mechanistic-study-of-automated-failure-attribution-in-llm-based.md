---
title: "A Mechanistic Study of Automated Failure Attribution in LLM-based Agentic Systems"
authors: ["Wendy Zheng", "Liang Wu", "Yinhan He", "Mayank Darbari", "Jundong Li", "Liangjie Hong"]
date: 2026-12-01
arxiv_id: "2610.28811v1"
url: "http://arxiv.org/abs/2610.28811v1"
score: 0.80
topics: [agentic RL, LLM agent, reinforcement learning, RLHF]
status: unread
---

# A Mechanistic Study of Automated Failure Attribution in LLM-based Agentic Systems

## Summary

Linear probes applied to internal model activations uncover a 'knows-but-won't-say gap': LLMs encode sufficient information to correctly attribute agent failures but fail to surface it in their outputs. The paper proposes 'grafting', a manual inference-time intervention that exploits this latent knowledge without ground-truth labels, consistently outperforming direct-prompting approaches across multiple LLMs and benchmarks. This mechanistic finding implies that failure attribution is a retrieval problem over latent representations, not a reasoning problem.

## Key Contributions

- 'Knows-but-won't-say gap': linear probes show attribution information is present in internal activations but not generated in outputs
- Grafting: an inference-time intervention that steers outputs using latent attribution knowledge, without retraining or labels
- Empirical evaluation across multiple LLMs and benchmark settings validates consistent improvement over direct prompting
- Reframes automated failure attribution from a "can the model reason about failures?" question to "can we elicit what the model already knows?"

## Relevance

This paper bridges the mechanistic interpretability thread (Thinking Sparks!, Fixed-SAE Track) and the failure attribution thread (ReCast, CO-GRAFT). The key finding — models encode attribution knowledge but can't output it — is structurally analogous to the Fixed-SAE Track result that RL enhances existing features (the capability exists, the question is activation). The 'grafting' intervention is methodologically similar to CO-GRAFT's post-hoc attribution approach, now applied to failure localization.

## My Thoughts

<!-- Add your own notes here -->
