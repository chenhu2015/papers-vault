---
title: "Skill Drift Is Contract Violation: Proactive Maintenance for LLM Agent Skill Libraries"
authors: ["Linfeng Fan", "Yuan Tian", "Ziwei Li", "Zhiwu Lu"]
date: 2026-05-09
arxiv_id: "2605.10990"
url: "https://arxiv.org/abs/2605.10990"
score: 0.74
topics: [LLM agent, agentic, tool use]
status: unread
---

# Skill Drift Is Contract Violation: Proactive Maintenance for LLM Agent Skill Libraries

## Summary

This work formulates skill drift as contract violation: skills silently decay as external services, packages, and APIs evolve, but existing monitors observe values rather than the semantic role those values play in a skill. The proposed approach extracts executable environment contracts from skill documents and validates only role-bearing assumptions against known or live conditions, achieving 0% false positives on 599 no-drift cases and 86% conservative precision on live-drift discovery over 49 real skills. Violated contracts localise repair targets, improving one-round repair success from 10% to 78%.

## Key Contributions

- Skill drift as contract violation: role-bearing assumptions (not raw values) are the unit of monitoring
- Contract extraction: automatic extraction of executable environment contracts from natural-language skill documents
- Precision-first maintenance signal: 0% false positives on 599 no-drift and hard-negative cases (Wilson 95% CI [0, 0.6%])
- Repair localisation: violated contracts identify the specific assumption that failed, lifting one-round repair success from 10% to 78%
- SkillDriftBench: 880-pair benchmark for skill degradation research

## Relevance

Skill Drift Is Contract Violation addresses *external environment drift* (APIs, packages, services change), while SkillOps (also Dec 16) addresses *internal structural debt* (accumulation, reuse, patching). Together they cover the two primary failure modes of skill library degradation over time. Both papers situate skill maintenance as a first-class engineering concern separate from task-time failure — complementing the construction (From Interaction Traces, Dec 15) and selection (SkillAny, Dec 14) legs of the online skill loop.

## My Thoughts

<!-- Add your own notes here -->
