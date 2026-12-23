---
title: "Ecdysis: Efficient and Effective Training of Runtime Harnesses for LLM Agents"
authors: ["Ruiqing Yue", "Yu Cui", "Zhuoyu Sun", "Sicheng Pan", "Xianhong Xue", "Tingyu Li", "Ting Li", "Wenzhuo Zhu", "Yi Chen", "Yifei Liu", "Baohan Huang", "Zhe Cui", "Haibin Zhang", "Cong Zuo"]
date: 2026-12-23
arxiv_id: "2609.11677"
url: "https://arxiv.org/abs/2609.11677"
score: 0.80
topics: [agentic RL, LLM agent, tool use]
status: unread
---

# Ecdysis: Efficient and Effective Training of Runtime Harnesses for LLM Agents

## Summary

Ecdysis trains self-evolving runtime harnesses by aggregating failure evidence across task instances rather than optimizing against individual failures: recurring failures across distinct tasks provide stronger evidence for systematic harness deficiencies than isolated failures, reducing model-specific accommodation. Collaborative failure analysis further refines modification specs. Ecdysis improves reasoning accuracy of evolved harnesses by 18.56% over prior harness evolution, achieves up to 1.84× faster training, and produces harnesses with stronger cross-LLM generalization and lower inference-time token use.

## Key Contributions

- Cross-task failure aggregation: promotes recurring failure patterns to persistent harness evolution, suppressing model-specific accommodation from isolated failures
- Collaborative failure analysis: multi-agent refinement of modification specifications trades evolution-time reasoning for improved edit quality
- 18.56% reasoning accuracy improvement over prior harness evolution; up to 1.84× faster harness training; reduced inference-time token consumption
- Cross-LLM generalization: evolved harnesses show stronger transfer across model families compared to failure-driven baselines

## Relevance

Directly follows from the Cortex (Dec 22) observation that measurement-gated skill/rule evolution reduces accommodation to specific task instances. Ecdysis applies the same cross-task evidence aggregation principle to the harness level rather than individual skills/rules, connecting the Cortex thread to the broader question of how to evolve the full scaffolding around LLM agents.

## My Thoughts

<!-- Add your own notes here -->
