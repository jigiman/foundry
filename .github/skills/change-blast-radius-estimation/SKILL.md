---
name: change-blast-radius-estimation
description: Estimates operational and user-facing impact of a change.
---

# SKILL: Change Blast Radius Estimation

## Purpose

Estimate operational and user-facing impact of a change.

Goes beyond structural dependency mapping to assess real-world exposure.

---

## Trigger Conditions

Invoke when:

- Multi-module changes occur
- Public endpoints modified
- Shared components updated
- Deployment complexity increases

---

## Required Analysis

1. Technical Impact
   - Number of modules affected
   - Contract boundaries crossed

2. User Surface Area
   - User-facing features impacted
   - Internal admin tools impacted

3. Deployment Complexity
   - Requires data migration?
   - Requires coordinated deploy?

4. Rollback Difficulty
   - Reversible?
   - Data-loss risk?

---

## Enforcement Rules

- High blast radius without mitigation → BLOCK
- Cross-boundary change without rollout plan → FAIL
- High user surface impact → Escalate to Deep Ralph

---

## Required Output

- Blast Radius Level: LOW | MEDIUM | HIGH
- Impact Summary
- Escalation Recommendation