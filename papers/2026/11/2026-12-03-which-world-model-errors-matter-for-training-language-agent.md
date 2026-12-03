---
title: "Which World-Model Errors Matter for Training Language Agents?"
authors: ["Yuchen Mao", "Zhihao Wen", "Yiwen Zhao", "Sijie Dong", "Yimin Wang", "Pan Wang", "Hang Wang", "Yitong Lin", "Yihao Hu", "Jiang-Ming Yang", "Wei Wu"]
date: 2026-11-27
arxiv_id: "2611.36982v1"
url: "http://arxiv.org/abs/2611.36982v1"
score: 0.88
topics: [GRPO, agentic RL, RL training, agentic, reward model]
status: unread
---

# Which World-Model Errors Matter for Training Language Agents?

## Summary

Group-relative learners like GRPO are sensitive to which world model errors distort advantages, not which errors are most likely. Advantage-change querying selects which rollout groups to verify by execution based on how much a CPU classifier expects advantages to change, spending scarce execution budget to maximize learning signal. Mixing simulated and executable feedback after a short warm-up achieves +7.5pp strict success while executing 40% fewer groups than fully executable training.

## Key Contributions

- Demonstrates that simulator errors matter to learning not by label accuracy but by how much they distort GRPO group advantages
- Advantage-change querying: a CPU classifier predicts which rollout groups' advantages will change most if verified, directing scarce execution budget
- Hybrid warm-up strategy (short executable run → mixed simulated+executable) outperforms either alone on WebShop
- Replay analysis shows simulator errors are common (~always distort advantages) and mostly false successes — the group reward structure determines impact

## Relevance

Directly answers the question raised by the RLHF training dynamics thread: given GRPO's sensitivity to reward quality, which reward errors actually matter? This paper provides a principled answer — advantage distortion is the right metric, not error rate — and a practical method to exploit it. Connects to the agentic credit assignment thread (MemComposer, MCGPO) by showing credit assignment quality depends on the veracity of the reward signal itself.

## My Thoughts

<!-- Add your own notes here -->
