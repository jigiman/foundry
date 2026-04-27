---
name: explainability-transparency
description: Ensures AI-generated code and decisions are understandable, traceable, and well-documented, supporting trust and accountability in healthcare software.
---

# SKILL: Explainability & Transparency

## Purpose

Promote trust, accountability, and safe adoption of AI by ensuring that AI-generated code, recommendations, and decisions are understandable and traceable by humans.

---

## Trigger Conditions

Invoke when:
- Integrating AI-generated code or recommendations
- Deploying features with automated or opaque decision logic
- Reviewing or auditing AI-driven changes
- Regulatory or stakeholder requests for explainability

---

## Required Analysis

1. Identify Opaque Logic
   - AI-generated code, black-box models, or automated decisions

2. Evaluate:
   - Availability of human-readable explanations
   - Documentation of model logic, assumptions, and limitations
   - Traceability from output to input and rationale
   - Accessibility of explanations for end users and auditors

3. Identify Explainability Gaps
   - Unexplained or unjustified code changes
   - Insufficient documentation or rationale
   - Barriers to user or auditor understanding

---

## Enforcement Rules

- No explanation for AI-generated code → BLOCK
- Insufficient documentation of logic/assumptions → FAIL
- Lack of traceability from output to input → FLAG
- Explanations not accessible to users/auditors → CONDITIONAL

---

## Required Output

- Explainability Risk Level
- Human-Readable Explanations
- Documentation of Logic and Assumptions
- Traceability and Audit Evidence
