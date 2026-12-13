---
title: "How Harnesses Reshape Agentic Search: Training Stateless Large Reasoning Models for Stateful Search"
authors: []
date: 2026-11-29
arxiv_id: "2611.39796v1"
url: "http://arxiv.org/abs/2611.39796v1"
score: 0.82
topics: [agentic RL, tool use, RL training, LLM agent, RLHF]
status: unread
---

# How Harnesses Reshape Agentic Search: Training Stateless Large Reasoning Models for Stateful Search

## Summary

H-Search jointly designs a stateful search harness and decision-level policy training, organising multi-turn search into self-contained state-conditioned decisions where explicit state transitions preserve cross-turn evidence without growing context windows. Harness-grounded on-policy self-distillation uses a frozen teacher with privileged information about evidence coverage and termination readiness to provide dense token-level guidance on student-generated trajectories, replacing final-outcome-only supervision. With a 27B backbone, H-Search achieves 79.8% average recall across five Wikipedia benchmarks, outperforming same-backbone baselines by at least 11.2 percentage points.

## Key Contributions

- Joint harness-policy co-design: same state-conditioned decision is the basic unit of both harness execution and policy supervision
- Explicit state transitions between turns: each invocation conditions only on current structured state, eliminating growing-context interference
- Harness-grounded on-policy self-distillation: frozen teacher uses privileged evidence-coverage and termination-readiness signals to generate dense token-level guidance on student trajectories
- Student operates within the same harness at inference with no privileged information or teacher access

## Relevance

Introduces a new joint design axis — harness structure as an enabler of dense process supervision — orthogonal to existing harness enforcement entries (IntAct, FCD) which address mutation and drift rather than co-design. H-Search complements the tool-use RL training cluster by showing that harness state (rather than outcome labels or rubrics) can serve as the supervision signal, connecting the agentic harness enforcement and RLHF training dynamics clusters.

## My Thoughts

<!-- Add your own notes here -->
