---
title: "CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information"
authors: ["Qing Zong", "Yue Guo", "Zecong Tang", "Yisen Gao", "Jiayu Liu", "Yuxuan Liu", "Zhanqiu Zhang", "Yiwen Guo", "Yangqiu Song"]
date: 2026-12-15
arxiv_id: "2612.18226"
url: "http://arxiv.org/abs/2612.18226v1"
score: 0.76
topics: [agentic RL, LLM agent, RL training, multimodal]
status: unread
---

# CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information

## Summary

CoWISE jointly trains an LLM agent and a world model such that the world model learns what to express from the agent's task outcome rather than reproducing exact observations. During joint training the agent keeps or revises actions based on world-model predictions, so task outcome selects which predictions help the agent succeed and the world model adapts what it expresses as agent abilities evolve. With 7B/9B backbones CoWISE outperforms all baselines and many frontier API-called models on four benchmarks, with both effects confirmed: the agent performs well alone under noisy observations, and the world model's preferred output forms are task-dependent but backbone-consistent.

## Key Contributions

- Task-outcome-shaped world model: world model optimised to express content that helps the agent succeed, not reproduce observations
- Cold start for form diversity, then joint training where task outcome selects helpful world-model forms
- Shared backbone for agent and world model; agent internalises world-model abilities at inference time
- Empirical: 7B/9B outperforms frontier API-called models on four benchmarks; agent robust under noisy observations

## Relevance

Connected to the Dec 14 V-information thread: CoWISE operationalises "usable information" (V-information) at the world-model level — the world model is explicitly trained to retain only the information that is usable by the agent for the task, discarding observation detail that doesn't help. This is a training-time analogue to V-information's measurement of information utility. Also extends the Echoverse/Simulate-to-Generalize environment-co-evolution cluster (Dec 12) by making the world model's expressive content itself the adaptation target.

## My Thoughts

<!-- Add your own notes here -->
