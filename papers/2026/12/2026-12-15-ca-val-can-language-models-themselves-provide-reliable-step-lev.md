---
title: "CA-VAL: Can Language Models Themselves Provide Reliable Step-Level Credit Assignment Signals?"
authors: ["Yingguo Gao", "Zhitong Dong", "Jicai Pan", "Jingting Ding", "Jinjie Gu"]
date: 2026-12-15
arxiv_id: "2612.23691"
url: "https://arxiv.org/abs/2612.23691"
score: 0.87
topics: [RLVR, GRPO, reward model, agentic RL, RLAIF]
status: unread
---

# CA-VAL: Can Language Models Themselves Provide Reliable Step-Level Credit Assignment Signals?

## Summary

CA-VAL benchmarks whether self-derived credit signals (token entropy, on-policy self-distillation, answer-belief probes) can reliably perform step-level credit assignment in RLVR for LLM reasoning. Across ~3,000 candidate steps from ~200 math problems, the best signal achieves only 0.246 within-prefix correlation with Monte Carlo advantage estimates and ≤54.5% balanced accuracy at predicting advantage direction. The findings suggest that the empirical gains of SPIRO/ANTE-style internal-signal methods may stem from mechanisms other than accurate credit assignment, critically interrogating the emerging paradigm of using LLM internals as reward proxies.

## Key Contributions

- CA-VAL benchmark: ~3,000 candidate steps from ~200 math problems for evaluating step-level credit signal quality
- Evaluates three families of self-derived signals: token entropy, on-policy self-distillation (OPSD), and answer-belief probes
- Best signal achieves only 0.246 within-prefix correlation with Monte Carlo oracle advantage; ≤54.5% balanced accuracy at predicting advantage direction
- Specialized credit signals do no better than plain likelihood at catching erroneous reasoning steps

## Relevance

Directly interrogates the paradigm identified in the Dec 30 digest as the dominant trend: SPIRO (activation probes as rewards), ANTE (pre-action beliefs as per-step credit), and OPSD (self-derived signals) all rely on internal LLM signals as reliable credit proxies. CA-VAL is the first rigorous benchmark showing these signals may not actually do what they claim — the empirical gains are real, but their source is unclear.

## My Thoughts

<!-- Add your own notes here -->
