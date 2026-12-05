---
title: "Divergent Paths: Learning an Outcome-Predictive Representation of LLM Agent Trajectories"
authors: ["Alexander Gill", "Guram Gogia", "Francisco Guzmán"]
date: 2026-10-14
arxiv_id: "2610.19614"
url: "https://arxiv.org/abs/2610.19614"
score: 0.82
topics: [agentic RL, GRPO, RL training, LLM agent]
status: unread
---

# Divergent Paths: Learning an Outcome-Predictive Representation of LLM Agent Trajectories

## Summary

Precog-RM learns a transformer-based embedding space in which successful and failed rollouts of the same task separate, enabling few-shot outcome prediction (up to 0.95 AUROC) on unseen tasks and models long before trajectory termination. Deployed as an early stopping controller for GRPO on Tau2-Bench, Precog-RM cuts training FLOPs by 47.3% while maintaining performance comparable to baseline GRPO.

## Key Contributions

- Shared trajectory embedding space where success/failure separates; per-task discriminators achieve 0.95 AUROC
- Precog-RM: transformer meta-learner for few-shot outcome prediction that generalizes to unseen tasks and models
- Confident trajectory outcome prediction long before termination (early-stage divergence)
- GRPO early stopping controller: 47.3% FLOPs reduction without performance loss on Tau2-Bench

## Relevance

Connects to the "World-Model Errors" (Dec 3) thread on directing execution budget efficiently: where World-Model Errors uses advantage-change querying to skip low-value rollout groups, Precog-RM learns a representation-based predictor that stops entire trajectories early when outcome is predictable — a complementary angle on training efficiency under GRPO. Also relates to SCALE (today): where SCALE predicts success probability at each step for credit assignment, Precog-RM predicts it at trajectory level for training efficiency.

## My Thoughts

<!-- Add your own notes here -->
