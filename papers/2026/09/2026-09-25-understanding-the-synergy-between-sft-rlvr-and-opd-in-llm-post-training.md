---
title: "Understanding the Synergy between SFT, RLVR, and OPD in LLM Post-Training"
authors: ["Emre Can Acikgoz", "Yang Li", "Zeyu Leo Liu", "Srijan Bansal", "Dilek Hakkani-Tür", "Shafiq Joty", "Semih Yavuz"]
date: 2026-09-25
arxiv_id: "2609.31900v1"
url: "http://arxiv.org/abs/2609.31900v1"
score: 0.80
topics: [RL training, RLHF, RLAIF, agentic RL, GRPO]
status: unread
---

# Understanding the Synergy between SFT, RLVR, and OPD in LLM Post-Training

## Summary

Shows that SFT, RLVR, and on-policy distillation (OPD) stages in LLM post-training are not independent: an RLVR-strengthened student regresses under distillation from the same teacher, while a brief SFT warm-up before OPD improves outcomes. Combining teacher RLVR adaptation with student SFT warm-up raises OPD accuracy from 29.2% to 43.8% on math/science reasoning; OPD also leaves a stronger RLVR initialization than SFT, with a gap widening as RL compute scales.

## Key Contributions

- Demonstrates that post-training stage composition is consequential: a stage that improves the current model can degrade the next stage's effectiveness — RLVR-strengthened students regress under distillation from the same teacher
- Shows that OPD effectiveness depends on student-teacher compatibility (not teacher scale alone), and that a brief SFT warm-up reshapes this compatibility in the student's favour
- Combining teacher RLVR adaptation + student SFT warm-up raises OPD from 29.2% to 43.8% on math/science reasoning (50% relative improvement) from identical distillation steps
- OPD leaves a strictly stronger initialization for downstream RLVR than SFT alone, with the gap widening as RL compute scales — suggesting optimal pipeline order is SFT→OPD→RLVR, not SFT→RLVR→OPD

## Relevance

This paper reframes the Jan 2027 curriculum/signal-density cluster: the bottleneck is not just signal quality within a stage, but learning-interface compatibility across stages. The finding that RLVR-strengthened students regress under distillation is counterintuitive and has direct implications for how the Dec 2026 internal-signal methods (SPIRO, ANTE, EGAS) should be sequenced in multi-stage post-training pipelines.

## My Thoughts

<!-- Add your own notes here -->
