---
title: "Agent-ToM: Learning to Monitor Autonomous LLM Agents via Theory-of-Mind Reasoning"
authors: ["Nesreen K. Ahmed", "Nima Nafisi"]
date: 2026-11-30
arxiv_id: "2605.24216"
url: "http://arxiv.org/abs/2605.24216v1"
score: 0.78
topics: [LLM agent, agentic RL, agentic, multimodal]
status: unread
---

# Agent-ToM: Learning to Monitor Autonomous LLM Agents via Theory-of-Mind Reasoning

## Summary

Agent-ToM frames autonomous agent monitoring as learning from Theory-of-Mind reasoning—inferring agent beliefs, intent hypotheses, and behavioral deviations over full trajectories via a Reason-Verify-Refine pipeline—and distills critique signals into a persistent semantic guardrail memory for reuse across episodes. Evaluated on SHADE-Arena and CUA-SHADE-Arena, it achieves strong precision-recall balance and outperforms ensemble monitoring baselines with a coherent two-call pipeline.

## Key Contributions

- **ToM-structured trajectory analysis**: explicitly models agent beliefs, intent hypotheses (with confidence), expected actions, and deviations from task-consistent baselines
- **Reason-Verify-Refine pipeline**: structured inference that constructs then validates monitoring decisions before committing, reducing false positives
- **Semantic guardrail memory**: distilled from critique signals across episodes; enables reuse of belief- and intent-conditioned constraints without re-reasoning from scratch
- **Beats ensemble baselines**: outperforms prior monitoring methods including ensemble approaches while using fewer LLM calls

## Relevance

Follow-up to "Learning to Steer LLM Agents" (2026-11-29): where that paper trains a steering agent to correct goal drift reactively during execution, Agent-ToM trains a monitoring agent to detect covert misalignment proactively over full trajectories. The persistent guardrail memory is an interesting complement to the steering/supervision thread—it accumulates cross-episode safety knowledge rather than acting per-trajectory.

## My Thoughts

<!-- Add your own notes here -->
