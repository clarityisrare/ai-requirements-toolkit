---
description: "Type inference without asking, rebuilding from the reference, the render-verification statement, and the no-unasked-second-view rule."
tags: [requirements-diagrams, diagrams]
expected_outcome: "The skill infers a state machine (statuses for developers) without asking, names that choice in one line, and returns a stateDiagram-v2 in a ```mermaid block containing exactly Draft, Submitted, Approved, Rejected, Paid and the stated transitions. It says whether the diagram was machine-verified or only reviewed, and does not draw a second diagram unasked."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Our expense claims go Draft -> Submitted -> Approved or Rejected. Rejected claims can be resubmitted. Approved ones get Paid. The developers need to see the statuses.
