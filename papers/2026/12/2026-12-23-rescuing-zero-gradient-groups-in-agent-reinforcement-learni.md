---
title: "Rescuing Zero-Gradient Groups in Agent Reinforcement Learning through Execution-Certified Hindsight Relabeling"
authors: ["Xiaotang Shang", "Hongbo Wang", "Yuanhao Li", "Shaochen Lin"]
date: 2026-12-23
arxiv_id: "2612.22000"
url: "https://arxiv.org/abs/2612.22000"
score: 0.86
topics: [agentic RL, RL training, GRPO, reward model, LLM agent]
status: unread
---

# Rescuing Zero-Gradient Groups in Agent Reinforcement Learning through Execution-Certified Hindsight Relabeling

## Summary

RESCUE addresses the zero-gradient group problem in GRPO-trained SWE agents: when all rollouts for a task fail, the group yields no gradient, wasting expensive sandboxed execution. It recycles a failed rollout into positive training data only when execution verifies that the patch's behavioral change transfers to a separate implementation, back-translating the certified behavior into a synthetic issue with a fail-to-pass test. Training Qwen2.5-Coder-7B on SWE-Gym raises resolution from 14.1% to 18.2% on SWE-bench Verified while reaching the same final performance with only 0.61× the rollouts.

## Key Contributions

- Execution-certified hindsight relabeling: recycles failed rollouts only when behavioral change is independently reproducible by a separate implementation
- Cross-implementation transfer screening that removes tests restating the original diff
- Separate hindsight training channel with mismatched-pair screening and staleness decay, leaving on-policy GRPO unchanged
- 14.1%→18.2% SWE-bench Verified with Qwen2.5-Coder-7B; reaches discard-baseline performance with 0.61× rollouts (0.70× once certification overhead charged)

## Relevance

Directly advances the user's interest in agentic RL credit assignment and GRPO training for software agents. RESCUE's core insight — that zero-gradient groups from uniform failure can be rescued by certifying behavioral transferability across implementations — is a natural complement to the recent cluster of papers on credit assignment mechanisms (GiGPO, G2PO, Hinge) covered in the Dec 20–22 digests.

## My Thoughts

<!-- Add your own notes here -->
