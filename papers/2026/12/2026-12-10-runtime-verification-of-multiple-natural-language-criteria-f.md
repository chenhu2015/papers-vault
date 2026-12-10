---
title: "Runtime Verification of Multiple Natural Language Criteria for Agent Governance"
authors: ["Silviu Pitis", "Parand A. Alamdari", "Jessica Tang", "Toryn Q. Klassen", "Sheila A. McIlraith"]
date: 2026-11-17
arxiv_id: "2611.23074v1"
url: "http://arxiv.org/abs/2611.23074v1"
score: 0.80
topics: [agentic, LLM agent, tool use]
status: unread
---

# Runtime Verification of Multiple Natural Language Criteria for Agent Governance

## Summary

VFM is a 4B tree-attention model pretrained on CriteriaBank (394K context-target-criterion-verdict tuples) that evaluates N natural language governance criteria in parallel against an agent trace, returning independent ternary per-criterion verdicts. It outperforms GPT-5.4 on a synthetic governance benchmark and DynaGuard-4B on trace-level failure detection, evaluating 1,000 criteria against a 4K-token context in under 2 seconds at <11 GB VRAM. CriteriaBank pretraining improves cross-domain transfer especially in the low-data regime, making VFM a practical runtime verifier for multi-criterion agent governance.

## Key Contributions

- Tree-attention architecture encodes shared context and target text once; scores N criteria in parallel with independent ternary per-criterion verdicts (satisfied / violated / inapplicable)
- CriteriaBank: 394K (context, target, criterion, verdict) tuples spanning 321K+ distinct criterion strings; pretrained to improve cross-domain transfer
- VFM-4B outperforms GPT-5.4 on synthetic governance benchmark; outperforms DynaGuard-4B on DynaBench trace-level failure detection
- 1,000 criteria against 4K-token context evaluated in <2s at <11 GB VRAM on a single H100

## Relevance

VFM anchors the agentic oversight/monitoring cluster with a scalable parallel verifier. Prior entries (SilentGuard, DriftGuard, etc.) focused on specific failure types; VFM generalises to arbitrary natural-language criteria, making it composable with any governance specification and potentially applicable as a dense reward signal for multi-criterion GRPO training (complementing DeepRubric's evidence-tree rubric construction).

## My Thoughts

<!-- Add your own notes here -->
