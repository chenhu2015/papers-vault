---
title: "Sibyl-AutoResearch: Autonomous Research Needs Self-Evolving Trial-and-Error Harnesses, Not Paper Generators"
authors: ["Sibyl Research Team"]
date: 2026-05-22
arxiv_id: "2605.22343"
url: "https://arxiv.org/abs/2605.22343"
score: 0.80
topics: [agentic RL, LLM agent, agentic, tool use]
status: unread
---

# Sibyl-AutoResearch: Autonomous Research Needs Self-Evolving Trial-and-Error Harnesses, Not Paper Generators

## Summary

Sibyl-AutoResearch frames the missing capability in autonomous research agents as the failure to convert trial experience into systematic harness updates, introducing two auditable conversion units: trial-to-behavior conversion (links trial signals to later research actions) and trial-to-harness-behavior conversion (links recurring process failures to system updates). The SIBYL implementation tracks 8 high-confidence conversion events (median 1-iteration latency) and a recovered-failure registry showing five naturally occurring failure classes blocked or routed to repair. The trial-to-harness-behavior unit maps directly onto Ecdysis's cross-task failure aggregation insight: recurring failures are stronger evidence for systematic harness deficiencies than isolated ones.

## Key Contributions

- **Trial-to-behavior conversion**: auditable unit that links pilot/trial signals to downstream research actions (planning, validation, claim scope); prevents weak evidence from becoming broad prose claims
- **Trial-to-harness-behavior conversion**: auditable unit that routes recurring process failures (duplicates, stale numbers, unsupported statistics) to system-level harness updates; five failure classes tracked
- **Recovered-failure registry**: concrete evidence that SIBYL blocked/downgraded/repaired failure classes that current systems silently absorb — 8 high-confidence conversion events, median 1 iteration latency
- **Distinction from paper generators**: the central argument is that executable workflows don't produce research judgment — the harness must have its own self-repair loop

## Relevance

This follows the Ecdysis cross-task failure aggregation thread from Dec 23: Ecdysis aggregates failures across distinct SE tasks to identify systematic harness weaknesses. Sibyl-AutoResearch makes the same point in the autonomous research domain — but goes further by formalizing the conversion from failure observation to harness update as an auditable unit with measurable latency, which is a useful framework for how Ecdysis's cross-task clusters could be operationalized.

## My Thoughts

<!-- Add your own notes here -->
