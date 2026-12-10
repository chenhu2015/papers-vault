---
title: "Do Tool Calls Execute as Intended? Measuring and Repairing Intent-Execution Correspondence in LLM Agents"
authors: ["Boyang Yang", "Zhenhao Li", "Ziyao Yang", "Kanghui Jia", "Xin Yin", "Mingmou Liu", "Haoye Tian"]
date: 2026-10-03
arxiv_id: "2610.04375v1"
url: "http://arxiv.org/abs/2610.04375v1"
score: 0.78
topics: [agentic, tool use, LLM agent]
status: unread
---

# Do Tool Calls Execute as Intended? Measuring and Repairing Intent-Execution Correspondence in LLM Agents

## Summary

The paper introduces intent-execution correspondence (IEC) — whether a tool call's executed action matches what the emitted call denotes — and measures it across 47,828 shell calls in production sessions, finding that 12.0% of calls carrying code, escape sequences, or long text are mutated by some execution hop without any reported error. IntAct repairs IEC by delivering the call in a form the first mutating hop cannot alter, recovering 79.2% of changed-call failures and revealing that trajectory-based attribution incorrectly blamed the LLM for 95.1% of path-caused failures. The work motivates hop-by-hop harness testing as a first-class discipline for LLM agent tool use.

## Key Contributions

- Formal IEC definition: executed action matches emitted call under tool contract; protocol observes each hop's received form without executing
- Measurement: 12.0% of calls carrying code/escapes/long text are mutated; 80.7% of backslash-changed calls run incorrect action silently; all 10 measured harnesses change at least one call
- IEC-Bench: production-grounded benchmark of changes observed in 4 widely-used harnesses with chains of dependent calls
- IntAct deployed commercially: delivers call in mutation-resistant form or refuses; recovers 79.2% of changed-call failures; path raises token cost/task 2.4–12.3×

## Relevance

IntAct contributes the first systematic measurement of harness-introduced call mutation as a failure source distinct from LLM mistakes, directly motivating the agentic harness enforcement cluster. The finding that trajectory-based attribution misassigns 95.1% of path-caused failures to the LLM is a direct complement to AgentBlackBox (Dec 9) and Forth-and-Back (today): all three expose different gaps between observed failure signals and true causal responsibility — but IntAct's gap is in the execution infrastructure rather than the reasoning layer.

## My Thoughts

<!-- Add your own notes here -->
