---
title: "SkillOps: Managing LLM Agent Skill Libraries as Self-Maintaining Software Ecosystems"
authors: ["Xinyuan Song", "Hongji Pu", "Liang Zhao"]
date: 2026-05-13
arxiv_id: "2605.13716"
url: "https://arxiv.org/abs/2605.13716"
score: 0.79
topics: [LLM agent, agentic, tool use]
status: unread
---

# SkillOps: Managing LLM Agent Skill Libraries as Self-Maintaining Software Ecosystems

## Summary

SkillOps frames LLM agent skill library maintenance as software engineering: each skill is a typed Skill Contract (Preconditions, Outputs, Assumptions, Validations, Failure modes) organised in a Hierarchical Skill Ecosystem Graph and diagnosed across utility, compatibility, risk, and validation dimensions. Maintenance runs as a near-zero-token plug-in layer before task-time retrieval, compatible with any retrieval or planning agent. On ALFWorld, SkillOps achieves 79.5% task success (8.8pp over the strongest baseline) with no additional task-time LLM calls.

## Key Contributions

- Skill Contract formalism: typed (P, O, A, V, F) tuple for library-level health representation
- Hierarchical Skill Ecosystem Graph: organises dependency and composition relationships across skills
- Four-dimension maintenance diagnostics: utility, compatibility, risk, and validation
- Plug-in architecture: method-agnostic, sits before existing retrieval/planning agents without changing their code
- Near-zero token overhead: current rule-based maintenance uses essentially no library-time LLM calls

## Relevance

SkillOps addresses the third leg of the skill-based agent loop: SkillAny (Dec 14) covers inference-time state-conditioned *selection*; From Interaction Traces (Dec 15) covers *construction and versioning* of the skill library; SkillOps covers *maintenance and health* of the library as a software ecosystem. The "skill technical debt" framing is new — it treats structural defects that emerge across the full library lifecycle (accumulation, reuse, patching, dependency changes) as a first-class engineering problem rather than a task-time failure to be patched reactively.

## My Thoughts

<!-- Add your own notes here -->
