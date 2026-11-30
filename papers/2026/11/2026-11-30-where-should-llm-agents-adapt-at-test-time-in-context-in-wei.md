---
title: "Where Should LLM Agents Adapt at Test Time? In Context, in Weights, or Both"
authors: ["Parsa Mirtaheri", "Mohammadreza Armandpour", "Keivan Alizadeh", "Iman Mirzadeh", "Parshin Shojaee", "Aryo Lotfi", "David Harrison", "Mehrdad Farajtabar"]
date: 2026-11-30
arxiv_id: "2611.19700"
url: "http://arxiv.org/abs/2611.19700v1"
score: 0.84
topics: [GRPO, agentic RL, LLM agent, tool use, RL training]
status: unread
---

# Where Should LLM Agents Adapt at Test Time? In Context, in Weights, or Both

## Summary

Comparing 14 adaptation mechanisms (ICL, GRPO, SDPO, and combinations) on 109 tasks from SWE-bench Verified, AppWorld, ScienceWorld, and BIRD-Critic-SQLite, ICL provides the largest standalone gain (+20.6pp mean success), while ICL+GRPO achieves the highest mean (51.6%). Trace analyses show GRPO restores inspection and verification behaviors that ICL tends to skip, motivating the joint study: RL with verifiable rewards refines how agents use retained context rather than substituting for it.

## Key Contributions

- **Shared online protocol**: agents encounter matched task streams, adapt only from their own attempts + environment feedback — isolates the two channels cleanly
- **ICL dominates standalone**: best ICL policy raises mean success from 28.8% to 49.4% across four environments; GRPO alone is weaker but complementary
- **ICL+GRPO achieves 51.6%**: the combination outperforms either alone, with GRPO specifically recovering the inspection/verification steps ICL skips
- **Task-stream scale**: 109 tasks across 4 environments with 5 task orders each — unusually comprehensive evaluation for agentic adaptation

## Relevance

Directly addresses the follow-up to "Rethinking Reasoning Effort" — specifically whether RL-trained adaptation transfers to agentic tasks. Here it does, but only as a complement to ICL, not a replacement. This is an important practical finding for the agentic RL thread: weight updates and context management are complementary, not interchangeable.

## My Thoughts

<!-- Add your own notes here -->
