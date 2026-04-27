---
name: data-provenance-lineage
description: Tracks the origin, transformations, and usage of data used in AI code generation and model training, supporting transparency and compliance.
---

# SKILL: Data Provenance & Lineage

## Purpose

Ensure the origin, transformations, and usage of data used in AI code generation and model training are tracked and documented for transparency, reproducibility, and compliance.

---

## Trigger Conditions

Invoke when:
- Collecting or ingesting new data sources
- Training or updating AI/ML models
- Sharing or exporting data for external use
- Regulatory or audit requests for data lineage

---

## Required Analysis

1. Identify Data Sources and Flows
   - Origin, ownership, and licensing of data
   - Data movement and transformation steps

2. Evaluate:
   - Completeness and accuracy of lineage tracking
   - Documentation of data transformations and usage
   - Controls for data integrity and reproducibility
   - Accessibility of lineage information for audits

3. Identify Lineage Risks
   - Missing or incomplete provenance records
   - Untracked or undocumented data transformations
   - Gaps in auditability or reproducibility

---

## Enforcement Rules

- No provenance tracking for training data → BLOCK
- Incomplete documentation of data flows → FAIL
- Missing controls for data integrity → FLAG
- Inaccessible lineage information for audits → CONDITIONAL

---

## Required Output

- Data Lineage Risk Level
- Provenance and Transformation Documentation
- Data Integrity Controls Summary
- Audit/Review Evidence
