---
name: healthcare-data-standards
description: Ensures healthcare data is modeled, exchanged, and validated using industry standards (e.g., HL7, FHIR, DICOM, LOINC, SNOMED CT) to support interoperability and compliance.
---

# SKILL: Healthcare Data Standards

## Purpose

Promote interoperability, data quality, and regulatory compliance by adopting and enforcing healthcare data standards in all software systems.

---

## Trigger Conditions

Invoke when:
- Designing or updating data models for healthcare information
- Integrating with external healthcare systems
- Implementing data exchange or reporting features
- Regulatory or standards updates (e.g., HL7, FHIR)

---

## Required Analysis

1. Identify Relevant Standards
   - HL7, FHIR, DICOM, LOINC, SNOMED CT, etc.
   - Local or organizational data standards

2. Evaluate:
   - Data model alignment with standards
   - Data mapping and transformation logic
   - Validation and conformance testing
   - Documentation of standard usage

3. Identify Standards Risks
   - Non-conformant data structures
   - Incomplete or incorrect mappings
   - Gaps in validation or documentation

---

## Enforcement Rules

- Non-conformant data model → BLOCK
- Missing or incorrect data mapping → FAIL
- Lack of validation or documentation → FLAG
- Outdated standards usage → CONDITIONAL

---

## Required Output

- Standards Conformance Level
- Data Model and Mapping Documentation
- Validation and Test Evidence
- Standards Update/Review Summary
