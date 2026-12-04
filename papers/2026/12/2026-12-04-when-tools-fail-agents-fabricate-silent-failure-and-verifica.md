---
title: "When Tools Fail, Agents Fabricate: Silent Failure and Verification-First Oversight in Tool-Using LLM Agents"
authors: ["Gün Kaynar", "Boshen Yan", "Carl Kingsford"]
date: 2026-12-04
arxiv_id: "2611.28341v1"
url: "http://arxiv.org/abs/2611.28341v1"
score: 0.90
topics: [agentic, tool use, LLM agent]
status: unread
---

# When Tools Fail, Agents Fabricate: Silent Failure and Verification-First Oversight in Tool-Using LLM Agents

## Summary

Introduces RetryRealistic, a sandboxed testbed for fault injection showing that 6–26% of tool-use agent runs end in confident fabrications ('silent ingestion'—agents accept faulted partial data as valid without retrying). A verification-first Monitor grounding checks in structured tool outputs raises correct recovery from 45.6% to 56.3% and cuts fabrication from 17.3% to 10.8%; enforcement, not warnings, is the key mechanism.

## Key Contributions

- RetryRealistic testbed: real OS filesystem, SQLite, local HTTP server, 8 tools, 9 fault types with controlled persistence, 30 multi-step tasks
- Silent ingestion taxonomy: faults returning partial data drive fabrication (up to 38%), hard denials drive honest failure — fault type governs recovery, not model
- Verification-first Monitor: grounds checks in structured tool outputs and issues corrective directives rather than hard blocks
- Chain-of-thought deliberation guards against silent ingestion (+8.3pp fabrication when CoT removed)

## Relevance

Directly answers the Dec 3 "silent failure detection" open gap — characterizes silent ingestion as the mechanism, not just the phenomenon, and shows enforcement at the harness layer is what matters. Complements REFLECT's diagnose-verify-refine loop (which starts after failure is detected) by showing detection must happen at first contact before the agent builds on faulted data.

## My Thoughts

<!-- Add your own notes here -->
