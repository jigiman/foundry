---
name: testability-design
description: Ensures new code is structured to support unit testing, mocking, and deterministic validation.
---

# SKILL: Testability Design

## Purpose

Ensure new or modified code is structured to support:

- Unit testing
- Integration testing
- Mocking
- Deterministic validation

Prevents tightly coupled, untestable code.

---

## Trigger Conditions

Invoke when:

- New service introduced
- Core logic modified
- External dependency added
- Complex branching introduced

---

## Required Analysis

1. Separation of Concerns
   - Business logic isolated?
   - Infrastructure decoupled?

2. Dependency Injection
   - Hard-coded dependencies?
   - Static/global state?

3. Side Effects
   - Hidden IO?
   - Implicit external calls?

4. Determinism
   - Randomness controlled?
   - Time dependencies abstracted?

---

## Enforcement Rules

- Hard-coded external dependency → FAIL
- Global mutable state → BLOCK
- Hidden side effects → CONDITIONAL
- Non-deterministic logic without abstraction → FLAG

---

## Required Output

- Testability Score
- Structural Weaknesses
- Required refactoring (if any)