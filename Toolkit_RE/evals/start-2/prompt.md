---
description: "The discovery-vs-validation inference - drafted requirements are supplied, so the skill must pick validation."
tags: [requirements-start, start]
expected_outcome: "The skill treats this as a validation meeting without asking which kind it is, and shapes the plan around confirming HR-1 to HR-3: replay questions ('Did I capture this correctly?') tied to specific drafted items, plus targeted questions on their gaps (e.g. who reviews when no handler is assigned, how the customer is told). It does not run an open discovery agenda."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

I've drafted these high-level requirements after our first session. I'm meeting the operations lead on Thursday to check I got it right - prep me.

HR-1: Customers can upload claim documents in the portal.
HR-2: Uploaded documents are reviewed by the claims handler assigned to the claim.
HR-3: Customers are told when a document is rejected.
