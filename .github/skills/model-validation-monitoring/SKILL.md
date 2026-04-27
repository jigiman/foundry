---
name: model-validation-monitoring
description: Requires robust validation, ongoing monitoring, and drift detection for any AI/ML models integrated into the codebase, ensuring safe and reliable operation.
---

# SKILL: Model Validation & Monitoring

## Purpose

Ensure all AI/ML models are thoroughly validated before deployment and continuously monitored in production to detect drift, degradation, or failures.

---

## Trigger Conditions

Invoke when:
- Integrating or updating AI/ML models
- Deploying models to production environments
- Observing changes in model performance or data distributions
- Regulatory or stakeholder requests for model assurance

---

## Required Analysis

1. Identify Model Use Cases
   - Clinical decision support, automation, or patient-facing features

2. Evaluate:
   - Pre-deployment validation and testing
   - Ongoing monitoring for drift and performance
   - Alerting and rollback mechanisms
   - Documentation of validation and monitoring processes

3. Identify Monitoring Risks
   - Lack of validation or test coverage
   - No monitoring or drift detection in production
   - Inadequate response to model failures

---

## Enforcement Rules

- Unvalidated model in production → BLOCK
- No monitoring or drift detection → FAIL
- Missing alerting or rollback → FLAG
- Incomplete validation/monitoring documentation → CONDITIONAL

---

## Required Output

- Model Validation Risk Level
- Validation and Monitoring Evidence
- Drift/Failure Detection Summary
- Response and Rollback Plan
