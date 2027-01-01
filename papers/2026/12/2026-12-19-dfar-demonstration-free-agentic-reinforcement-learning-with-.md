---
title: "DFAR: Demonstration-Free Agentic Reinforcement Learning with Curriculum Reward for Visually-Rich Document Question Answering"
authors: ["Wenxuan Zhao", "Xin Wei", "Zhiyu Lin"]
date: 2026-12-19
arxiv_id: "2612.31885"
url: "https://arxiv.org/abs/2612.31885"
score: 0.83
topics: [agentic RL, RL training, multimodal models, vision language models, tool use, VLM, LLM agent]
status: unread
---

# DFAR: Demonstration-Free Agentic Reinforcement Learning with Curriculum Reward for Visually-Rich Document Question Answering

## Summary

DFAR trains a multimodal tool-use agent for visually-rich document QA using pure RL with no expert trajectories, formulating the task as an evidence-constrained multi-step decision process where local perception actions can only operate on pages already retrieved. A curriculum reward progresses the policy from action executability through evidence relevance to answer correctness, guiding cold-start RL away from invalid tool calls. DFAR improves Qwen3-VL-8B by an average of 16.72% across ViDoSeek, SlideVQA, and MMLongBench, surpassing the strongest baseline by 2.17%.

## Key Contributions

- Evidence-constrained multi-step decision process enforces prerequisite ordering: local perception (crop, OCR) can only operate on pages exposed by prior retrieval actions, preventing invalid tool calls by construction
- Three-stage curriculum reward: action executability → evidence relevance → answer correctness; guiding cold-start RL without any expert trajectories
- Demonstration-free cold-start: no human-annotated tool-use trajectories required, relying purely on curriculum-shaped RL signal
- State-of-the-art on ViDoSeek, SlideVQA, MMLongBench with Qwen3-VL-8B (+16.72% over backbone, +2.17% over best baseline)

## Relevance

DFAR directly addresses the Dec 31 Step-Opt++ curriculum follow-up: rather than reactively repairing zero-reward rollouts (Step-Opt++) or filtering hard prompts, DFAR uses a staged curriculum that proactively lifts the policy from valid actions to evidence acquisition to answering — sidestepping the cold-start zero-reward problem entirely. The evidence-constraint mechanism also connects to CARE-OPD's consequential turn identification: DFAR enforces a hard prerequisite graph over multi-step tool calls, making every turn structurally accountable.

## My Thoughts

<!-- Add your own notes here -->
