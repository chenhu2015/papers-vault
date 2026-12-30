---
title: "SkillGLoW: Procedural-Family Skill Consolidation for Self-Improving Agents on Long-Horizon Task Streams"
authors: ["Ao Yan", "Xin Zhang", "Jiawei Du", "Joey Tianyi Zhou"]
date: 2026-09-02
arxiv_id: "2609.02217v1"
url: "http://arxiv.org/abs/2609.02217v1"
score: 0.82
topics: [agentic RL, LLM agent, tool use, RL training]
status: unread
---

# SkillGLoW: Procedural-Family Skill Consolidation for Self-Improving Agents on Long-Horizon Task Streams

## Summary

SkillGLoW identifies the missing unit of reuse as the solving procedure shared by a cluster of related tasks: local skills written per-task are aggregated into procedural families and compressed into de-instantiated global priors, while instance detail is regenerated rather than stored. A commit gate admits a prior only when real execution confirms it doesn't degrade the library. Across math reasoning, terminal automation, software repair, and embodied control, SkillGLoW gains 17.2pp (hard) over no-skill baseline, with a library 3.6× more compact than per-task pools.

## Key Contributions

- Procedural families: clusters of related tasks share de-instantiated global priors instead of per-task skill entries
- Commit gate: a prior only enters the library when execution confirms it doesn't hurt deployed performance
- 17.2pp improvement (hard) over no-skill baseline across 4 diverse benchmarks with 3 models
- Library 3.6× more compact than per-task pools; priors lift unseen ALFWorld from 73.9% to 83.9%

## Relevance

Directly extends the Skill-π thread (Dec 28) on reusable skill libraries for self-improving agents. Skill-π co-evolves a skill library with the policy using stage-specific credit assignment; SkillGLoW tackles the complementary problem of library organization — preventing the pool from inflating with instance-specific entries that don't generalize. Together they address the full lifecycle of skill-based self-improvement: acquisition (Skill-π) and consolidation (SkillGLoW).

## My Thoughts

<!-- Add your own notes here -->
