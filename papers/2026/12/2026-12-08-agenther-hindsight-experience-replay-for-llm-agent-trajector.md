---
title: "AgentHER: Hindsight Experience Replay for LLM Agent Trajectory Relabeling"
authors: ["Liang Ding"]
date: 2026-12-08
arxiv_id: "2603.21357"
url: "https://arxiv.org/abs/2603.21357v4"
score: 0.76
topics: [agentic RL, LLM agent, RLHF training dynamics, tool use]
status: unread
---

# AgentHER: Hindsight Experience Replay for LLM Agent Trajectory Relabeling

## Summary

AgentHER adapts Hindsight Experience Replay to LLM agent trajectories: failed runs are relabeled as correct demonstrations for alternative achievable goals via a four-stage pipeline (failure classification → outcome extraction → LLM-guided relabeling with multi-judge confidence gating → data packaging). On WebArena and ToolBench, AgentHER improves over success-only training by +7.6–11.4% with 2× sample efficiency, converting the majority of discarded failures into SFT/DPO signal without any new rollouts.

## Key Contributions

- Adapts HER to natural-language agent trajectories: a failed trajectory for goal A is a successful demonstration for an achievable alternative goal B
- Four-stage pipeline with cross-model multi-judge verification (GPT-4o-mini + Qwen2.5-72B) reduces label noise from 5.9% to 2.9% and achieves 97.1% relabeling precision on WebArena
- +7.6–11.4% over success-only SFT across GPT-4o, Qwen2.5-72B/7B, LLaMA-3.1-8B; 2× sample efficiency
- Full relabeling pipeline costs $2.98 and 26 wall-clock minutes for 3,000 trajectories

## Relevance

Directly extends the off-policy LLM RL stability cluster (SeqSC on Dec 7, Advantage Matching on Dec 6) to the data-reuse angle: where SeqSC fixes the numerical instability of importance-ratio drift and Advantage Matching provides the principled off-policy objective, AgentHER provides the trajectory recycling mechanism that generates the off-policy data in the first place. The HER relabeling idea is a principled alternative to AdaOPD's prefix replay (Dec 7): rather than replaying historical prefixes, AgentHER reuses the entire failed trajectory by reframing its goal.

## My Thoughts

<!-- Add your own notes here -->
