---
title: "Act More, Decide Less: Skill-Guided Adaptive Action Chunking for Long-Horizon LLM Agents"
authors: ["Yanting Yang", "Can Jin", "Jinman Zhao", "Jiahao Wu", "Yang Zhou", "Zhepeng Wang", "Zhendong Wang", "Mu Zhou", "Dimitris N. Metaxas"]
date: 2026-12-21
arxiv_id: "2609.02042"
url: "https://arxiv.org/abs/2609.02042"
score: 0.76
topics: [agentic RL, RL training, LLM agent, agentic]
status: unread
---

# Act More, Decide Less: Skill-Guided Adaptive Action Chunking for Long-Horizon LLM Agents

## Summary

SPACE solves the collapse problem in variable-length action chunking for LLM agents (single-action collapse or over-commitment to long sequences) by using two-level programmatic skills induced from successful trajectories as a source of chunk-boundary supervision. Subskill boundaries provide direct temporal structure that is distilled into a primitive-chunk policy via hybrid on-/off-policy optimization with chunk-aware credit assignment. SPACE improves success rates by 7–31% over the strongest baselines on ALFWorld and ScienceWorld while reducing average LLM decision rounds by up to 78.9%.

## Key Contributions

- Root-cause diagnosis: standard RL over variable-length chunks fails because agents cannot learn when to commit to a chunk vs. replan — the chunk-boundary problem
- Two-level programmatic skills from trajectories: subskill boundaries provide direct, verifiable chunk-boundary supervision without human labeling
- Hybrid on/off-policy optimization with chunk-aware credit assignment: trains the primitive-chunk policy from induced skill structure
- 7–31% success rate improvement over strongest baselines on ALFWorld/ScienceWorld; 78.9% reduction in LLM decision rounds

## Relevance

Connects the QCR applicability thread (trajectory reuse and adaptation) with the agentic RL credit assignment cluster: SPACE reuses trajectory-induced skills as supervision for learning when to commit actions as chunks, and chunk-aware credit assignment allocates RL signal within variable-length action sequences. The 78.9% decision-round reduction directly addresses the token-efficiency problem identified in PACE (hierarchical curriculum for long-horizon RL) and WER (meta-level skill optimizer).

## My Thoughts

<!-- Add your own notes here -->
