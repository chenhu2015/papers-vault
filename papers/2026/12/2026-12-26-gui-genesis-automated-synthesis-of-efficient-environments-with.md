---
title: "GUI-GENESIS: Automated Synthesis of Efficient Environments with Verifiable Rewards for GUI Agent Post-Training"
authors: ["GUI-GENESIS Authors"]
date: 2026-12-26
arxiv_id: "2602.14093"
url: "http://arxiv.org/abs/2602.14093v1"
score: 0.88
topics: [agentic RL, reward model, VLM, tool use, multimodal models]
status: unread
---

# GUI-GENESIS: Automated Synthesis of Efficient Environments with Verifiable Rewards for GUI Agent Post-Training

## Summary

GUI-GENESIS automatically reconstructs real-world GUI applications into lightweight web environments equipped with code-native rewards — executable assertions that produce deterministic binary signals, eliminating visual estimation noise. It reduces environment latency 10× and training cost by over $28,000 per epoch compared to real-application training, while agents trained with GUI-GENESIS outperform the base model by 14.54% and real-world RL baselines by 3.27% on held-out tasks. Remarkably, models can synthesize training environments they cannot yet solve, suggesting a natural self-improving loop for GUI agents.

## Key Contributions

- Code-native verifiable rewards via executable assertions — deterministic binary signals replacing noisy visual proxy rewards
- Multimodal code models reconstruct real-world GUI apps into lightweight web environments with 10× latency reduction
- Agents trained on synthesized environments outperform real-world RL baselines on held-out real tasks (3.27% gain)
- Self-improvement pathway: models synthesize environments they cannot yet solve, enabling curriculum-like progression

## Relevance

Directly extends the VeriWeb-RL thread from Dec 25: where VeriWeb-RL used browser-grounded geometry + screenshot rewards for multimodal web generation, GUI-GENESIS goes further by synthesizing entire training environments with code-native deterministic rewards, addressing the core scalability and reproducibility bottleneck in GUI agent post-training.

## My Thoughts

<!-- Add your own notes here -->
