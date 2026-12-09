---
title: "AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents"
authors: ["Guoshenghui Zhao", "Jinting Liu", "Tan Yu", "Weijie Zhao"]
date: 2026-12-08
arxiv_id: "2612.13437"
url: "https://arxiv.org/abs/2612.13437"
score: 0.75
topics: [agentic RL, LLM agent, agentic failure attribution]
status: unread
---

# AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents

## Summary

AgentBlackBox converts failed agent executions into replay-verified counterfactual supervision: it diagnoses failures, proposes executable repairs, and evaluates them through verified replay from appropriate restart conditions; these counterfactual branches train a Counterfactual Agent World Model (CAWM) to predict outcomes and post-repair trajectories. CAWM's primary ranking score is read before trajectory decoding, achieving threshold-grouped average precision of .73/.57/.55 on 2WikiMultiHopQA/DBBench/OSBench and recovering 84–92% of failures with one repair trial.

## Key Contributions

- Replay-verified repair generation: repairs are validated against environment re-execution, not just LLM judgement, ensuring proposed fixes are actually executable
- CAWM (Counterfactual Agent World Model) predicts both outcomes and post-repair trajectories; ranking score consulted before decoding to avoid unnecessary execution
- Failure-to-training pipeline: failed executions become structured supervision for the world model, closing the data flywheel on agent errors
- 84–92% failure recovery rate with one repair trial across three benchmarks; 32 more failures recovered than final-answer-check baseline on 2WikiMultiHopQA

## Relevance

Extends the agentic failure attribution cluster (8 prior entries) with an execution-verified counterfactual approach: unlike attribution methods that identify why a trajectory failed, AgentBlackBox goes further — it learns to predict what repair would have worked. The CAWM connects to the agentic oversight/monitoring thread (predict outcomes before committing to execution) and the HSL/counterfactual distillation thread (failed trajectories as training signal).

## My Thoughts

<!-- Add your own notes here -->
