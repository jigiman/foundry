---
name: audit-logging-traceability
description: Ensures all critical actions and data accesses are auditable and traceable, supporting compliance, security, and incident response in healthcare systems.
---

# SKILL: Audit Logging & Traceability

## Purpose

Provide comprehensive, tamper-evident audit trails for all critical actions, data accesses, and system changes to support compliance, security, and investigations.

---

## Trigger Conditions

Invoke when:
- Handling PHI or regulated data
- Implementing or modifying logging mechanisms
- Deploying to production or regulated environments
- Responding to incidents or compliance reviews

---

## Required Analysis

1. Identify Audit Requirements
   - Regulatory and organizational logging mandates
   - Critical actions and data access points

2. Evaluate:
   - Completeness and accuracy of logs
   - Tamper-evidence and retention policies
   - Access controls for audit data
   - Log review and alerting mechanisms

3. Identify Traceability Risks
   - Missing or incomplete audit trails
   - Inadequate log protection or retention
   - Gaps in incident response coverage

---

## Enforcement Rules

- Missing audit logs for critical actions → BLOCK
- Logs not tamper-evident or protected → FAIL
- Incomplete log retention or review → FLAG
- Lack of traceability for PHI access → CONDITIONAL

---

## Required Output

- Audit/Traceability Risk Level
- Audit Log Coverage Map
- Log Retention and Protection Evidence
- Incident Response Readiness Summary
