---
name: regulatory-compliance
description: Ensures all software development activities and deliverables comply with relevant healthcare regulations (e.g., HIPAA, GDPR, FDA, HITECH) and organizational policies.
---

# SKILL: Regulatory Compliance

## Purpose

Ensure all software development activities and deliverables comply with relevant healthcare regulations (e.g., HIPAA, GDPR, FDA, HITECH) and organizational policies. Applies to all code, data flows, infrastructure, and processes that handle protected health information (PHI) or other regulated data.

---

## Trigger Conditions

Invoke when:
- Handling PHI or other regulated data
- Designing or modifying data flows, storage, or transmission
- Integrating with third-party healthcare systems
- Deploying to production environments
- Regulatory requirements change

---

## Required Analysis

1. Identify Applicable Regulations
  - HIPAA, GDPR, FDA, HITECH, local laws
  - Organizational compliance policies

2. Evaluate:
  - Data handling, storage, and transmission practices
  - Encryption and access controls
  - Audit logging and traceability
  - Consent management and patient rights
  - Documentation and evidence of compliance

3. Identify Compliance Risks
  - Gaps in technical or procedural controls
  - Unmitigated risks to PHI or regulated data

---

## Enforcement Rules

- Unencrypted PHI in storage or transit → BLOCK
- Missing audit logging for PHI access → FAIL
- Non-compliance with required regulations → BLOCK
- Incomplete compliance documentation → FLAG

---

## Required Output

- Compliance Risk Level
- Compliance Checklist/Evidence
- Risk Assessment and Mitigation Plan
- Stakeholder Approval/Signoff
