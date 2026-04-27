---
name: secret-detection
description: Scans all repository artifacts — source code, specs, configs, and AI-generated outputs — for committed secrets, tokens, and credential literals as a mandatory governance gate.
---

# SKILL: Secret Detection

## Purpose

Enforce runtime detection of secrets, tokens, API keys, and credential literals
across all committed files during the governance pipeline phase.

This skill is **distinct from SEC-001 (pre-commit credential scan)**:

| Scope | SEC-001 (pre-commit) | SEC-002 (this skill) |
|---|---|---|
| When | Before each git commit | During Governance phase |
| What | Staged files only | Full repository scan |
| Who enforces | Pre-commit hook | Governance Agent |
| Blocks | Individual commit | Entire spec pipeline merge |
| Covers AI outputs | No | Yes — spec artifacts, implementation summaries, generated code |

---

## Trigger Conditions

**Always mandatory.** No trigger condition required.

Invoke on every governance execution pass without exception.

---

## Required Analysis

### 1. Hardcoded Credential Patterns

Scan all files in `specs/<spec-id>/` and any source files referenced by the spec for:

| Category | Patterns |
|---|---|
| Passwords | `password=`, `passwd=`, `pwd=` followed by a non-placeholder literal |
| API Keys | `api_key`, `apikey`, `api-key`, `x-api-key` with literal value ≥ 8 chars |
| Tokens | `access_token`, `refresh_token`, `bearer ` + long literal |
| Secrets | `client_secret`, `app_secret`, `signing_key`, `jwt_secret` with literal values |
| Connection Strings | `mongodb+srv://user:`, `postgresql://user:`, `Server=...;Password=` |
| Private Keys | PEM key header blocks (RSA, EC, OPENSSH, generic private key) |
| Cloud Credentials | AWS `AKIA[0-9A-Z]{16}`, Azure SAS tokens, GCP service account JSON |
| SMTP Credentials | `smtp.password=`, `mail.password=` with literal values |

### 2. AI-Generated Output Review

Specifically inspect AI-generated artifacts for patterns that AI models commonly hallucinate
or copy from training corpora:

- Example credentials that appear realistic (e.g., `secret: "aBcD1234XyZ9"`)
- Placeholder values that look like real secrets rather than using `${ENV_VAR}` syntax
- Hardcoded values in implementation summaries or code snippets inside spec files
- JWT signing secrets embedded in configuration code blocks

### 3. Environment Variable Bypass Check

Confirm that any credential-like value is:

- An environment variable reference: `${VAR_NAME}` or `$VAR_NAME`
- A configuration key reference: `{{ secrets.KEY_NAME }}`
- A named placeholder: `REPLACE_ME`, `<your-secret>`, `[INSERT_VALUE]`

If a value does not match one of the above safe patterns → treat as a potential literal.

### 4. Exemption Verification

Apply exemptions defined in `credential-scanning.md` (SEC-001):
- `*.example`, `*.sample`, `*.template` files with obvious placeholders
- Test files using `fake-test-secret` or similar explicit test strings
- Empty string values: `"password": ""`

---

## Enforcement Rules

| Finding | Severity | Action |
|---|---|---|
| Real credential literal in any spec artifact | BLOCK | No exemption — merge blocked unconditionally |
| Real credential literal in referenced source file | BLOCK | No exemption |
| Private key content in any file | BLOCK | No exemption |
| AI-generated realistic-looking credential | BLOCK | Treat as real until explicitly confirmed as placeholder |
| Missing `${ENV_VAR}` pattern where credential expected | FAIL | Flag for dev remediation |
| `.env` file tracked in referenced paths | BLOCK | No exemption |

SEC-002 BLOCK overrides all other governance statuses. A BLOCK here is unconditional.

---

## Required Output

**File:** `specs/<spec-id>/governance/policy-results/secret-detection.md`

```
# Secret Detection Result (SEC-002)

**Scan Date:** <ISO-8601 date>
**Spec:** <spec-id>
**Overall Status:** PASS | BLOCK | FAIL

## Findings

| File | Pattern Detected | Category | Severity | Exemption Applied |
|------|-----------------|----------|----------|-------------------|
| ...  | ...             | ...      | ...      | Yes / No          |

## AI-Generated Output Review

- Files reviewed: <count>
- Patterns flagged: <count>
- Realistic-looking credential patterns: <list or "None">

## Environment Variable Compliance

- Credential-like values using safe references: <count>
- Credential-like values NOT using safe references (flagged): <count>

## Summary

- Total BLOCK findings: <n>
- Total FAIL findings: <n>
- Merge eligibility: BLOCKED | CLEAR
```
