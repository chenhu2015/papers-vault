---
title: "Davinci-Tool: Scaling Agentic Tool-Use Supervision with Verifiable Executable Environments"
authors: ["Xiaoyang Yuan", "Ji Zhao", "Xingyu Hu", "Wenhan Wang", "Yutao Hu", "Qiaosheng Zhang", "Pengfei Liu", "Yu Qiao", "Yi Bin", "Wenqi Shao"]
date: 2026-12-12
arxiv_id: "2610.16867v1"
url: "https://arxiv.org/abs/2610.16867"
score: 0.86
topics: [agentic RL, tool use, LLM agent]
status: unread
---

# Davinci-Tool: Scaling Agentic Tool-Use Supervision with Verifiable Executable Environments

## Summary

Davinci-Tool introduces Davinci-ToolData, an execution-grounded dataset pairing diverse multi-step tool workflows with verifiable outcomes, restorable states, and executable verifiers. Two complementary pipelines populate it: EGTS derives verified demonstrations from independently authored systems, and EES synthesises auditable environments with state-grounded tasks and executable verifiers. SFT followed by DPO with outcome-grounded preferences trains a 30B model that improves Qwen3-Coder-30B from 52.4→88.2 on τ²-bench and outperforms the 480B variant on all three benchmarks.

## Key Contributions

- Davinci-ToolData preserves restorable states, execution traces, outcomes, and verifiers as a unified substrate for both SFT and preference learning
- EGTS derives verified demonstrations from existing authored systems; EES synthesises new auditable environments with state-grounded tasks and verifiers across single and coordinated domains
- Outcome-grounded DPO preferences constructed by comparing alternative actions using EES states and verifiers — same environments reused for preference signal without additional labelling
- 30B model outperforms 480B on τ²-bench (88.2 vs target), BFCL v4 multi-turn (62.8), and MCP-Atlas (56.2) with 1/16 the parameters

## Relevance

Direct follow-up to StateForge in the tool-use RL training cluster: StateForge introduces state-change supervision as the atomic unit of credit; Davinci-Tool shows how to scale this to 30K verified trajectories across 2,260 tool names by decoupling environment construction (EES) from demonstration derivation (EGTS). Together they define a verifiable-environment axis orthogonal to SENTINEL's curriculum axis.

## My Thoughts

<!-- Add your own notes here -->
