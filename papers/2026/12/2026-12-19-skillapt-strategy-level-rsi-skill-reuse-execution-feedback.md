---
title: "Towards Strategy-Level RSI for Skill-Augmented Agents: Learning When to Reuse Skills from Execution Feedback"
authors: ["Shuang Guo", "Xiaobo Sui", "Fei Jiang", "Ruixin Li", "Manxiang Li", "Rong Li", "Ziyang Ou"]
date: 2026-12-19
arxiv_id: "2609.26863"
url: "https://arxiv.org/abs/2609.26863"
score: 0.80
topics: [agentic RL, tool use, LLM agent, agentic]
status: unread
---

# Towards Strategy-Level RSI for Skill-Augmented Agents: Learning When to Reuse Skills from Execution Feedback

## Summary

SkillApt uses paired WITH/WITHOUT-skill execution evidence on identical task states to estimate the conditional marginal utility of a skill, choosing LOAD or ABSTAIN without modifying the base model, agent architecture, or skill contents. As paired evidence accumulates, task success rises from 81.9% to 91.3% while activating skills on only 26.3% of states vs. 98.8% for a zero-shot controller, demonstrating that semantic relevance does not imply applicability. This extends the skill lifecycle with an evidence-based deployment policy layer operating at the strategy level.

## Key Contributions

- Strategy-level RSI framing: improvement happens by changing the skill deployment policy, not the base model or skill contents
- Paired WITH/WITHOUT execution evidence on the same task state as persistent evidence for marginal utility estimation, distinguishing applicability from relevance
- Cold-start (81.9%) to warm (91.3%) improvement as evidence accumulates; skills activated on 26.3% vs 98.8% zero-shot — high selectivity
- Ablation showing history recording only WITH successes causes near-always loading; paired evidence is essential for selectivity

## Relevance

Extends the skill lifecycle stack with a deployment-time applicability layer. The existing stack (induction via B-Skill/Skill-α/WER → selection via SkillAny → construction via From Interaction Traces → maintenance via SkillOps → drift detection via Skill Drift → correctness verification via SkillSpec) lacked a mechanism for state-conditional loading. SkillApt fills that gap: it uses execution feedback at the deployment layer, paralleling the use of execution feedback at the training layer in PACE and WER.

## My Thoughts

<!-- Add your own notes here -->
