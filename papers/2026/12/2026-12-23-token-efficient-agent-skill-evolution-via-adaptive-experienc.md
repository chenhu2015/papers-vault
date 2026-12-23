---
title: "Token-Efficient Agent Skill Evolution via Adaptive Experience Selection and Empirical Convergence"
authors: ["Wenzhe Zhang", "Jiaxin Qi", "Jiaying Li", "Baisheng Lai", "Jianqiang Huang"]
date: 2026-12-23
arxiv_id: "2612.20695"
url: "https://arxiv.org/abs/2612.20695"
score: 0.85
topics: [agentic RL, LLM agent, tool use]
status: unread
---

# Token-Efficient Agent Skill Evolution via Adaptive Experience Selection and Empirical Convergence

## Summary

Skill-SEC is a token-efficient closed-loop framework for agent skill evolution that eliminates two sources of redundancy in existing optimizers: untargeted repeated rollouts and continual revision/validation. It uses the current skill and repair history to predict uncovered failure modes before execution, prioritizes tasks that test them, and terminates once fresh-task outcomes under an unchanged skill reach empirical stability. Across four benchmarks and five foundation models it matches strong iterative optimizers at 35.7× fewer tokens than SkillOpt and 20.7× fewer than SkillOpt-Lite.

## Key Contributions

- Pre-execution failure-mode inference: uses current skill + repair history to predict uncovered failure modes and prioritise covering tasks before running rollouts
- Evidence-gated edit acceptance: accepts skill edits only when execution evidence supports cross-task transferability of the repair
- Empirical convergence criterion: terminates when fresh-task outcomes under an unchanged skill reach stability, eliminating recurrent validation loops
- 35.7× / 20.7× token reduction vs. SkillOpt / SkillOpt-Lite at matched performance across 4 benchmarks and 5 models

## Relevance

Directly follows the VALVE/SkillSpec/Cortex cluster from the Dec 22 digest on quality-gated/measurement-gated skill lifecycle management. Skill-SEC attacks the token efficiency angle of skill evolution — complementing VALVE's convergence guarantees and SkillSpec's consensus gating with a practical criterion for when to stop evolving.

## My Thoughts

<!-- Add your own notes here -->
