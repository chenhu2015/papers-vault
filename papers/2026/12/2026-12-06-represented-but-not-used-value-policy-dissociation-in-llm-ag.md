---
title: "Represented but Not Used: Value-Policy Dissociation in LLM Agents"
authors: ["Yuzhang Luo", "Mohamed Aghzal", "Liangming Pan", "Ziyu Yao"]
date: 2026-11-07
arxiv_id: "2611.10457v1"
url: "https://arxiv.org/abs/2611.10457"
score: 0.82
topics: [agentic RL, LLM agent, RL training, RLHF]
status: unread
---

# Represented but Not Used: Value-Policy Dissociation in LLM Agents

## Summary

This paper shows that action values are linearly decodable from LLM agents' intermediate hidden states — including at states where the policy makes suboptimal decisions — revealing a systematic value-policy dissociation across Qwen2.5 and GPT-OSS models. Direct interventions along the value readout direction have limited effects, but Natural Value Transport (NVT), learned from hidden-state changes caused by genuine value differences, more consistently steers action preferences at later layers. A closed-loop controller using the value readout as sensor and NVT as actuator improves task outcomes in both Grid and WebShop environments.

## Key Contributions

- Action values are linearly decodable from intermediate hidden states, even at states where the policy chooses the worse action (value-policy dissociation)
- Studied in Qwen2.5-7B, Qwen2.5-32B, GPT-OSS-20B on Grid and WebShop tasks
- Natural Value Transport (NVT): transformation learned from hidden-state changes caused by value differences is more effective than direct readout-direction interventions
- Closed-loop controller using value readout + NVT actuator improves task outcomes without fine-tuning

## Relevance

Extends and mechanistically explains the "knows-but-won't-act" gap studied by Human Interventions (Dec 3) and the Mechanistic Study — but specifically for action value: LLMs represent which action is better (the value is in the hidden state) but don't translate that representation into policy choice. This is a critical finding for RL training: if the model already has the value but doesn't use it, the training problem may be in the policy-extraction pathway rather than in reward signal quality.

## My Thoughts

<!-- Add your own notes here -->
