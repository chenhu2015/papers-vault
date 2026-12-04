---
title: "Invariant-Aware Harness Enforcement to Protect LLM Agents from Silent API Failures"
authors: ["Sajib Acharjee Dip", "Brian Ouyang", "Lala Motlhabi"]
date: 2026-12-04
arxiv_id: "2611.20595v1"
url: "http://arxiv.org/abs/2611.20595v1"
score: 0.86
topics: [agentic, tool use, LLM agent]
status: unread
---

# Invariant-Aware Harness Enforcement to Protect LLM Agents from Silent API Failures

## Summary

Presents SilentGuard, which moves silent API failure detection from the LLM to the execution harness by testing each tool result against invariants any correct API must satisfy and withholding values that violate them. Found silent failures in 11 of 15 public research APIs; SilentGuard cuts wrong answers from 74.0% to 1.7% across 7 open models, while model-side warnings alone leave 70.1% wrong—enforcement at the harness layer, not LLM prompting, is the decisive mechanism.

## Key Contributions

- SilentGuard: harness-level invariant testing that withholds violating values rather than issuing warnings
- Survey of 15 public research APIs: silent failures in 11, with counts inflated up to 691×
- Enforcement vs. warning gap: warnings leave 70.1% wrong, enforcement cuts to 1.7%
- Partial generalization to new fault types: harness alone cuts wrong answers from 61.1% to 24.5%

## Relevance

Pairs with "When Tools Fail, Agents Fabricate" (today) as the complement: that paper shows fabrication is caused by silent ingestion at first contact; this paper shows the fix must be at the harness, not in the model. Together they form a coherent design principle: detection and enforcement must happen in the execution infrastructure, not in LLM prompting. Directly relevant to the agentic oversight/monitoring thread.

## My Thoughts

<!-- Add your own notes here -->
