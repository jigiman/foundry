---
name: pii-detection
description: Detects personally identifiable information (PII) committed to source code, spec artifacts, and AI-generated outputs. Mandatory governance gate for all specs in regulated environments.
---

# SKILL: PII Detection

## Purpose

Prevent personally identifiable information (PII) from being committed to the repository
in source code, spec documents, test data, configuration files, or AI-generated artifacts.

This skill targets **general PII** applicable to any system. For healthcare-specific PHI,
this skill works in conjunction with `patient-data-privacy-consent`.

---

## PII Categories Covered

| Category | Examples |
|---|---|
| Full names | "John Smith", first + last name combinations |
| Email addresses | `user@domain.com` patterns |
| Phone numbers | `+1-555-123-4567`, `(555) 123-4567`, `5551234567` |
| National IDs | US SSN `123-45-6789`, UK NI number, Australian TFN |
| Passport / ID numbers | Alphanumeric patterns matching common national formats |
| Date of birth | `DOB: 1985-03-15`, `born: March 15, 1985` |
| Physical addresses | Street address with number + street name + city |
| IP addresses (user-linked) | Public IPv4/IPv6 in logs, test data, or configs |
| Financial account numbers | Credit card `4xxx-xxxx-xxxx-xxxx`, IBAN, bank account |
| Biometric data references | Face ID tokens, fingerprint hash values |
| Device identifiers | IMEI, MAC address in user-linked context |
| Geolocation (precise) | GPS coordinates in user-linked records |

---

## Trigger Conditions

**Always mandatory** when any of the following apply:

- `compliance.regulated: true` in `prism.config.yaml`
- `compliance.frameworks` includes `HIPAA`, `GDPR`, `CCPA`, `SOC2`, or `PCI-DSS`
- `compliance.data_classification` includes `PHI`, `PII`, `Sensitive`, or `Confidential`
- Spec involves user-facing features, data storage, or external integrations

Otherwise: **CONDITIONAL** — invoke when implementation summary references user data.

---

## Required Analysis

### 1. Source Code Scan

Scan all source files referenced by the spec for PII patterns that should not be hardcoded:

- Hardcoded test data with real-person profiles
- Real email addresses or phone numbers in constants or default values
- User-linked IDs embedded as literals in business logic

### 2. Spec Artifact Scan

Scan all files under `specs/<spec-id>/`:

- PRD examples and user stories with real personal data
- QA test scenarios using real user records
- Implementation summaries referencing real individuals
- Governance artifacts with embedded PII in examples

### 3. AI-Generated Output Review

AI models commonly produce realistic-looking PII in examples and test data. Review:

- Named individuals used as examples (e.g., "John Doe, john@example.com, SSN 123-45-6789")
- Realistic-looking phone numbers and SSNs in code snippets
- Email addresses that could belong to real people (non-example.com domains)
- Addresses that match real street addresses

### 4. Test Data Qualification

For PII found in test data, determine whether it is:

- **Real data** — data sourced from or resembling real individuals → BLOCK
- **Synthetic / generated** — clearly artificial (e.g., `user@example.com`, `555-000-0001`) → PASS
- **Ambiguous** — could be real but unconfirmed → FAIL (flag for human verification)

### 5. Logging and Observability Review

Check that PII is not captured in:

- Log statements that output user-provided values without masking
- Error messages that echo back request payloads
- Metrics labels or trace attributes with user identifiers

---

## Enforcement Rules

| Finding | Severity | Notes |
|---|---|---|
| Real PII committed in any file | BLOCK | Applies to source, specs, test data |
| Real PII in AI-generated artifact | BLOCK | AI output does not reduce severity |
| Ambiguous PII (could be real) without qualification | FAIL | Human must confirm or replace |
| PII in test data with no synthetic-data annotation | FAIL | Must be replaced with synthetic data |
| PII logged without masking | FAIL | Masking required |
| `compliance.regulated: true` + any PII finding | Escalate to BLOCK | No CONDITIONAL acceptance permitted |
| PHI in non-healthcare-designated field | BLOCK | Cross-skill: also triggers patient-data-privacy-consent |

---

## Safe Patterns (Exemptions)

| Pattern | Reason |
|---|---|
| `user@example.com` | IANA-reserved test domain |
| `test@test.com`, `noreply@example.org` | Commonly accepted test addresses |
| `555-000-0001` through `555-000-9999` | Fictional US phone numbers (NANP reserved) |
| `123 Main St, Anytown, CA 00000` | Clearly fictional address |
| `John Doe`, `Jane Smith` | Commonly accepted as synthetic — acceptable only with explicit note |
| `SSN: 000-00-0000` | All-zero SSN is invalid — clearly fictional |
| Faker/Bogus library output annotated in code | Explicitly synthetic |

---

## Required Output

**File:** `specs/<spec-id>/governance/policy-results/pii-detection.md`

```
# PII Detection Result (PII-001)

**Scan Date:** <ISO-8601 date>
**Spec:** <spec-id>
**Overall Status:** PASS | BLOCK | FAIL | CONDITIONAL

## Source Code PII Scan

| File | PII Type | Value (redacted) | Severity | Disposition |
|------|----------|-----------------|----------|-------------|
| ...  | ...      | ...             | ...      | Real / Synthetic / Ambiguous |

## Spec Artifact PII Scan

| File | PII Type | Value (redacted) | Severity | Disposition |
|------|----------|-----------------|----------|-------------|

## AI-Generated Output Review

- Artifacts reviewed: <count>
- Realistic-looking PII patterns: <list or "None">
- Action taken: <Replaced with synthetic / Flagged / None required>

## Test Data Qualification

- Real data found in test files: Yes / No
- Synthetic data confirmed: Yes / No
- Ambiguous records requiring human review: <count>

## Logging and Observability

- PII logged without masking: Yes / No
- Findings: <list or "None">

## Summary

- Total BLOCK findings: <n>
- Total FAIL findings: <n>
- Compliance context: <HIPAA | GDPR | CCPA | N/A>
- Merge eligibility: BLOCKED | CLEAR | CONDITIONAL
```
