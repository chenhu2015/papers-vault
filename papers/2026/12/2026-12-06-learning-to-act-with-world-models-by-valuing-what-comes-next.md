---
title: "Learning to Act with World Models by Valuing What Comes Next"
authors: ["Chenghao Gao", "Zhi Zhang", "Dian Jin", "Yihe Pan", "Doudou Zhou"]
date: 2026-11-09
arxiv_id: "2611.12200v2"
url: "https://arxiv.org/abs/2611.12200"
score: 0.84
topics: [agentic RL, RL training, reward model, PPO, LLM agent]
status: unread
---

# Learning to Act with World Models by Valuing What Comes Next

## Summary

WM-PPO couples a learned world model with PPO's critic to generate auxiliary dense rewards from imagined next states for every sampled action, directly addressing the sparsity of terminal rewards. For each action, the world model predicts the successor observation and the critic values it; comparisons among these values yield auxiliary policy advantages and auxiliary critic targets, gated by historical comparison accuracy. This raises ALFWorld success from 63.5% to 87.5% and ScienceWorld from 39.3% to 52.9% versus PPO, with no teacher or privileged information.

## Key Contributions

- WM-PPO: world model predicts next observation for each candidate action; critic values predicted successors to generate auxiliary per-action advantages
- Shared gate weights both the policy channel (auxiliary advantages) and value channel (auxiliary critic target) based on how reliably similar margins predicted real outcomes during training
- Policy, critic, and world model all learn from the agent's own interaction with no teacher
- Large gains on ALFWorld (+24pp) and ScienceWorld (+13.6pp) over PPO at comparable real-environment step budgets

## Relevance

Directly answers the SCALE follow-up question (Dec 5): uses world-model-predicted success probability as an intermediate dense reward signal for RL, generalizing SCALE's success-value approach via a learned dynamics model rather than a direct success predictor. This extends the agentic credit assignment cluster with a world-model-grounded axis distinct from SCALE (success probability from a direct predictor) and complements the World-Model Errors paper (Dec 3, which uses world-model errors to select rollout groups rather than to generate per-action advantages).

## My Thoughts

<!-- Add your own notes here -->
