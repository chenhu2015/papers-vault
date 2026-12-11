---
title: "TRCA: Transition-wise Rubric Credit Assignment for Long-horizon LLM Agents"
authors: ["Huan Zhang", "Mingju Chen", "Dongxu Zhou", "Can Lv", "Heng Chang", "Sen Cui", "Faguo Wu", "Shiji Zhou"]
date: 2026-08-17
arxiv_id: "2608.16156v2"
url: "http://arxiv.org/abs/2608.16156v2"
score: 0.88
topics: [agentic RL, RL training, GRPO, reward model, agentic, LLM agent]
status: unread
---

# TRCA: Transition-wise Rubric Credit Assignment for Long-horizon LLM Agents

## Summary

TRCA assigns per-transition credit for long-horizon LLM agents without learned evaluators or successful-trajectory anchors by evaluating each action via three rubric dimensions: Evidence (task-relevant information acquired), Execution (valid task steps taken), and Invalidity (regressive or invalid behavior). Foundational Rubric Reward measures local transition quality; Breakthrough Rubric Reward tracks newly covered Evidence/Execution conditions to reward incremental progress. Combined with terminal outcomes, these produce fine-grained step-level advantages; on ALFWorld, WebShop, and seven SearchQA benchmarks, TRCA improves WebShop score 6.0–12.6% with Qwen2.5-7B and average SearchQA score 1.9–18.3% with Qwen2.5-3B.

## Key Contributions

- Three per-transition rubric dimensions (Evidence, Execution, Invalidity) derived without ground-truth answers or learned evaluators
- Foundational Rubric Reward for local transition quality; Breakthrough Rubric Reward for incremental task progress (newly covered conditions)
- Works in the low-success-anchor regime of early RL training without relying on successful trajectories
- Consistent improvements on ALFWorld, WebShop, and 7 SearchQA benchmarks across 3B and 7B Qwen2.5 backbones

## Relevance

TRCA directly extends the ProCAP behavioral dimension thread: ProCAP decomposes credit into Compliance, Adaptation, and Progress using an LLM judge; TRCA independently converges on a similar three-axis transition-wise evaluation (Evidence, Execution, Invalidity) using rule-based rubric judgments, without requiring a frozen judge or successful anchors. TRCA is simpler to apply and complementary to ProCAP's judge-graded approach.

## My Thoughts

<!-- Add your own notes here -->
