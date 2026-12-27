---
title: "Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis"
authors: ["Siqi Miao", "Xuehan Xiong", "Youbao Tang", "Bo Wu", "Pan Li", "Ting Yu"]
date: 2026-12-27
arxiv_id: "2612.28290v1"
url: "http://arxiv.org/abs/2612.28290v1"
score: 0.85
topics: [agentic RL, RL training, tool use, LLM agent]
status: unread
---

# Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis

## Summary

Cirrus-Search-35B trains a self-improving web search agent by using the policy's own search outputs to guide which questions to synthesize next, progressively generating harder tasks as capability improves. A local 645M-document environment approximates live web search, evidence graphs from Wikipedia supply difficulty-calibrating clues, and two synthesis loops (high-throughput screening + verification-guided) feed SFT cold start then async RL. Two RL rounds raise internal accuracy from 46.8% (after SFT) to 73.1%, scoring 95.5% on BrowseComp-Plus and 85.6% on BrowseComp.

## Key Contributions

- Policy-guided task synthesis loop: trained policy's search traces determine difficulty of next-round questions, closing the data flywheel
- Local 645M-document corpus approximating live web search reduces cost while enabling generalization to live search
- Two synthesis modes: high-throughput batch screening for cold start (SFT) + verification-guided per-clue loop for RL
- Outcome-gated reward credits correct answers by graph claim coverage + compression fidelity of gathered evidence

## Relevance

Directly advances the GUI-GENESIS self-improvement thread: Cirrus-Search formalizes the "harder-environment synthesis" loop — the trained policy determines future training task difficulty, creating a principled capability frontier. Complements GUI-GENESIS (code-native verifiable rewards) and DAEDALUS (explorer-solver self-calibration) as a third instantiation of policy-guided curriculum RL.

## My Thoughts

<!-- Add your own notes here -->
