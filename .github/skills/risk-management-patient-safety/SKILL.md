---
name: risk-management-patient-safety
description: Ensures risks to patient safety are proactively identified, assessed, and mitigated throughout the software development lifecycle in healthcare environments.
---

# SKILL: Risk Management for Patient Safety

## Purpose

Proactively identify, assess, and mitigate risks to patient safety arising from software design, implementation, deployment, or use in healthcare settings.

---

## Trigger Conditions

Invoke when:
- Designing or modifying features that impact clinical care
- Integrating with medical devices or clinical systems
- Deploying to production in healthcare environments
- Incident or near-miss reports involving software

---

## Required Analysis

1. Identify Safety-Critical Functions
   - Features or workflows that could impact patient outcomes
   - Interfaces with clinical decision support or automation

2. Evaluate:
   - Failure modes and effects (FMEA)
   - Hazard analysis and risk controls
   - User error potential and mitigations
   - Incident detection and response readiness

3. Identify Safety Risks
   - Unmitigated hazards or failure modes
   - Gaps in risk controls or monitoring
   - Insufficient user training or documentation

---

## Enforcement Rules

- Unmitigated high-severity risk → BLOCK
- Missing hazard or failure mode analysis → FAIL
- Incomplete risk documentation or controls → FLAG
- Lack of incident response plan → CONDITIONAL

---

## Required Output

- Patient Safety Risk Level
- Hazard and Failure Mode Analysis
- Risk Control and Mitigation Plan
- Incident Response and Training Summary
