---
title: "Seeing is Not Necessary: Rethinking the Limitation of Visual Grounding in Multimodal Reinforcement Learning with Verifiable Rewards"
authors: ["Blind RL Authors"]
date: 2026-12-26
arxiv_id: "2612.06700"
url: "http://arxiv.org/abs/2612.06700v1"
score: 0.78
topics: [multimodal models, reinforcement learning, RLHF, VLM, reward model]
status: unread
---

# Seeing is Not Necessary: Rethinking the Limitation of Visual Grounding in Multimodal Reinforcement Learning with Verifiable Rewards

## Summary

This paper introduces 'Blind RL' — removing visual inputs during RLVR training but restoring them at evaluation — and finds it mostly improves multimodal benchmarks, sometimes rivaling standard RL, even on vision-necessary tasks. ToySet experiments reveal the gains are largely language-side: reduced reasoning non-convergence and reinforced transferable answer-completion patterns rather than genuine visual grounding improvement. The finding challenges the assumption that RLVR benchmark gains in MLLMs reflect improved visual understanding, while showing that language priors are not inherently harmful or associated with increased hallucination.

## Key Contributions

- Blind RL experiment: visually-stripped RLVR training mostly matches or exceeds standard multimodal RLVR on benchmarks
- Controlled ToySet reveals the mechanism: language-side gains (convergence stability + answer completion patterns) drive benchmark improvements
- Challenges implicit assumption that RLVR benchmark gains reflect improved visual grounding
- Shows language priors from RL are not inherently harmful or tied to increased hallucination

## Relevance

Critical follow-up to the multimodal RL thread from Dec 25 (VeriWeb-RL, Learning Agentic VL Game Agents): where those papers focused on designing better visual rewards, this paper raises a fundamental question about whether visual reward signals actually improve visual reasoning in VLMs — the benchmark gains may largely be language-side. This reframes what "verifiable multimodal rewards" should optimize for.

## My Thoughts

<!-- Add your own notes here -->
