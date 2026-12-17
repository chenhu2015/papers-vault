---
title: "SkillSpec: Intent-Masked Specification Reasoning for Agent Skill Correctness"
authors: ["Yizhuo Zhang", "Bo Kang", "Yi Yang", "Zhiyu Duan", "Zhouteng Ye", "Shunkun Yang"]
date: 2026-12-17
arxiv_id: "2609.06052v1"
url: "http://arxiv.org/abs/2609.06052v1"
score: 0.84
topics: [tool use, agentic, LLM agent]
status: unread
---

# SkillSpec: Intent-Masked Specification Reasoning for Agent Skill Correctness

## Summary

SkillSpec formulates agent skill correctness as a specification reasoning problem using a Hoare-style framework, transforming heterogeneous skill repositories into unified graph representations that align descriptions, instructions, and code artifacts. For each node it derives an ExpectSpec from declared intent and FactSpecs from encoded behavior, using an intent mask to balance context access against unsupported inference; sandbox validation confirms candidate defects. Applied to 515 real-world skills, it identified 763 manually confirmed defects at 61.2% precision, with failures concentrated at declared-intent/implementation boundaries.

## Key Contributions

- Hoare-style ExpectSpec/FactSpec decomposition: ExpectSpec encodes what the declared intent implies a skill should do; FactSpecs encode what the encoded behavior actually does under partial intent disclosure
- Intent mask with four context views (holistic, lineage, neighborhood, local) regulates how much surrounding context each node can access, trading off context-induced bias against inference unsupported by evidence
- Unified graph representation aligning free-form instructions, descriptions, and code artifacts across heterogeneous skill repositories
- Sandbox validation step confirms flagged defects automatically; most defects arise at declared-intent/implementation boundaries rather than pure code bugs

## Relevance

Extends the online skill lifecycle engineering framework built up in Dec 13–16 (SkillOps handles structural debt, Skill Drift handles external environment drift, SkillSpec adds formal specification verification of semantic correctness). Together they cover the full quality-assurance surface: SkillSpec is specifically motivated by the Dec 16 SkillOps finding that Skill Contracts define what skills should do — SkillSpec operationalises verification that declared contracts match actual encoded behavior.

## My Thoughts

<!-- Add your own notes here -->
