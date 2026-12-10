---
title: "Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution"
authors: ["Jiaxi Li", "Huaqin Zhao", "Zhisheng Qi", "Haowen Xu", "Bing He", "Zhongzhi Li", "Ninghao Liu", "Yu Wang", "Jin Lu"]
date: 2026-12-08
arxiv_id: "2612.12383v1"
url: "http://arxiv.org/abs/2612.12383v1"
score: 0.83
topics: [agentic RL, LLM agent, agentic, tool use]
status: unread
---

# Forth-and-Back: Experiential Learning for Self-Evolving Agents through Back-Propagated Failure Attribution

## Summary

Forth-and-Back pairs forward skill distillation from successful trajectories with backward stepwise failure tracing to identify root causes of errors in self-evolving LLM agents. Identified failure causes are used to repair defective skills and distill fine-grained failure experiences that guide future skill invocations and primitive actions, closing the loop between attribution and training. On WebArena-verified and AppWorld, Forth-and-Back gains up to 10.3pp in task success and 12.0pp in scenario completion over strongest baselines.

## Key Contributions

- Backward stepwise tracing propagates failure attribution through execution steps to identify root-cause actions (not just terminal failure)
- Forward distillation induces reusable skills from successful trajectory segments
- Failure experiences (fine-grained, step-level) guide future skill invocations and primitive action selection
- Evaluated on WebArena-verified (+10.3pp) and AppWorld (+12.0pp task / +7.9pp scenario) over strong baselines; code publicly available

## Relevance

Forth-and-Back advances two clusters simultaneously: agentic failure attribution (backward tracing to root causes) and hindsight trajectory augmentation (failure experiences distilled as future guidance). It complements AgentBlackBox (Dec 9: counterfactual world model for failure repair) by operating at the skill rather than trajectory level — where AgentBlackBox trains a world model to predict repairs, Forth-and-Back uses attributed failures to directly repair skills and distill experience for future decisions.

## My Thoughts

<!-- Add your own notes here -->
