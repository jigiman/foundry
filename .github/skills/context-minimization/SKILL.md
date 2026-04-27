---
name: context-minimization
description: Reduces unnecessary context loading to minimize hallucination and token waste.
---

# SKILL: Context Minimization

## Purpose
Reduce unnecessary context loading to minimize hallucination, 
token waste, and cognitive noise.

Ensures reasoning remains focused and accurate.

---

## Context Categories

- Directly impacted files
- Related dependency files
- Spec / PRD reference
- Non-relevant historical context
- Unrelated modules

---

## Enforcement Rules

1. Load Only What Is Required
   - Do not ingest entire repository.
   - Do not include unrelated services.

2. Exclude:
   - Archived files
   - Unmodified modules
   - Deprecated components
   - Old conversation logs

3. Prioritize:
   - Interface definitions
   - Active domain models
   - Current spec references

---

## Red Flags

- Including more than 3 unrelated modules.
- Referencing outdated decisions.
- Broad architectural analysis for localized fix.

---

## Outcome

Every analysis or implementation must explicitly state:
- What context was included.
- Why it was necessary.

Unjustified context loading is considered inefficiency.