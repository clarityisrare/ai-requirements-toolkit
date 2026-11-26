---
description: "Workflow step 1's minor-gap branch - draw what is known, list the gap."
tags: [requirements-diagrams, diagrams]
expected_outcome: "A context diagram with the portal at the center, Customers and Brokers as actors, and the Policy Admin System and email service as external systems with directional flows. The unconfirmed Finance feed is not drawn as a confirmed integration; it is listed in one line under the diagram as an open gap (or drawn clearly marked as unconfirmed)."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Context diagram for our claims portal: customers and brokers use it; it pulls policy data from the Policy Admin System and sends emails through our email service. Not sure yet whether Finance gets a feed from it.
