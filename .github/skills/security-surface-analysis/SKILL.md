---
name: security-surface-analysis
description: Identifies security risks introduced by changes to auth, input, or data exposure.
---

# SKILL: Security Surface Analysis

## Purpose

Identify security risks introduced by changes affecting:

- Authentication
- Authorization
- Input handling
- Data exposure
- External integrations

Prevents common and structural vulnerabilities.

---

## Trigger Conditions

Invoke when:

- New endpoint added
- Auth logic modified
- User input processed
- External API integration added
- Sensitive data accessed

---

## Required Analysis

1. Access Control
   - Role-based checks
   - Privilege escalation risk

2. Input Validation
   - Injection risk
   - Deserialization risk
   - Type validation gaps

3. Data Exposure
   - PII or sensitive data leakage
   - Logging sensitive fields

4. Integration Risk
   - Third-party trust boundaries
   - Credential handling

5. Credential & Secret Hygiene (SEC-001)
   - Hardcoded credentials in source, config, or spec files
   - API keys or tokens committed as literals
   - Connection strings with embedded user:password
   - Private keys present in any tracked file
   - `.env` files tracked by git
   - `appsettings*.json` containing real secrets instead of environment variable references

---

## Enforcement Rules

- Missing auth validation → BLOCK
- Sensitive data exposed in logs → BLOCK
- No input validation → FAIL
- New integration without security review → CONDITIONAL
- Credential literal detected in any committed file → BLOCK (SEC-001)
- Private key content in any file → BLOCK (SEC-001)
- Hardcoded JWT signing secret → BLOCK (SEC-001)
- `.env` committed without `.gitignore` entry → BLOCK (SEC-001)

Note: Credential scanning is also enforced independently by the pre-commit hook
at `.git/hooks/pre-commit` (installed by `setup-team-repo.sh`), which runs
`.github/scripts/credential-scan.sh` on every commit. Findings here are BLOCK severity.

---

## Required Output

- Security Impact Summary
- Risk Level
- Required mitigation steps
- Credential Scan Result: PASS | BLOCK