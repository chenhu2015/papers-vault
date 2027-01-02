---
title: "Spurious Rewards Paradox: Mechanistically Understanding How RLVR Activates Memorization Shortcuts in LLMs"
authors: ["Lecheng Yan", "Ruizhe Li", "Guanhua Chen", "Qing Li", "Jiahui Geng", "Wenxi Li", "Longyue Wang", "Chenyang Lyu"]
date: 2026-01-16
arxiv_id: "2601.11061v2"
url: "http://arxiv.org/abs/2601.11061v2"
score: 0.91
topics: [RL training, RLHF, reward model, agentic RL]
status: unread
---

# Spurious Rewards Paradox: Mechanistically Understanding How RLVR Activates Memorization Shortcuts in LLMs

## Summary

Uses Path Patching, Logit Lens, JSD, and Neural Differential Equations to identify a hidden Anchor-Adapter circuit in RLVR-tuned LLMs: middle layers (L18-20) trigger memorized solution retrieval, while later layers (L21+) transform representations to accommodate the shortcut. The Perplexity Paradox—answer-token perplexity drops while prompt coherence degrades—reveals that spurious RLVR gains come from memorization shortcuts rather than genuine reasoning improvement. Scaling MLP keys within this circuit allows bidirectional causal steering of contamination-driven performance.

## Key Contributions

- Identifies a "Perplexity Paradox": spurious RLVR causes answer-token perplexity to drop while prompt-side coherence degrades simultaneously, signaling shortcut activation
- Localises a Functional Anchor in middle layers (L18-20) that retrieves memorised solutions, and Structural Adapters in later layers (L21+) that reshape representations to accommodate the shortcut signal
- Demonstrates bidirectional causal steering by scaling specific MLP keys within the Anchor-Adapter circuit — amplifying or suppressing contamination-driven performance at will
- Provides a mechanistic roadmap for detecting and mitigating data contamination in RLVR-tuned models via circuit-level intervention

## Relevance

This paper directly answers the open question raised by CA-VAL: why do internal-signal RL methods achieve empirical gains despite poor credit accuracy? One mechanism is the activation of memorisation shortcuts via the Anchor-Adapter circuit — RLVR strengthens latent answer recall paths rather than improving step-by-step reasoning. This connects to the Dec 2026 arc questioning whether internal proxy signals are reliable ground truth for learning.

## My Thoughts

<!-- Add your own notes here -->
