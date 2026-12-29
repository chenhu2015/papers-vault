---
title: "Interleaving and Process-Supervising Logical Reasoning with Verifiable Reasoning Structure"
authors: ["Zhening Li", "Renfei Dang", "Shujian Huang"]
date: 2026-12-29
arxiv_id: "2612.10679v1"
url: "http://arxiv.org/abs/2612.10679v1"
score: 0.82
topics: [RL training, RLHF, reward model, agentic RL]
status: unread
---

# Interleaving and Process-Supervising Logical Reasoning with Verifiable Reasoning Structure

## Summary

RLVR typically uses outcome-only binary rewards, leaving intermediate logical steps unverified — VERST introduces a Verifiable Reasoning Structure (VERS) of atomic facts and explicit inferences translatable to SMT-LIB format, enabling a symbolic solver to generate step-level process supervision signals for RLVR. Two-stage training (SFT on VERS generation, then process-supervised RLVR) improves Qwen3-4B-Instruct from 75.2% to 86.5% on five logical reasoning benchmarks, outperforming Qwen3-235B-A22B (84.2%) and matching DeepSeek-V4-Pro (86.8%).

## Key Contributions

- VERS: atomic-fact + explicit-inference structure that maps directly to SMT-LIB for formal symbolic verification
- Process supervision obtained from solver verification without human annotation of reasoning traces
- Two-stage training: (1) SFT to generate VERS structure, (2) process-supervised RLVR with solver-derived step rewards
- 4B model outperforms 235B model on 5 logical reasoning benchmarks; gains transfer to other reasoning domains

## Relevance

Extends the HPRM (Dec 27) and WISE-GRPO (Dec 27) thread on deriving process supervision without manual annotation. VERST's approach is complementary — HPRM derives hindsight step labels from trajectory outcomes via attention masking, while VERST uses a formal solver to verify intermediate steps directly. The symbolic→neural bridge for process reward is a fresh angle not yet covered in the digest.

## My Thoughts

<!-- Add your own notes here -->
