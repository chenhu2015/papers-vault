---
title: "Post-training LLMs could have parameter updates with power-law decayed spectra under Hadamard division"
authors: ["Qiushi Huang", "Yu Zhang", "Yang Chen", "Shuhao Chen", "Haonan Hu", "Yunhao Gou", "Bo Wu", "Tom Ko", "Yuhua Qian", "Lilian Tang", "Qiang Yang"]
date: 2026-12-08
arxiv_id: "2612.11315"
url: "https://arxiv.org/abs/2612.11315v1"
score: 0.73
topics: [RL training, RLHF training dynamics, reward model]
status: unread
---

# Post-training LLMs could have parameter updates with power-law decayed spectra under Hadamard division

## Summary

Examining 138,884 modules across 42 pairs of pre/post-trained LLMs reveals that fine-tuning produces high-rank parameter updates, but their Hadamard quotient with an element-wise power of the pre-trained weights has power-law decayed spectra (exponent > 3, implying low numerical rank). HaFT exploits this structure by representing updates as a Hadamard product of pre-trained weight powers with a learnable low-rank matrix, achieving 67–80% GPU memory reduction and up to 46× training throughput at full fine-tuning quality.

## Key Contributions

- Empirical finding: post-training parameter updates are HIGH rank, but Hadamard-division by pre-trained weight powers yields LOW numerical rank (power-law spectral decay, exponent > 3) across 42 LLM pairs
- HaFT: parameterizes updates as `Δθ = (θ_0)^p ⊙ AB` (Hadamard product of pre-trained weight power with low-rank AB); matches or exceeds full fine-tuning on several benchmarks
- 67.13–79.95% peak GPU memory reduction; up to 46.14× training throughput vs full fine-tuning under memory constraints
- Challenges the LoRA low-rank-update assumption: updates are high-rank but have a Hadamard-reparameterized low-rank structure

## Relevance

Connects to the ES/GRPO parameter geometry thread (Dec 7): ES vs GRPO showed that different LLM post-training methods produce geometrically distinct solutions. HaFT adds: regardless of training method, the resulting parameter delta has a specific spectral structure (power-law under Hadamard division) that is invariant across 42 model pairs. This characterizes the parameter space of LLM post-training at a deeper level than solution geometry alone.

## My Thoughts

<!-- Add your own notes here -->
