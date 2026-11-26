---
description: "Steps 3-4 - naming both gap kinds (an untestable criterion and a requirement with no test) and leading with the gaps."
tags: [requirements-test-cases, test-cases]
expected_outcome: "A concrete test case for AC-310-1; AC-310-2 flagged as untestable/subjective as written (needs a measurable rewrite) rather than turned into a vague test; and REQ-311 flagged as a coverage hole - a requirement with no acceptance criterion and therefore no test. The two gaps lead the response."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Turn these into test cases and give me the coverage matrix.

REQ-310 - Search results:
- AC-310-1: Given the results page, when the user sorts by date, then results are ordered newest-first.
- AC-310-2: The search experience should feel fast and intuitive.

REQ-311 - The system must log every search query for audit. (No acceptance criteria written for this one yet.)
