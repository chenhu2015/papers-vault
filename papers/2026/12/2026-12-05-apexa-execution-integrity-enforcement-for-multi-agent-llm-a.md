---
title: "APEXA: Execution-Integrity Enforcement for Multi-Agent LLM Automation of Synchrotron Data Reduction"
authors: ["Pawan K. Tripathi", "Hemant Sharma", "Andrew Chuang", "Mathew J. Cherukara"]
date: 2026-09-21
arxiv_id: "2609.24165"
url: "https://arxiv.org/abs/2609.24165"
score: 0.78
topics: [tool use, agentic, LLM agent]
status: unread
---

# APEXA: Execution-Integrity Enforcement for Multi-Agent LLM Automation of Synchrotron Data Reduction

## Summary

APEXA couples a 61-tool multi-agent workflow with a deterministic execution-integrity guard that prevents reporting results for tool calls that did not execute; across 50 adversarial scenarios it produces 0/200 motor safety violations versus 15/200 for a prompt-only baseline. The core finding — deterministic validation of execution beats model-side assurances — directly extends the harness enforcement principle established by SilentGuard and "When Tools Fail, Agents Fabricate."

## Key Contributions

- Deterministic execution-integrity guard: a tool call that did not execute cannot report results (enforced structurally, not by prompting)
- APEXA-Bench: 58 facility tasks across scientific correctness and physical consequence dimensions
- Motor safety enforcement: 0/200 violations in adversarial testing vs 15/200 for prompt-only baseline
- Principle confirmed in a high-stakes domain (synchrotron beamlines, terabyte-scale data, irreversible hardware control)

## Relevance

Third entry in the Dec 4 harness enforcement cluster (SilentGuard + "When Tools Fail, Agents Fabricate"). All three converge on the same design law: enforcement must be structural/deterministic at the harness layer — model-side warnings and prompt-based guardrails produce residual violations. APEXA adds evidence from a physical-consequence domain (scientific hardware), making the principle harder to dismiss as a software-environment artifact.

## My Thoughts

<!-- Add your own notes here -->
