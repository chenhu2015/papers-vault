---
title: "B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating"
authors: ["Xinyi Wang", "Jinyi Han", "Zishang Jiang", "Tingyun Li", "Jiaqing Liang"]
date: 2026-12-06
arxiv_id: "2612.09352"
url: "https://arxiv.org/abs/2612.09352"
score: 0.84
topics: [LLM agent, agentic RL, agentic, tool use, RLHF]
status: unread
---

# B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating

## Summary

B-Skill frames skill generation and revision as generalised Bayesian updating: SFT defines a prior over plausible skill candidates, while paired agent executions supply behavioural evidence to form the posterior. An LLM is trained via SFT then RL to generate or revise a skill from a task, trajectory, and optional existing skill, with RL reward derived from behavioural improvement on the source task. Skills produced by the trained LLM consistently improve evaluation models over strong baselines and adapt to different model behaviours across benchmarks.

## Key Contributions

- Bayesian formulation: SFT prior over skill candidates + execution evidence from paired runs forms the posterior preference for RL training
- Model-behaviour adaptation: skill utility is model-dependent, so posterior-guided generation targets the specific evaluating model's behaviour, not just task success
- RL training signal from behavioural improvement (not just binary success), enabling fine-grained reward shaping within skill generation
- Generalises across models and benchmarks without model-specific retraining of the skill generator itself

## Relevance

B-Skill directly extends the online skill induction thread opened by SkillAny (Dec 14) and From Interaction Traces to Persistent Skills (Dec 15). Where the Dec 15 paper induces skills via trajectory + evaluator feedback and stores them in a versioned library, B-Skill trains an LLM *generator* to produce better skills via Bayesian RL — adding a learning-based induction mechanism atop trajectory evidence. The SFT+RL pipeline mirrors the broader RLHF dynamics thread, here applied to skill generation rather than task policy training.

## My Thoughts

<!-- Add your own notes here -->
