---
title: "When Valid Tool Calls Change Meaning: Formation-Consistent Dispatch for LLM Agents"
authors: ["Geonwoo Kim", "Brent ByungHoon Kang"]
date: 2026-09-28
arxiv_id: "2609.35088v1"
url: "http://arxiv.org/abs/2609.35088v1"
score: 0.82
topics: [agentic, tool use, LLM agent]
status: unread
---

# When Valid Tool Calls Change Meaning: Formation-Consistent Dispatch for LLM Agents

## Summary

This paper formalises schema-epoch drift: a syntactically valid tool call formed from one descriptor can silently acquire a different security effect when the host-side implementation changes across rollout, reconnect, or delayed approval. Formation-Consistent Dispatch (FCD) addresses this by binding each call's security contract to the descriptor version at formation time, applying a verifier that checks the call's effects against that provenance-bound contract, and enforcing a final-hop fence to preserve the decision to execution. Across 32 official releases and 4 provider profiles, FCD blocked all calls whose omission became public while completing all three whose effects remained private.

## Key Contributions

- Formalises schema-epoch drift: same schema-valid call, different security effect across descriptor-implementation version mismatch
- Formation-Consistent Dispatch: provenance-bound contracts linking call authority to descriptor epoch at formation time
- Atomic admission + final-hop fence: decision made at formation is preserved through all hops to actual execution
- Empirically reproduced schema-epoch drift on 32 official provider releases; 4 profiles, 29/32 require no release-specific change

## Relevance

FCD extends the agentic harness enforcement cluster, specifically addressing the version-drift axis of tool call mutation — complementary to IntAct's measurement of hop-by-hop physical mutation. Where IntAct showed that 12% of Bash calls are mutated in transit by harness hops, FCD shows that even un-mutated calls can silently shift security effect when the host-side implementation evolves. Together they cover two orthogonal sources of intent-execution mismatch in deployed agents.

## My Thoughts

<!-- Add your own notes here -->
