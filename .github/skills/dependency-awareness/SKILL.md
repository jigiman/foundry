---
name: dependency-awareness
description: Ensures changes account for upstream and downstream dependencies.
---

# SKILL: Dependency Awareness

## Purpose
Ensure that all changes account for upstream and downstream dependencies 
before implementation, review, or release approval.

This skill prevents hidden ripple effects, regression risks, and partial fixes.

---

## When This Skill Must Be Invoked

- Any change touching:
  - Public interfaces
  - Shared libraries
  - Domain models
  - API contracts
  - Database schema
  - Cross-module references
- Multi-file modifications
- Refactors affecting core services

---

## Required Analysis Steps

1. Identify Modified Units
   - Files
   - Classes
   - Interfaces
   - Schemas
   - Contracts

2. Identify Direct Dependencies
   - Imports
   - Service registrations
   - API consumers
   - DTO usage
   - Database references

3. Identify Indirect Dependencies
   - Derived classes
   - Shared abstractions
   - Cross-boundary consumers
   - Background workers
   - Tests

4. Dependency Risk Categorization
   - Isolated
   - Shared
   - Contract-boundary
   - Cross-layer
   - System-critical

---

## Enforcement Rules

- If dependency scope is "Shared" or higher:
  - Require regression impact note.
- If dependency scope is "Contract-boundary":
  - Require compatibility verification.
- If dependency scope is "System-critical":
  - Require Ralph Deep analysis.

Failure to perform dependency mapping blocks approval.