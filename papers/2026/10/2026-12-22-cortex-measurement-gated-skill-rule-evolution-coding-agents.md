---
title: "Cortex: Measurement-Gated Evolution and Pruning of Coding-Agent Skills and Rules"
authors: ["Samuele Giampieri"]
date: 2026-10-09
arxiv_id: "2610.14216"
url: "https://arxiv.org/abs/2610.14216"
score: 0.80
topics: [LLM agent, agentic, agentic RL, tool use]
status: unread
---

# Cortex: Measurement-Gated Evolution and Pruning of Coding-Agent Skills and Rules

## Summary

Cortex tests changes to a coding agent's harness (project file, skills, rules) by replaying observed developer corrections as tasks and keeping additions only if repeated runs with and without the change show a net gain with no task made noticeably worse. Tested with Claude Haiku 4.5 on a repository with deliberately embedded anti-conventions, Cortex built harnesses that substantially improved convention adherence on held-out tasks while keeping no unused or harmful content; rules loaded automatically and did most of the work.

## Key Contributions

- Measurement-gated admission: saves developer corrections as replayable tasks, writes one skill or rule at a time, keeps it only if repeated runs with and without it show net gain and no task noticeably worsened
- Applies the same gate to deletion: existing text is tested before removal, so Cortex neither adds nor deletes text the agent never used
- Empirical finding: rules (auto-loading) do most of the work; skills help only when offered with files they touch; skills offered on every turn are rarely opened
- Failure mode boundary: cannot detect harmful content that the agent never opens or uses—gate shows no unused text survives, not that all damage is detected

## Relevance

Directly addresses the MERA quality-gated skill admission follow-up query at the deployment-harness level: where MERA's quality gate operates at model/adapter granularity, Cortex applies the same measurement-before-admission principle to textual skills and rules in a Claude Code harness. The finding that rules dominate over skills in harness effectiveness connects to the agentic harness enforcement thread and complements VALVE's formal skill optimization with an empirical, task-replay-based approach.

## My Thoughts

<!-- Add your own notes here -->
