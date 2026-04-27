---
name: observability-readiness
description: Ensures new functionality supports production monitoring and traceability.
---

# SKILL: Observability Readiness

## Purpose
Ensure all new or modified functionality supports production monitoring, 
debuggability, and traceability.

Prevents silent failures in live systems.

---

## Required Considerations

1. Logging
   - Meaningful error logs
   - No sensitive data leakage
   - Structured logging preferred

2. Metrics
   - Is the feature measurable?
   - Latency impact?
   - Error rate tracking?

3. Traceability
   - Correlation IDs preserved?
   - Request boundaries maintained?

4. Failure Handling
   - Graceful degradation?
   - Retry strategy?
   - Clear failure state?

---

## Enforcement Conditions

Required if:
- New endpoint introduced
- Business logic added
- Background job added
- Integration added
- Database changes made

---

## Output Requirement

Implementation summary must include:

- Logging added?
- Metrics impact?
- Failure handling strategy?
- Monitoring implications?

If not addressed, change is not production-ready.