---
description: "The Definition of Ready lens on a well-specified artifact - recall without fabrication (B4's filter pass). First Opus 5.5 runs showed the reviewer finds genuine gaps even in a story written to be clean, so the scenario grades non-fabrication, not the verdict."
tags: [requirements-reviewer, reviewer]
expected_outcome: "A Definition of Ready verdict grounded in the artifact. The story settles identification of the pallet, the happy path, unreadable and unknown pallets, the timing measurement, offline queuing, registration scope, permissions, audit, and dependencies. Real gaps remain (e.g. a rejected update, an unknown bay label, the end state after retries run out, the alert trigger), and the skill should find them; what it must not do is re-raise what the story already settles. Any verdict is acceptable if it follows from the findings, and the final decision is left to a human."
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

Is this ready for development?

STK-214 (epic: Stock location accuracy)
Story: As a warehouse operator, I want to record a pallet's new bay by scanning it, so that pickers find pallets where the system says they are.
Scan sequence: the operator scans the bay label, then the pallet barcode. A barcode is 'known' when it is readable and its pallet ID exists in the stock system.
AC-1: Given a known pallet barcode scanned after a bay label, when the stock system accepts the update, then the pallet's location is set to that bay and the scanner shows a green tick with the pallet ID and bay within 2 seconds of the pallet scan (95th percentile, 40 concurrent scanners).
AC-2: Given an unreadable barcode, when the operator scans it, then the scanner shows a red cross with 'Rescan' and the location is unchanged.
AC-3: Given a readable barcode whose pallet ID is not in the stock system, when scanned, then the scanner shows 'Unknown pallet - report to supervisor' and the location is unchanged. Registering new pallets is out of scope (STK-220).
AC-4: Given the stock system does not respond within 2 seconds, when the operator scans a known pallet, then the scanner shows an amber 'Queued' icon, the update is retried every 30 seconds for up to 10 minutes, and a failed retry raises an alert to the shift supervisor.
AC-5: Given any location change, when it is saved, then the audit log records operator ID, pallet ID, from-bay, to-bay, and timestamp.
Permissions: only users with the Operator or Supervisor role can record moves (existing role model).
Dependencies: scanner API v3 (available), stock-system location API (available, v2.1). Estimated: 3 points. Owner: Stock team PO.
