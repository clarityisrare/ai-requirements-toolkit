---
description: "Workflow step 1's structural-gap branch - asking is correct here."
tags: [requirements-diagrams, diagrams]
expected_outcome: "The participants and steps are unknown and would define the diagram's whole structure, so the skill asks for them (which components, which calls, sync or async, failure handling) instead of drawing a generic payment sequence with invented participants."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Draw a sequence diagram for how our system talks to the payment provider.
