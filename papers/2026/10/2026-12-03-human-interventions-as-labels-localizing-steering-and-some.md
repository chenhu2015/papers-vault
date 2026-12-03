---
title: "Human Interventions as Labels: Localizing, Steering, and (Sometimes) Editing the Computations Behind LLM Agent Failures"
authors: ["Cesare Zavattari", "Alessandro Tommasi", "Giuseppe Prencipe"]
date: 2026-10-15
arxiv_id: "2610.21708v1"
url: "http://arxiv.org/abs/2610.21708v1"
score: 0.85
topics: [agentic, LLM agent, RLHF, agentic RL, reinforcement learning]
status: unread
---

# Human Interventions as Labels: Localizing, Steering, and (Sometimes) Editing the Computations Behind LLM Agent Failures

## Summary

Human interventions in LLM agent failures are treated as causal labels pointing at the specific internal computation that failed. A direction learned from intervention labels causally localizes the ask-vs-act decision (flips 72–100% of held-out over-asks at a definite residual-stream depth); in four of five eligible model families the agent demonstrably encodes the correct belief but doesn't act on it — a knows-but-won't-act gap analogous to the knows-but-won't-say gap from the Mechanistic Study. Steering gated on a probe readout removes most oversight burden while legitimate questions survive.

## Key Contributions

- Treats human oversight interventions as causal measurements of internal failure loci, not just behavioral labels
- Causally localizes the ask-vs-act decision to a specific residual-stream depth and direction (not just correlated — random directions flip at most one episode)
- Two mechanistic signatures: in 4/5 families, the LLM encodes the correct belief (probe-decodable, causally inert, orthogonal to decision) but over-asks anyway; in the fifth, over-asks track different world-representations
- LoRA confined to the causal band passes all criteria on one model; behavior cloning on identical data breaks retention — geometric rules don't generalize cleanly across families

## Relevance

Extends the agentic failure attribution thread (5 entries) in a mechanistic direction: rather than tracing which step caused failure, this paper traces which internal direction caused the failure, using human interventions as supervision signal. Strongly echoes the "knows-but-won't-say gap" finding from the Mechanistic Study of Automated Failure Attribution (Dec 1) — the same knows-but-won't-X pattern appears here in an action context rather than a verbal attribution context, suggesting this gap is a broader phenomenon across LLM agent behavior.

## My Thoughts

<!-- Add your own notes here -->
