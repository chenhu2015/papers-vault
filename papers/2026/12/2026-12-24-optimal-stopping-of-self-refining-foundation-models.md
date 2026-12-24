---
title: "Optimal Stopping of Self-Refining Foundation Models"
authors: ["Kim Hammar", "Tansu Alpcan", "Emil C. Lupu"]
date: 2026-08-11
arxiv_id: "2608.10729"
url: "https://arxiv.org/abs/2608.10729"
score: 0.80
topics: [agentic RL, RL training, LLM agent, agentic]
status: unread
---

# Optimal Stopping of Self-Refining Foundation Models

## Summary

The authors formalize the self-refinement loop of foundation models as an optimal stopping problem: given feedback from verifiers, an agent iterates until expected improvement drops below cost, with optimal stopping policies derived and efficiently computed via stochastic approximation. Experiments on a coding benchmark show the policies are significantly more cost-efficient than fixed-budget stopping baselines. This provides a principled theoretical counterpart to Skill-SEC's empirical convergence stopping criterion — here giving optimal stopping rules grounded in stochastic control theory for iterative in-context self-improvement.

## Key Contributions

- **Optimal stopping formulation**: formalizes self-refinement iterations as a sequential decision problem where the stopping time minimizes expected total cost (iteration cost minus improvement)
- **Stochastic approximation solution**: derives stopping policies efficiently without requiring a known transition model for the refinement process
- **Coding benchmark validation**: significantly more cost-efficient than fixed-budget stopping rules; meaningful savings in a realistic deployment setting
- **In-context learning connection**: the refinement loop is driven purely by in-context feedback (verifier outputs), not parameter updates — directly relevant to non-parametric self-improvement

## Relevance

This follows the Skill-SEC empirical convergence thread from Dec 23: Skill-SEC stops skill evolution when fresh-task outcomes under an unchanged skill reach empirical stability. The optimal stopping framework here provides the theoretical grounding for such stopping rules — expected improvement below cost is a principled alternative to empirical stationarity, and the two may be related via concentration bounds on the stochastic improvement process.

## My Thoughts

<!-- Add your own notes here -->
