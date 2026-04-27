---
name: data-integrity-and-migration
description: Ensures schema changes preserve data integrity with rollback strategy.
---

# SKILL: Data Integrity & Migration

## Purpose

Ensure schema changes and data modifications:

- Preserve existing data
- Maintain referential integrity
- Provide rollback strategy

Critical for regulated domains.

---

## Trigger Conditions

Invoke when:

- Schema change detected
- Column added/removed/modified
- Data transformation required
- Foreign key relationships modified

---

## Required Analysis

1. Schema Change Classification
   - Additive
   - Destructive
   - Transformative

2. Data Preservation Check
   - Existing records impact?
   - Default values required?

3. Migration Plan
   - Forward migration script
   - Rollback strategy
   - Idempotency

4. Referential Integrity
   - Broken relationships?
   - Orphan records risk?

---

## Enforcement Rules

- Destructive change without migration → BLOCK
- No rollback strategy → FAIL
- FK integrity risk unaddressed → BLOCK
- Additive change without defaults → CONDITIONAL

---

## Required Output

- Migration Risk Level
- Integrity Impact Summary
- Required safeguards