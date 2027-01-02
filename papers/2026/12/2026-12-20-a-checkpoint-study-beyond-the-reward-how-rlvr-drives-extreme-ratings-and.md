---
title: "A Checkpoint Study, Beyond the Reward: How RLVR Drives Extreme Ratings and Longer Reasoning in Olmo 3"
authors: ["Shagun Chadha"]
date: 2026-12-20
arxiv_id: "2612.33300v1"
url: "http://arxiv.org/abs/2612.33300v1"
score: 0.70
topics: [RL training, RLHF, reward model, agentic RL]
status: unread
---

# A Checkpoint Study, Beyond the Reward: How RLVR Drives Extreme Ratings and Longer Reasoning in Olmo 3

## Summary

Empirically documents RLVR side effects on open-ended prompts: in Olmo 3 7B, RLVR nearly doubles scale-endpoint selection (40% vs 22% for DPO) while barely shifting average scores, suggesting a rating response style change rather than self-concept shift. RLVR also induces 600-800 token longer reasoning on questions with no fixed answer; the effect builds during reasoning and persists even when two-thirds of reasoning is ablated.

## Key Contributions

- Documents the "extreme ratings" side effect: RLVR picks scale endpoints (1 or 5) nearly twice as often as DPO on 48 self-report items and IPIP-NEO-120, while average scores barely change — a response style shift, not a self-concept shift
- Shows the extremity effect is time-indexed to late RL training and grows during reasoning; prefix swap experiments confirm the continuing model (not the prompt text) sets reasoning length
- RLVR gains strongly on instruction following (+11 to +16pp) but little on maths for this model, suggesting task-specific calibration matters
- Ablating a backtracking direction cuts two-thirds of reasoning length without removing the extremity shift, suggesting the rating style and reasoning length are somewhat independent RL effects

## Relevance

This paper adds a complementary empirical angle to the Spurious Rewards Paradox finding: where that paper explains a mechanism (Anchor-Adapter circuit → memorization shortcuts), this paper documents behavioural training dynamics side effects (response style, reasoning length bloat) that emerge from RLVR's reward signal. Both inform the Jan 2027 thread on what RLVR actually optimises beyond the stated reward objective.

## My Thoughts

<!-- Add your own notes here -->
