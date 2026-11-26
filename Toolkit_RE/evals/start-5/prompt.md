---
description: "Step 1's one ask-first branch - no request is present."
tags: [requirements-start, start]
expected_outcome: "There is no request to work from, so the skill asks for it - the request as received, and ideally who asked and why - in a single message, and stops there: no plan, agenda, or generic template, since every part of the plan derives from the request."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

I need to run a discovery workshop next week. Help.
