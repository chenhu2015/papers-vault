---
title: "DAEDALUS: Bootstrapping Agent Memory from Self-Generated Tasks"
authors: ["Antoine Edy", "Max Conti", "Victor Xing", "Marc-Antoine Allard", "Nawfal Benhamdane", "Gautier Viaud"]
date: 2026-12-27
arxiv_id: "2610.08048v1"
url: "http://arxiv.org/abs/2610.08048v1"
score: 0.80
topics: [agentic RL, LLM agent, tool use]
status: unread
---

# DAEDALUS: Bootstrapping Agent Memory from Self-Generated Tasks

## Summary

DAEDALUS pairs an explorer agent that generates challenging but solvable tasks with a solver that attempts them; solver failures yield heuristics that are accepted only after repeated success, then consolidated into a reusable memory bank for test time. Feedback from solver outcomes also guides the explorer to calibrate future task difficulty, creating a closed self-improvement loop without pre-existing training tasks or oracle verifiers. Across AppWorld, τ²-bench, and AutomationBench, DAEDALUS improves mean success rates by up to 15.9 points and pass^5 by up to 2.2× over no-memory baselines.

## Key Contributions

- Explorer-solver pairing: explorer generates tasks at the boundary of solver's capability; solver failures directly inform difficulty calibration
- Heuristic acceptance requires repeated solver success in context, preventing fragile or overfitted heuristics
- No oracle verifier or pre-existing tasks required — the loop is entirely self-bootstrapped from environment interaction
- Generated tasks also serve as a proxy for ranking models by performance on real benchmark tasks

## Relevance

Third instantiation of the GUI-GENESIS self-improvement loop alongside Cirrus-Search and C-Vis, with the most explicit formalization of the explorer-solver difficulty calibration mechanism. DAEDALUS focuses on tool-use agents in business automation environments, extending the thread from GUI and web search into enterprise agentic settings. Its heuristic acceptance mechanism (repeated success required) is a robustness filter not present in the other two papers.

## My Thoughts

<!-- Add your own notes here -->
