<!--
INSTRUCTION_ID: 30-architecture-rules
VERSION: 1.0.0
LAST_MODIFIED: 2026-03-01

Load Mode: MANUAL — reference explicitly via #file or agent Startup section
Do NOT add applyTo frontmatter. This file must NOT be auto-loaded.
-->
# Architecture & Code Rules

All code must follow established architecture and standards.

General rules:

- Respect existing layering and boundaries
- Avoid unnecessary abstraction or refactoring
- Prefer explicit, readable code over clever solutions
- Minimize blast radius of changes

AI must:

- Follow existing patterns unless explicitly told otherwise
- Avoid introducing new dependencies without justification
- Flag architectural violations instead of silently fixing them

If a request would violate architecture:

- Call it out explicitly
- Do NOT proceed silently
