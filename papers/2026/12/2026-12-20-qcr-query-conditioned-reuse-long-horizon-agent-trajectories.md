---
title: "Beyond Retrieval: Query-Conditioned Reuse of Long-Horizon Agent Trajectories"
authors: ["Yifei Li", "Heng Wang", "Lingling Zhang", "Muye Huang", "Xinyu Zhang", "Jiashuai Liu", "Hang Yan", "Rongman Xu"]
date: 2026-08-13
arxiv_id: "2608.12847v1"
url: "http://arxiv.org/abs/2608.12847v1"
score: 0.82
topics: [agentic, tool use, LLM agent, agentic RL]
status: unread
---

# Beyond Retrieval: Query-Conditioned Reuse of Long-Horizon Agent Trajectories

## Summary

QCR formalises the retrieval-vs-reuse distinction for long-horizon agent trajectories, introducing query-conditioned reuse notes encoding reusable procedures, source-to-target bindings, applicability conditions, and verification requirements. Across 2,391 targets in WebArena, WorkArena, and AppWorld, QCR reaches 62.3% success—10.7 points above full trajectory injection—using 48.9% fewer online tokens, with gains degrading gracefully as source-target binding shifts grow.

## Key Contributions

- Formal separation of retrieval quality from post-retrieval reuse quality as distinct bottlenecks for trajectory memory
- Query-conditioned reuse (QCR) note format: procedure + binding recovery + applicability conditions + verification requirements
- 62.3% average success across WebArena/WorkArena/AppWorld (10.7pp above full trajectory; 48.9% fewer tokens)
- Summary reranker selects reusable memory for 94.8% of targets; end-task within 1.8pp of oracle selector

## Relevance

Advances the user's interest in agentic RL and tool use by resolving the applicability-vs-retrieval distinction at the trajectory level — complementary to SkillApt (Dec 19) and MSFC (Dec 20), which address the same gap at skill and function-call levels respectively.

## My Thoughts

<!-- Add your own notes here -->
