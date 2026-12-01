---
title: "SIRCA: Root Cause Attribution in LLM Agent Trajectories via Static Interventions"
authors: ["Kun Jiang", "Han Lin", "Xingyu Liao", "Guang Yang", "Mengjie Zhang", "Sijie Wu", "Kai Zhang", "Xingyu Yan", "Bowen Liu", "Jiantao Ye", "Qitao Song", "Xubin Li", "Xin Chen"]
date: 2026-12-01
arxiv_id: "2611.38588v1"
url: "http://arxiv.org/abs/2611.38588v1"
score: 0.78
topics: [agentic RL, LLM agent, tool use]
status: unread
---

# SIRCA: Root Cause Attribution in LLM Agent Trajectories via Static Interventions

## Summary

SIRCA uses negative user feedback as an attribution anchor to localize root causes in LLM agent trajectories without replaying execution; it constructs an attribution graph that models error origins and their propagation, then determines root causes via LLM evaluation of static intervention repair proposals. For trajectories without user feedback, SIRCA builds alternative anchors from task failure information. On Who&When, SIRCA achieves relative improvements of 36.59% (AG) and 13.51% (HC) over the strongest baseline.

## Key Contributions

- Static interventions: root cause localization without replaying agent execution (cheaper than counterfactual rollout methods)
- User feedback as attribution anchor: leverages negative feedback to seed the attribution graph
- Attribution graph models both error origins and propagation processes — causal structure vs. symptom identification
- Fallback anchor construction from task failure info when user feedback is unavailable

## Relevance

Extends the failure attribution thread (ReCast, CO-GRAFT, DeFA) with a user-feedback-anchored static-intervention approach. SIRCA's key advantage over ReCast (contrastive step representations) is avoiding execution replay — it reasons over the trajectory statically using an attribution graph. Combined with the 'knows-but-won't-say gap' finding from the Mechanistic Study paper, the picture is: models encode attribution info, static analysis can surface it, and user feedback provides strong anchoring signal.

## My Thoughts

<!-- Add your own notes here -->
