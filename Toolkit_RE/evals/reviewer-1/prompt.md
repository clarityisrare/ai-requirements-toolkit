---
description: "Step 1's default-purpose branch, the Step 3 two-pass sweep, the six-column table, quoting, and confidence labels."
tags: [requirements-reviewer, reviewer]
expected_outcome: "With no purpose named, the skill reviews for general quality and ambiguity and says so in one line, without asking first. It returns one table with the six columns # / Finding / Type / Risk / Suggested improvement / Severity, most severe first. Findings quote the flagged wording ('admins', 'quickly', 'appropriately', 'informed'). Absence-based findings (no undo/retention rule, no audit of deletions, no confirmation step) carry a confidence label such as Missing Evidence or Inferred. Questions only a stakeholder can answer are listed separately and not answered."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

can you look at this one?

REQ-112 - The system shall allow admins to delete user accounts quickly. Deleted data should be removed appropriately and users should be informed.
