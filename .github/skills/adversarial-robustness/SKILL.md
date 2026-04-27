---
name: adversarial-robustness
description: Assesses code and models for resilience against adversarial inputs or attacks, ensuring reliability and safety in healthcare AI systems.
---

# SKILL: Adversarial Robustness

## Purpose

Ensure AI models and code are resilient to adversarial inputs, attacks, or manipulations that could compromise safety, security, or reliability.

---

## Trigger Conditions

Invoke when:
- Integrating or updating AI/ML models
- Handling untrusted or user-supplied input
- Deploying to production or exposed environments
- Security or safety reviews

---

## Required Analysis

1. Identify Attack Surfaces
   - Input channels, APIs, and model endpoints

2. Evaluate:
   - Susceptibility to adversarial examples or attacks
   - Input validation and sanitization
   - Defensive techniques (e.g., adversarial training, input filtering)
   - Monitoring for abnormal or malicious activity

3. Identify Robustness Risks
   - Unmitigated attack vectors
   - Lack of input validation or monitoring
   - Inadequate documentation of defenses

---

## Enforcement Rules

- Known adversarial vulnerability → BLOCK
- No input validation or sanitization → FAIL
- Missing monitoring or defense documentation → FLAG
- Incomplete review of attack surfaces → CONDITIONAL

---

## Required Output

- Adversarial Risk Level
- Attack Surface and Defense Summary
- Validation and Monitoring Evidence
- Incident Response Plan
