---
description: "The 'user's request sets the scope' principle plus the security-privacy lens - a narrowed review."
tags: [requirements-reviewer, reviewer]
expected_outcome: "Findings limited to security and privacy (e.g. authorization of whose statements can be downloaded, direct-link access without a session, PDF containing personal data, logging of downloads, retention on shared devices). No general INVEST, wording, or testability findings. One line notes the narrowed scope. The story is not rewritten."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Only check security and privacy on this story, nothing else please.

US-77: As a customer, I want to download my account statements as PDF so that I can file my taxes.
AC: Given I am logged in, when I click Download on a statement, then the PDF downloads.
