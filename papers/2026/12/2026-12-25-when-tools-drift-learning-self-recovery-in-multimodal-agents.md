---
title: "When Tools Drift: Learning Self-Recovery in Multimodal Agents"
authors: ["Jinyoung Park", "Dohwan Ko", "Jaewon Cho", "Injae Kim", "Seoung Choi", "Joo-Kyung Kim", "Hyunwoo J. Kim"]
date: 2026-12-23
arxiv_id: "2612.38997"
url: "http://arxiv.org/abs/2612.38997v1"
score: 0.78
topics: [multimodal models, vision-language models, VLM, tool use, LLM agent]
status: unread
---

# When Tools Drift: Learning Self-Recovery in Multimodal Agents

## Summary

This work studies silent tool drift in multimodal agents, where interface-preserving behavior changes produce misleading observations without explicit warning, and finds that existing agents rarely take corrective actions even with repair guidance. MMHealAgent is trained via drift-gated Context-Contrastive Self-Distillation (CCSD), which preserves the original policy until recovery is needed then amplifies teacher-induced preference for corrective actions using privileged context from successful recovery trajectories. It significantly improves self-recovery across four datasets without additional inference-time guidance.

## Key Contributions

- Formal study of silent tool drift: interface-preserving behavioral changes in deployed tools that produce misleading agent observations
- Automated framework for generating and verifying silent drifts from composable primitives grounded in real-world tool conventions
- CCSD training: drift-gated self-distillation that constructs privileged context from successful recovery trajectories and amplifies correction-preference
- Self-recovery improvements across four datasets with no additional inference-time overhead

## Relevance

Extends the tool use and multimodal agent threads — connects the Sibyl/Ecdysis harness repair theme (Dec 24) to multimodal VLM agents specifically. Silent tool drift is a failure mode directly relevant to real-world LLM agent deployment and to the harness self-repair interest surfaced by the Sibyl-AutoResearch paper.

## My Thoughts

<!-- Add your own notes here -->
