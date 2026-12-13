---
title: "Execution-First Synthetic Tool-Use Trace Generation for LLM Agents"
authors: ["Hafsa Ouajdi", "Francesco Giannuzzo", "Alaa Boukhary", "Paolo Papotti", "Gerard Conangla", "Adam Elwood"]
date: 2026-07-31
arxiv_id: "2607.29175v2"
url: "http://arxiv.org/abs/2607.29175v2"
score: 0.83
topics: [tool use, agentic RL, RL training, LLM agent]
status: unread
---

# Execution-First Synthetic Tool-Use Trace Generation for LLM Agents

## Summary

SyntheticAgentTraceQA reverses the traditional query-first synthesis approach by first constructing workflow structures, assigning tools via dependency-aware mapping, executing and validating traces in controlled environments, and only then synthesizing natural-language tasks and annotations. Evaluated across four tool ecosystems with Qwen model variants, execution-grounded supervision improves tool execution accuracy, while revealing a supervision trade-off: masked supervision (excluding reasoning tokens from the training objective) outperforms full supervision on answer quality, particularly at 9B scale. This directly extends the verifiable-environment cluster by generalising execution-first synthesis beyond single-domain systems like Davinci-Tool and StateForge to arbitrary tool ecosystems.

## Key Contributions

- Execution-first framework: workflow structures → dependency-aware tool assignment → execution & validation in controlled environments → NL task + annotation synthesis
- Avoids the query-first trap where plausible NL requests do not correspond to valid tool sequences or compatible parameters
- Supervision trade-off finding: masked supervision (excludes reasoning tokens from training objective) outperforms full supervision on final-answer quality, especially at 9B scale
- Evaluated across four distinct tool ecosystems, demonstrating generality beyond single-domain synthesis pipelines

## Relevance

Directly extends the verifiable-environment cluster (StateForge, Davinci-Tool, Training Needs Trustworthy Worlds, Echoverse, Simulate to Generalize) with a generalised execution-first synthesis method applicable to arbitrary tool ecosystems rather than custom-authored environments. The supervision trade-off finding (masked vs. full reasoning supervision) is a new axis not covered by prior cluster entries and complements the rubric reward construction cluster.

## My Thoughts

<!-- Add your own notes here -->
