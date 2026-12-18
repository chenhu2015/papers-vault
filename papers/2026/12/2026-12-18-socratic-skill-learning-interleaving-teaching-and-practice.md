---
title: "Socratic Skill Learning: Interleaving Teaching and Practice for Transferable Agent Skills"
authors: ["Letian Zhu", "Han Li", "Yifan Yao", "Xinping Lei", "Xinyu Che", "Jiahao Wang", "Dianyi Wang", "Yucheng Fu", "Jiakai Wang", "Zhiqi Bai", "Wenbo Su", "Jiaheng Liu"]
date: 2026-12-18
arxiv_id: "2610.17860"
url: "http://arxiv.org/abs/2610.17860v1"
score: 0.80
topics: [agentic RL, tool use, LLM agent, reinforcement learning]
status: unread
---

# Socratic Skill Learning: Interleaving Teaching and Practice for Transferable Agent Skills

## Summary

Socratic Skill Learning (SSL) constructs transferable agent skills by interleaving Educator teaching with Student practice, keeping the Student as the sole environment operator and skill author who questions, tests, and refines advice through iterative interaction. SSL is evaluated on SkillTransferBench (35 task families, 408 cases, held-out evaluation in fresh solver sessions), achieving 0.801 utility vs. 0.723 without skills, outperforming both trajectory distillation (0.761) and contrastive distillation (0.751). Issue-Guided SSL extends this with token-efficient review by tracking unresolved questions across revisions, achieving 0.805 utility at 61.7% fewer Educator tokens and 16.9% fewer total acquisition tokens than Fixed-Window SSL.

## Key Contributions

- Socratic interaction protocol: Educator guides but Student practises and authors — prevents passive reception of teacher-authored skills that fail to encode conditions of use
- SkillTransferBench: 35 task families, 408 cases with public variation specs and held-out evaluation in fresh sessions; a reusable benchmark for measuring skill reuse beyond the acquisition task
- Issue-Guided SSL: tracks unresolved questions across skill revisions to focus Educator review, cutting token cost 61.7% with equal or better utility vs. fixed-window review
- Process analysis linking interleaved guidance causally to Student writing and package revision behaviour

## Relevance

SSL addresses the same gap as XRepoSkill (also found in today's search) but from the acquisition side rather than the extraction side: XRepoSkill uses contrastive trajectory analysis to verify which behaviours actually caused success, while SSL uses interactive teaching to ensure the Student tests and encodes conditions-of-use during acquisition. Together they bracket the transferability problem: acquisition quality (SSL) and cross-domain verification (XRepoSkill). Within the existing skill lifecycle stack (B-Skill induction → SkillAny selection → SkillOps maintenance → Skill Drift drift detection → SkillSpec correctness), SSL provides a higher-quality induction path for tasks where an Educator model is available.

## My Thoughts

<!-- Add your own notes here -->
