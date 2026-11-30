---
title: "What Does an LLM Learn from Reinforcement Learning? A Mechanistic Interpretability Perspective with Fixed-SAE Track"
authors: ["Lingheng Du", "Yiming Tang", "Xufeng Duan", "Dianbo Liu"]
date: 2026-11-30
arxiv_id: "2609.15064"
url: "http://arxiv.org/abs/2609.15064v1"
score: 0.90
topics: [RLHF, RL training, agentic RL, reward model]
status: unread
---

# What Does an LLM Learn from Reinforcement Learning? A Mechanistic Interpretability Perspective with Fixed-SAE Track

## Summary

Using Fixed-SAE Track—a shared sparse autoencoder trained on pooled base + RL checkpoint activations—the authors find RL-induced representation drift is small, gradual, and concentrated in late layers, primarily enhancing ladder tokens and formatting scaffolds rather than reasoning content. Steering these features back into the base model recovers ~80% of RL's performance gain, providing mechanistic evidence that RL largely elicits capabilities the model already possesses rather than creating genuinely novel features. A synthetic benchmark confirms RL cannot instill novel features that were absent at initialization.

## Key Contributions

- **Fixed-SAE Track framework**: trains one shared SAE per layer on activations pooled across base + all RL checkpoints, holding feature directions fixed so representation shifts are rigorously comparable
- **RL drift is small and formatting-focused**: changes concentrate in late layers, primarily boosting ladder tokens (step breaks, answer delimiters) rather than problem-solving content features
- **Steering experiment**: activating the RL-enhanced features in the base model recovers ~80% of RL's performance gain, suggesting RL is largely feature elicitation
- **Synthetic novel-feature benchmark**: constructed task where the target feature is absent at init; shows RL cannot instill genuinely novel representations, only amplify existing ones

## Relevance

Directly confirms and mechanistically grounds the "Thinking Leakage" finding from 2026-11-29: RL gain ceilings are set by base model capabilities, not training. The ~80% steering recovery result is the most concrete quantitative evidence yet for the elicitation-vs-creation distinction, and complements the Fixed-SAE methodology for future interpretability work on RLHF training dynamics.

## My Thoughts

<!-- Add your own notes here -->
