---
title: "Beyond High-Entropy Exploration: Correctness-Aware Low-Entropy Segment-Based Advantage Shaping for Reasoning LLMs"
authors: ["Xinzhu Chen", "Xuesheng Li", "Zhongxiang Sun", "Weijie Yu"]
date: 2025-11-30
arxiv_id: "2512.00908"
url: "https://arxiv.org/abs/2512.00908"
score: 0.87
topics: [GRPO, RLHF, reward model, RL training, reinforcement learning]
status: unread
---

# Beyond High-Entropy Exploration: Correctness-Aware Low-Entropy Segment-Based Advantage Shaping for Reasoning LLMs

## Summary

LESS proposes correctness-aware advantage shaping over low-entropy trajectory segments in GRPO-trained reasoning LLMs. It observes that low-entropy segments (not only high-entropy exploration tokens) encode reusable structural patterns whose overlap across correct responses strongly correlates with accuracy; segments unique to correct responses are amplified, those unique to incorrect responses are suppressed, and shared segments are neutralized. Applied on top of GRPO, LESS consistently improves accuracy and strengthens the performance floor across three backbones and six math benchmarks.

## Key Contributions

- Low-entropy segment analysis: overlap of low-entropy segments across correct responses is a strong accuracy predictor, while overlaps involving incorrect responses show stable but unproductive patterns
- Correctness-aware advantage modulation: amplify segments unique to correct responses, suppress those unique to incorrect, neutralize those shared by both
- Composable: LESS is a plug-in advantage-shaping layer, instantiated here on GRPO but independent of the underlying RL algorithm
- Stronger performance floor vs. strong RL baselines across three backbones and six math benchmarks

## Relevance

VISOR (Dec 15) decomposed training signal by trajectory *segment type* (reasoning vs. final-answer), using separate verifiers per segment; LESS decomposes by *entropy level* combined with correctness pattern. Together they form complementary axes of fine-grained advantage allocation in LLM RL post-training — VISOR by role, LESS by structural stability — both building on the GRPO framework running through the RLHF training dynamics thread.

## My Thoughts

<!-- Add your own notes here -->
