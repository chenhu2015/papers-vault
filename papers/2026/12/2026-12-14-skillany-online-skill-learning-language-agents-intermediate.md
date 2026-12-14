---
title: "SkillAny: Online Skill Learning for Language Agents at Any Intermediate State"
authors: ["Jiaxi Li", "Ke Deng", "Yun Wang", "Jingyuan Huang", "Yucheng Shi", "Yuanfu Sun", "Qiaoyu Tan", "Jin Lu", "Ninghao Liu"]
date: 2026-06-03
arxiv_id: "2606.04391"
url: "https://arxiv.org/abs/2606.04391"
score: 0.74
topics: [agentic, LLM agent, tool use, agentic RL]
status: unread
---

# SkillAny: Online Skill Learning for Language Agents at Any Intermediate State

## Summary

SkillAny enables language agents to retrieve and invoke reusable skills at any intermediate task state rather than only at task initialisation, addressing the mismatch between static skill retrieval and dynamic webpage transitions in web automation. Three components jointly drive this: sliding-window extraction turns completed trajectories into sub-procedures applicable beyond task boundaries, a dual text-code representation makes each skill both retrievable and executable, and step-level task-state retrieval selects skills conditioned on both task goal and current webpage state. On WebArena across five domains, SkillAny achieves 37.5% success with GPT-4.1 and 24.3% with Qwen3-4B, corresponding to relative gains of +10.6% and +10.0% over the strongest baseline.

## Key Contributions

- Step-level task-state retrieval: skills selected at each step based on current webpage state + task goal, not fixed at task init — directly addresses the static/dynamic alignment gap
- Sliding-window sub-procedure extraction: completed trajectories are windowed into reusable sub-procedures beyond task-level boundaries, increasing skill applicability across task instances
- Dual text-code representation: natural language description for semantic retrieval + executable code for invocation — maintains both channels without redundancy
- +10.6% / +10.0% relative gains over strongest baselines on WebArena (GPT-4.1 / Qwen3-4B); open-source release

## Relevance

Connects to the agentic harness enforcement cluster (H-Search, SHE, FCD) through state-conditioned execution: SkillAny makes the skill invocation decision state-aware at each step, paralleling H-Search's stateful harness-grounded supervision. Where H-Search uses structured state as a training signal, SkillAny uses live state as a retrieval key at inference. Both are responses to the same gap: LLM agents operating in dynamic environments need state-conditioned, not task-conditioned, control.

## My Thoughts

<!-- Add your own notes here -->
