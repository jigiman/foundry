---
name: performance-impact-evaluation
description: Assesses performance implications of changes on critical paths.
---

# SKILL: Performance Impact Evaluation

## Purpose

Assess performance implications of changes affecting:

- Critical paths
- Data access patterns
- High-frequency APIs
- Background jobs

Prevents hidden latency and scalability regressions.

---

## Trigger Conditions

Invoke when:

- Query logic modified
- Loops introduced over collections
- New joins or aggregations added
- New external calls added
- High-traffic endpoint modified

---

## Required Analysis

1. Identify Hot Paths
   - User-facing endpoints
   - High-volume jobs
   - Core service logic

2. Evaluate:
   - Time complexity changes
   - Database query efficiency
   - N+1 risk
   - Memory allocation impact
   - Blocking vs async behavior

3. Identify Scaling Risk
   - Does complexity grow with data size?
   - Does latency stack across dependencies?

---

## Enforcement Rules

- O(n²) or worse on hot path → BLOCK
- Unbounded data scan → FAIL
- Added external call in hot path → CONDITIONAL
- Performance assumptions undocumented → FLAG

---

## Required Output

- Performance Risk Level
- Hot Path Impact Summary
- Recommended escalation (if needed)