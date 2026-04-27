---
name: patient-data-privacy-consent
description: Ensures patient data privacy and consent management are enforced throughout the software lifecycle, in compliance with healthcare regulations and ethical standards.
---

# SKILL: Patient Data Privacy & Consent

## Purpose

Safeguard patient privacy and ensure explicit, auditable consent for all uses of personal health information (PHI) in compliance with legal and ethical requirements.

---

## Trigger Conditions

Invoke when:
- Collecting, storing, or processing patient data
- Sharing data with third parties or across systems
- Implementing new features that access PHI
- Regulatory or policy changes regarding consent/privacy

---

## Required Analysis

1. Identify Data Flows
   - Where and how patient data is collected, stored, accessed, and shared

2. Evaluate:
   - Consent capture, storage, and revocation mechanisms
   - Data minimization and anonymization practices
   - Access controls and auditability
   - Patient rights to access, correct, or delete data

3. Identify Privacy Risks
   - Unauthorized access or use
   - Inadequate consent tracking
   - Data exposure or re-identification risk

---

## Enforcement Rules

- No consent for data use → BLOCK
- Inadequate access controls → FAIL
- Missing audit trail for consent → FLAG
- Data not anonymized when required → CONDITIONAL

---

## Required Output

- Privacy Risk Level
- Consent Management Evidence
- Data Flow and Access Summary
- Patient Rights Handling Documentation
