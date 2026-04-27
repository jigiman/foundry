---
name: bias-fairness-assessment
description: Evaluates AI-generated code and model outputs for potential bias, discrimination, or unfair treatment, especially in clinical or patient-facing features.
---

# SKILL: Bias & Fairness Assessment

## Purpose

Ensure AI-generated code and models do not introduce or perpetuate bias, discrimination, or unfair treatment, particularly in healthcare and patient-facing applications.

---

## Trigger Conditions

Invoke when:
- Integrating or updating AI/ML models
- Deploying features that impact patient care or outcomes
- Handling sensitive attributes (e.g., race, gender, age)
- Regulatory or stakeholder requests for fairness review

---

## Required Analysis

1. Identify Sensitive Use Cases
   - Features or models affecting clinical decisions or patient access

2. Evaluate:
   - Training data representativeness and balance
   - Model outputs for disparate impact
   - Code logic for explicit or implicit bias
   - Fairness metrics and thresholds

3. Identify Bias Risks
   - Disparate impact on protected groups
   - Unjustified or unexplained differences in outcomes
   - Lack of fairness testing or documentation

---

## Enforcement Rules

- Evidence of disparate impact → BLOCK
- Unexplained outcome differences → FAIL
- Missing fairness testing or documentation → FLAG
- Incomplete review of sensitive features → CONDITIONAL

---

## Required Output

- Bias/Fairness Risk Level
- Fairness Testing Results
- Documentation of Mitigations
- Stakeholder Review Summary
