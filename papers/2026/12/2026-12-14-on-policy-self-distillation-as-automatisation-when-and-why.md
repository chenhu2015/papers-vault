---
title: "On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models"
authors: ["Tommaso Green", "Ava Batchkala", "Henry Conklin", "Seraphina Goldfarb-Tarrant"]
date: 2026-12-10
arxiv_id: "2612.17319"
url: "https://arxiv.org/abs/2612.17319"
score: 0.91
topics: [RLHF, RLAIF, agentic RL, reinforcement learning, reward model]
status: unread
---

# On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models

## Summary

Uses the V-information (usable information) framework to explain when and why OPSD causes thinking collapse in reasoning models: the student shortens reasoning in proportion to how long and relevant the privileged context is, with full collapse occurring when the context is the model's own rollout. The mechanistic account draws on cognitive automatisation — OPSD makes reasoning automatic (low V-information), so the model cuts most where it previously reasoned longest, degrading performance as task difficulty increases and generalising outside the training domain. A newly identified failure mode: students inherit the teacher's trust in context, creating systematic vulnerability to malicious context injection.

## Key Contributions

- V-information framework applied to OPSD: quantifies how much usable information the student's reasoning provides about the correct answer given the privileged context — when V-info drops near zero, reasoning collapses
- Automatisation account: practice-driven collapse analogous to cognitive neuroscience (controlled → automatic) — the model ceases to deliberate because deliberation yields no additional predictive gain
- Empirical finding: collapse severity is proportional to pre-training reasoning length on a task; difficulty-dependent degradation generalises outside the training domain
- Safety failure mode: student inherits teacher's trust in context, making trained models more vulnerable to malicious or adversarial privileged-context injection than the base model

## Relevance

Directly extends the OPSD cluster opened by 2612.04920 (activation offset / recentering paper from Dec 13): that paper identified a mechanistic symptom (activation offset), this paper provides the theoretical account (V-information / automatisation) and uncovers a qualitatively distinct second failure mode (robustness/safety). Together they give a two-layer picture of OPSD pathology: activation-level (correctable by recentering at inference) and information-theoretic (structural collapse tied to task difficulty, with safety consequences). This is a strong addition to the RLHF training dynamics cluster.

## My Thoughts

<!-- Add your own notes here -->
