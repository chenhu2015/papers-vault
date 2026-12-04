---
title: "Action-Value Calibration via Continuation Sharing for Long-Horizon Agentic Reinforcement Learning"
authors: ["Yingjian Chen", "Lang Zhou", "Panbo He", "Zixin Zhao", "Pingfan Li", "Weishi Zheng", "Zhilin Zhao"]
date: 2026-12-04
arxiv_id: "2610.37195v2"
url: "http://arxiv.org/abs/2610.37195v2"
score: 0.84
topics: [agentic RL, reinforcement learning, LLM agent]
status: unread
---

# Action-Value Calibration via Continuation Sharing for Long-Horizon Agentic Reinforcement Learning

## Summary

Proposes ConCal (Continuation Calibration), a recursive continuation-value estimator that reduces single-continuation sensitivity in long-horizon agentic RL by matching task visits by their state-action-state transitions and combining shared continuation evidence across rollout batches. Backward propagation of calibrated values mitigates local credit distortions; improves GiGPO by 2.87–6.78 pp on ALFWorld and WebShop with Qwen2.5 models.

## Key Contributions

- Recursive continuation-value estimator combining shared continuation evidence with individual transition estimates
- State-action-state transition matching across task visits (not just shared-state matching as in GiGPO)
- Backward propagation of calibrated values to refine earlier action-value estimates
- No additional rollouts required: reuses continuation evidence already present in the rollout batch

## Relevance

Extends the agentic credit assignment thread (now 15 entries) with a new angle: credit distortion from individual sampled continuations. Prior work focused on action comparison (MCGPO), observation selection (TWICE), memory influence (MemCalib-RL); ConCal targets the continuation-variance problem that makes long-horizon credit unstable independent of action quality. The transition-matching approach is distinct from GiGPO's shared-state approach.

## My Thoughts

<!-- Add your own notes here -->
