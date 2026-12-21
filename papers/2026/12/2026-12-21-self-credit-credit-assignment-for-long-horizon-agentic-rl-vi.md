---
title: "Self-Credit: Credit Assignment for Long-Horizon Agentic RL via Intra-group Rescaling"
authors: ["Fangcong Yin", "Ming Yin", "Tanvi Bhandarkar", "Aashu Singh", "Eryk Helenowski", "Shlok Kumar Mishra", "Saghar Hosseini", "Karthik Abinav Sankararaman", "Greg Durrett", "Dinkar Juyal"]
date: 2026-12-21
arxiv_id: "2610.28388"
url: "https://arxiv.org/abs/2610.28388"
score: 0.87
topics: [agentic RL, RL training, GRPO, LLM agent, RLAIF]
status: unread
---

# Self-Credit: Credit Assignment for Long-Horizon Agentic RL via Intra-group Rescaling

## Summary

Dense credit assignment for RLVR-trained LLM agents derived from the agent's own reasoning traces: during rollouts the policy model cites earlier turns containing critical evidence, which is then rescaled by comparing cited actions across successful and failed rollouts for the same prompt (intra-group rescaling), and used to reweight advantages of those cited turns. This avoids hand-annotated process labels while concentrating training signal on decision points that actually distinguish success from failure. On BrowseComp-Plus, Self-Credit improves over the strongest agentic RL baseline by 8.5 points (Qwen3-8B) and 5.6 points (Qwen3-32B), with further gains on GAIA (+4.9) and xBench-DeepSearch (+4.7).

## Key Contributions

- Self-generated credit: policy model cites earlier turns as critical evidence during rollouts, requiring no external annotations
- Intra-group rescaling: compares cited actions across successful and failed rollouts for the same prompt to remove undeserved credit and amplify genuinely critical actions
- Advantage reweighting: rescaled credit propagates back to cited turns to reshape the per-token advantage signal
- Strong empirical results: +37.0/36.2 absolute points on BrowseComp-Plus over base models; consistently outperforms strongest agentic RL baselines across model scales

## Relevance

Directly extends the agentic RL credit assignment cluster (GiGPO anchor state grouping, G2PO graph TD credit, A³ AST-based residuals): Self-Credit introduces a self-supervised source of step-level credit (the agent's own citations) that is then refined by group-level contrast, requiring no process reward model. The intra-group rescaling mirrors GiGPO's group-based advantage but operates on citation-identified turns rather than observation-matched states.

## My Thoughts

<!-- Add your own notes here -->
