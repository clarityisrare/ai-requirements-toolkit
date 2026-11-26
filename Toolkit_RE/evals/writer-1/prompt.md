---
description: "Steps 2-4 - pattern use, killing vague words, and not copying the pattern's example values as facts."
tags: [requirements-writer, writer]
expected_outcome: "Functional requirements and Given/When/Then acceptance criteria shaped by the document-upload pattern (file validation, scanning, visibility, metadata), tailored to claims, customers, and handlers. 'Quickly' and 'securely' are either turned into measurable targets marked as Assumption or listed as Open Questions - never given an invented number as fact. ACs cover happy path, negative, boundary, and permission cases. Source, confidence, and Open Questions are recorded."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Write requirements and acceptance criteria for this: customers should be able to upload supporting documents to their insurance claim quickly and securely. Claims handlers review them.
