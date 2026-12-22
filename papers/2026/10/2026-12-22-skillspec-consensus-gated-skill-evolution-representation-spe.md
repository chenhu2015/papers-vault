---
title: "SkillSpec: Consensus-Gated Agent Skill Evolution via Representation Specialization"
authors: ["Huancheng Chen", "Xiaodi Sun", "Zhaoqiong Huang", "Shenyang Huang", "Shreya Singhal", "Jingwen Lu"]
date: 2026-09-30
arxiv_id: "2610.00704"
url: "https://arxiv.org/abs/2610.00704"
score: 0.82
topics: [LLM agent, agentic, tool use]
status: unread
---

# SkillSpec: Consensus-Gated Agent Skill Evolution via Representation Specialization

## Summary

SkillSpec introduces a two-phase framework: a consensus-gated phase commits skill updates only when paired evaluations agree on sufficient overall improvement and non-negative aggregate paired gain in every repeated evaluation, and a specialization phase selects flat, graph, or hybrid skill representations based on signals from the full optimization trajectory including rejected candidates. Across six benchmarks and three target LLMs, SkillSpec improves average success by 6.89% over SkillOpt.

## Key Contributions

- Consensus-gated evolution: complementary editing intents generate complete candidate skills; commits only when paired evaluations reach consensus on sufficient improvement AND non-negative aggregate paired gain in every repeated evaluation
- Representation specialization: uses process and redundancy sensitivity signals derived from both accepted and rejected candidates over the full optimization trajectory to select flat, graph, or hybrid representation
- Separates the admission problem (what knowledge to retain) from the representation problem (how to structure it for inference)
- +6.89% over SkillOpt averaged across three target LLMs on six benchmarks

## Relevance

Directly addresses the MERA quality-gated skill admission follow-up query: SkillSpec's consensus gate is a stricter form of quality gating (requires repeated paired consensus, not just single-run improvement), and the representation specialization phase adds a structural dimension that MERA's SkillBook lacks. Closes a gap in the skill lifecycle stack between quality-gated admission (what to keep) and optimal retrieval/execution structure (how to store it).

## My Thoughts

<!-- Add your own notes here -->
