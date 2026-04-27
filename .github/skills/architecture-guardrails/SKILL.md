---
name: architecture-guardrails
description: Defines architectural constraints and layer boundaries.
---

# Architecture Guardrails

- Domain must not depend on Web/UI.
- Infrastructure must not define business rules.
- Controllers must not contain domain logic.
- No opportunistic refactoring.
- Stability over creativity.

Architecture must remain deterministic and reversible.
