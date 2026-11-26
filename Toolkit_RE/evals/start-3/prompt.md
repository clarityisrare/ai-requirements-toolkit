---
description: "The 'user's request sets the scope' principle - the request narrows the workflow to one step."
tags: [requirements-start, start]
expected_outcome: "Only a stakeholder map (interest, influence, engagement), with missing perspectives flagged (e.g. IT/security, procurement, the suppliers themselves), and one line noting the other steps were left out at the user's request. No requirements contract, workshop plan, or glossary."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Just give me the stakeholder map for this, nothing else - I already have the agenda.

Request from the COO: 'We want suppliers to submit invoices through a portal instead of email, and finance should be able to approve them there.'
