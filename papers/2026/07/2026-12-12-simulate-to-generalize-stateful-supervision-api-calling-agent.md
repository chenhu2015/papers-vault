---
title: "Simulate to Generalize: Scaling Stateful Supervision for API-calling Agents using LLM World Models"
authors: ["Seanie Lee", "Sanjoy Chowdhury", "Chao Jiang", "Cheng-Yu Hsieh", "Ting-Yao Hu", "Alexander T Toshev", "Oncel Tuzel", "Raviteja Vemulapalli"]
date: 2026-12-12
arxiv_id: "2607.16900v3"
url: "https://arxiv.org/abs/2607.16900"
score: 0.78
topics: [agentic RL, tool use, LLM agent]
status: unread
---

# Simulate to Generalize: Scaling Stateful Supervision for API-calling Agents using LLM World Models

## Summary

This work decouples stateful API-calling agent data synthesis from environment construction by using LLMs as digital world models. Starting from broad domain names, the pipeline synthesises diverse APIs and tasks; a teacher agent solves tasks while an LLM simulator dynamically tracks state and provides coherent API responses on-the-fly; an automated judge filters for quality. Fine-tuning on this broad synthetic dataset yields significant gains on AppWorld and OfficeBench with environments fully unseen during training.

## Key Contributions

- LLM simulator as digital world model: dynamically tracks database state and provides coherent API responses without a fully-implemented environment backend
- Full synthesis pipeline starting from domain names only: API design → task generation → teacher-agent trajectories → LLM simulator responses → quality filtering
- Broad domain coverage compensates for per-domain shallowness; generalisation to unseen stateful benchmarks validates the breadth-over-depth hypothesis for SFT data
- Automated judge filters trajectories for quality, providing a scalable alternative to execution-based verification

## Relevance

Orthogonal complement to Davinci-Tool and Training Needs Trustworthy Worlds in the verifiable-environment cluster: where those works invest heavily in environment correctness and execution-grounded verification, Simulate to Generalize trades per-trajectory verifiability for massive domain breadth via LLM simulation. The tradeoff is explicit: generalisation to unseen environments (demonstrated) vs. guaranteed correctness of individual trajectories (sacrificed).

## My Thoughts

<!-- Add your own notes here -->
