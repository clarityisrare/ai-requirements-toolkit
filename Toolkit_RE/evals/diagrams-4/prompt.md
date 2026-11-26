---
description: "The 'user's request sets the scope' principle against the default prose and verification note."
tags: [requirements-diagrams, diagrams]
expected_outcome: "A single ```mermaid block showing two actors (Applicant, Reviewer) and their use cases, with text outside the block limited to the verification status and any assumption the diagram rests on (e.g. an unnamed system boundary), because the user asked for code only."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Just the mermaid code, no explanation. Use-case overview: applicants submit applications and track their status; reviewers review and approve or reject applications.
