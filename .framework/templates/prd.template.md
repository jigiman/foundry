# Product Requirements Document

> **Instructions for AI Agents:** Before reading this PRD, load `constraints.json` and `validation.rules.json`. The Constraints section below is the authoritative source for this feature's invariants. The Derived Constraint JSON must be populated before implementation begins.

---

## 1. Overview

**Feature Name:** [Feature name here]
**Author:** [Author]
**Date:** [YYYY-MM-DD]
**Status:** Draft | In Review | Approved

### Problem Statement

[Describe the problem being solved in 2–4 sentences. Focus on the user or system pain point.]

### Goals

- [Goal 1]
- [Goal 2]
- [Goal 3]

### Non-Goals

- [What this feature explicitly does NOT do]

---

## 2. Background

[Relevant context, prior decisions, or related work. Reference `memory/decisions.json` for past decisions that apply.]

---

## 3. User Stories

| As a | I want to | So that |
|---|---|---|
| [role] | [action] | [benefit] |

---

## 4. Functional Requirements

1. [Requirement 1]
2. [Requirement 2]
3. [Requirement 3]

---

## 5. Constraints (MANDATORY)

> These constraints are non-negotiable. Agents must satisfy all of them. Constraint values are canonical in `contracts/constraints.json`.

### 5.1 Functional Constraints

- [e.g., The feature must complete the operation within 2 seconds under normal load]
- [e.g., The system must support concurrent operations without data corruption]
- ...

### 5.2 Data Constraints

- [e.g., User input must not exceed 5,000 characters]
- [e.g., Only file types defined in constraints.json#data.allowed_file_types are permitted]
- [e.g., File uploads must not exceed constraints.json#data.max_file_size_mb]
- ...

### 5.3 Access Constraints

- [e.g., Only users with role X may perform this action]
- [e.g., All data access must be scoped to the authenticated user's tenant_id]
- [e.g., This endpoint must enforce RBAC per constraints.json#access.rbac_enforced]
- ...

### 5.4 Operational Constraints

- [e.g., The feature must emit structured logs for all state transitions]
- [e.g., Failures must be retried up to 3 times before surfacing an error]
- [e.g., All secrets must be read from environment variables]
- ...

---

## 6. Derived Constraint Model (JSON)

> **MANDATORY — Must be completed before implementation.**
> The constraint agent extracts and normalizes constraints from Section 5 into this machine-readable block.
> This becomes the input to `contracts/constraints.json` for this feature.

```json
{
  "feature": "[feature_name]",
  "version": "1.0.0",
  "constraints": {
    "functional": {
      "max_response_time_ms": 2000
    },
    "data": {
      "max_input_length": 5000,
      "allowed_file_types": ["pdf", "docx"],
      "max_file_size_mb": 20
    },
    "access": {
      "required_roles": ["role_name"],
      "tenant_scoped": true
    },
    "operational": {
      "structured_logging": true,
      "max_retries": 3,
      "secrets_from_env": true
    }
  }
}
```

---

## 7. Technical Design Notes

[High-level technical approach. Do NOT embed business logic here — that belongs in the service layer.]

---

## 8. Validation Criteria

> These map directly to `contracts/validation.rules.json`. The validator agent checks these after every generation pass.

| Rule ID | Description | Pass Condition |
|---|---|---|
| VR-001 | Tenant isolation | All queries scoped to tenant_id |
| VR-002 | Authentication | All endpoints require auth |
| VR-003 | RBAC | Roles enforced before handler logic |
| VR-004 | Input validation | Validation before business logic |
| [VR-XXX] | [Feature-specific rule] | [Condition] |

---

## 9. Open Questions

- [ ] [Question 1]
- [ ] [Question 2]

---

## 10. References

- `contracts/constraints.json`
- `contracts/validation.rules.json`
- `memory/decisions.json`
- `memory/patterns.json`
- `CLAUDE.md`
