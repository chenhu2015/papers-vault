---
title: "REFLECT: Intervention-Supported Error Attribution for Silent Failures in LLM Agent Traces"
authors: ["Xiaofeng Lin", "Yingxu Wang", "Tung Sum Thomas Kwok", "Daniel Guo", "Sahil Arun Nale", "Charles Fleming", "Guang Cheng"]
date: 2026-06-08
arxiv_id: "2606.09071v2"
url: "http://arxiv.org/abs/2606.09071v2"
score: 0.80
topics: [agentic, LLM agent, agentic RL, tool use]
status: unread
---

# REFLECT: Intervention-Supported Error Attribution for Silent Failures in LLM Agent Traces

## Summary

REFLECT closes the gap in silent failure attribution by diagnosing a candidate error step, testing it via controlled replay with a diagnosis-specific patch, and using the verified outcome flip as contrastive evidence to refine the final attribution. This diagnose-verify-refine loop achieves the highest localization accuracy among same-auditor methods across four benchmarks, with the largest gains on structured tool-use traces where silent failures are most damaging.

## Key Contributions

- Targets *silent failures*: errors in completed traces where no exception was raised but the final outcome was wrong
- Intervention-based verification: applies a diagnosis-specific patch to candidate error step and replays to check if outcome flips — avoids full re-execution cost
- Contrastive feedback loop: verified outcome flip feeds back into the attribution to refine it (addresses the gap that existing classifiers/LLM judges don't do)
- State-of-the-art localization on 4 benchmarks; largest gains on structured tool-use traces

## Relevance

Directly extends the agentic failure attribution thread (5 entries: ReCast, CO-GRAFT, Mechanistic Study, SIRCA, DeFA). Unlike SIRCA (static/no-replay) and DeFA (dependency graph), REFLECT uses targeted replay with diagnosis-specific patches — a middle ground between full re-execution and purely static methods. The contrastive verification loop is a natural next step from DeFA's attribution→skill-evolution feedback loop: here the feedback refines attribution quality rather than downstream skill training.

## My Thoughts

<!-- Add your own notes here -->
