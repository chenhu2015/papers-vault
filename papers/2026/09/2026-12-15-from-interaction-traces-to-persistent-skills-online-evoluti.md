---
title: "From Interaction Traces to Persistent Skills: Online Evolution for Computer-Use Agents"
authors: ["Longtao Hu", "Xiao Liang", "Linchao Zhu"]
date: 2026-12-15
arxiv_id: "2609.04869"
url: "http://arxiv.org/abs/2609.04869v1"
score: 0.76
topics: [agentic RL, LLM agent, tool use, agentic]
status: unread
---

# From Interaction Traces to Persistent Skills: Online Evolution for Computer-Use Agents

## Summary

This paper presents an online skill-evolution framework that converts interaction trajectories and evaluator feedback into a persistent, versioned library of reusable procedures for computer-use agents without changing model parameters. Each iteration executes against a frozen library snapshot; evidence-guided skill updates become available in subsequent iterations, enabling cross-task-origin retrieval and versioned revision. Controlled comparison against an empty-library baseline across four OSWorld domains shows the evolving library achieves 5.7-18.6pp higher post-warmup success, while provenance-aware analysis reveals that repeated accepted edits do not guarantee recovery of originating tasks.

## Key Contributions

- Online skill-evolution: trajectories + evaluator feedback → persistent versioned library without model parameter changes
- Evidence-guided skill updates: library updates available in next iterations after frozen-snapshot execution
- Controlled ablation: full evolving-library vs empty-library under same agent, task sets, and iteration budget
- Provenance-aware analysis: tracks cross-task-origin retrieval and revision churn; repeated edits ≠ task recovery

## Relevance

Direct follow-up to SkillAny (Dec 14): where SkillAny selects skills dynamically at each step from current webpage state, this paper focuses on how those skills are built and evolved online from trajectories. SkillAny addresses inference-time selection; this paper addresses the library construction and maintenance problem. Together they form a complete skill-based agent loop: online induction (this paper) → state-conditioned selection (SkillAny). The finding that repeated revision doesn't guarantee recovery is an important caveat for skill induction systems.

## My Thoughts

<!-- Add your own notes here -->
