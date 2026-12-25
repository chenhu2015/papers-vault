---
title: "Learning Agentic Vision-Language Game Agents from Trajectory-Derived Supervision"
authors: ["Jiahao Wu", "Zhengcheng Wang", "Xianliang Wang", "Wei Qiu", "Wentao Zhou", "Zhe Ni", "Hanlin Yang", "Liwen Zhu", "Weiming Liu", "Shuai Li", "Haobo Fu"]
date: 2026-12-23
arxiv_id: "2612.38157"
url: "http://arxiv.org/abs/2612.38157v1"
score: 0.77
topics: [agentic RL, vision-language models, VLM, multimodal models]
status: unread
---

# Learning Agentic Vision-Language Game Agents from Trajectory-Derived Supervision

## Summary

This work proposes trajectory-to-process supervision for plan-act-verify VL game agents, organizing gameplay trajectories into plan-conditioned segments that train models to form plans, execute across multiple steps, and re-plan on success, failure, or invalidation. Unlike CoT-before-action training, the formulation explicitly supervises plan execution and closed-loop re-planning, consistently outperforming SFT, step-wise CoT, and open-loop plan-chunk baselines across Tetris, Sokoban, and MiniGrid on three VLM backbones.

## Key Contributions

- Trajectory-to-process supervision framework: reorganizes gameplay trajectories into plan-conditioned segments capturing plan formation, multi-step execution, and re-plan triggers
- Closed-loop plan-act-verify training signal without external process annotations — derived purely from trajectory structure
- Outperforms direct action SFT, step-wise plan-as-CoT, and open-loop plan-chunk baselines across three game environments
- Transfers across Qwen3-VL-8B, InternVL3-8B, and Gemma3-12B backbones

## Relevance

Extends the VLM + process supervision thread into interactive game environments, complementing the RESCUE/Skill-SEC agentic RL findings from earlier this week. The plan-act-verify loop formalization is directly relevant to the agentic RL + tool use interest, and the trajectory-derived supervision design avoids expensive annotation — a consistent theme in this week's papers.

## My Thoughts

<!-- Add your own notes here -->
