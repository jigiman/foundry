---
name: clinical-workflow-integration
description: Ensures software solutions integrate seamlessly with clinical workflows, supporting usability, safety, and efficiency for healthcare professionals.
---

# SKILL: Clinical Workflow Integration

## Purpose

Align software features and processes with real-world clinical workflows to minimize disruption, reduce errors, and enhance user adoption in healthcare settings.

---

## Trigger Conditions

Invoke when:
- Designing or modifying user interfaces for clinicians
- Integrating with EHR/EMR or other clinical systems
- Automating or digitizing manual clinical processes
- Deploying new features to clinical environments

---

## Required Analysis

1. Map Clinical Workflows
   - Identify key user roles, tasks, and handoffs
   - Analyze current pain points and bottlenecks

2. Evaluate:
   - Usability and cognitive load
   - Alignment with clinical best practices
   - Impact on patient safety and care quality
   - Training and support needs

3. Identify Integration Risks
   - Workflow disruption or increased workload
   - Safety or compliance gaps
   - User resistance or training gaps

---

## Enforcement Rules

- Workflow disruption without mitigation → BLOCK
- Usability issues impacting safety → FAIL
- Lack of clinician input or validation → FLAG
- Incomplete workflow mapping → CONDITIONAL

---

## Required Output

- Workflow Integration Risk Level
- Clinical Workflow Mapping
- Usability and Safety Assessment
- Clinician Feedback Summary
