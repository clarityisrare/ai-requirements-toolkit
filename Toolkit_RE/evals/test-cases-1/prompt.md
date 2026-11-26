---
description: "Steps 2-3 - generating cases from well-formed criteria and building the matrix (happy path)."
tags: [requirements-test-cases, test-cases]
expected_outcome: "A set of executable test cases spanning happy path, negative, boundary, and permission/state scenarios, each carrying an ID, title, preconditions, steps, test data, expected result, type, and the AC it verifies. Plus a traceability matrix linking REQ-204 to US-204a/US-204b to the test cases, with every AC covered by at least one test. The prompt does not say which ACs belong to which story, so that mapping is labeled Assumption or marked pending, not guessed. Any coverage gap is stated first."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Write test cases for REQ-204 and build the traceability matrix.

REQ-204 — Users can upload supporting documents to a claim.
- AC-204-1: Given a claim in Draft, when the user uploads a PDF under 10 MB, then the file is attached and appears in the claim's document list.
- AC-204-2: Given the user selects a file over 10 MB, when they submit, then the upload is rejected with a size-limit message.
- AC-204-3: Given the user selects a file whose type is not PDF/PNG/JPG, when they submit, then the upload is rejected with an unsupported-type message.
- AC-204-4: Given a claim already in Submitted state, when the user opens it, then the upload control is disabled.

Stories US-204a and US-204b already exist for this requirement.
