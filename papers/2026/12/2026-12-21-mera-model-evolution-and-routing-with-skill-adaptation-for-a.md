---
title: "MERA: Model Evolution and Routing with Skill Adaptation for Agentic Systems at Scale"
authors: ["Yuhang Yao", "Zeyu Wang", "Wanyi Chen", "Tongyun Yang", "Yuhang Han", "Jie Xiao", "Chengke Bao", "Tianyi Zhao", "Lynn Ai", "Eric Yang", "Tianyu Shi"]
date: 2026-12-21
arxiv_id: "2608.10333"
url: "https://arxiv.org/abs/2608.10333"
score: 0.76
topics: [GRPO, agentic RL, RL training, tool use, LLM agent]
status: unread
---

# MERA: Model Evolution and Routing with Skill Adaptation for Agentic Systems at Scale

## Summary

MERA improves a small student model in an agentic routing system through multi-cycle adaptation: failed student invocations trigger execution-verified teacher demonstrations, recurring procedures are distilled into an iteratively updated SkillBook, and a LoRA adapter is fine-tuned via supervised learning and optional GRPO. A cost-calibrated router with verifier-backed fallback deploys the improved student; a candidate adapter, SkillBook, or router is admitted only when joint replay preserves task quality. Four-cycle adaptation raises Qwen2.5-Coder-1.5B from 28.7% to 49.7% on HumanEval+MBPP while retaining 88.3% pass at 60.8% of always-teacher cost on TAU-2.

## Key Contributions

- Multi-cycle adaptation loop: failure replay → execution-verified teacher demonstrations → SkillBook distillation → LoRA SL + optional GRPO
- Quality gate: a candidate adapter, SkillBook, or router is admitted only when joint replay preserves task quality — prevents negative adaptation
- Verifier-backed fallback routing: cost-calibrated router with teacher fallback allows safe deployment of an imperfect student
- 28.7% → 49.7% (HumanEval+MBPP); 88.3% pass at 60.8% always-teacher cost (TAU-2)

## Relevance

Extends the WER cluster (RL training of meta-level agent components): WER trains a Skill Optimizer outside a frozen executor via group-relative execution rewards; MERA adds multi-cycle adaptation of the executor itself via SkillBook distillation + optional GRPO, with a quality-gated admission mechanism that connects to SkillApt's applicability checking and SkillOps' maintenance model. The optional GRPO path makes this directly relevant to the GRPO training efficiency thread.

## My Thoughts

<!-- Add your own notes here -->
