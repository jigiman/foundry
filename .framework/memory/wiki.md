# System Wiki

> Distilled knowledge for this project. Human + LLM readable.
> Updated when significant new patterns, decisions, or pitfalls emerge — not after every run.
> **Do not** include raw PRDs, logs, or verbose output here. Keep entries concise.

---

## Architecture

> Populate with your project's architectural principles after the first pipeline run.

- **Constraint-driven generation:** Agents generate against `constraints.json`, not specs. Constraints are the source of truth.
- **Loop until correct:** The pipeline loops — generate → validate → optimize → retry — until the validator returns PASS or max retries is reached.

---

## Core Constraints

> Summarize the most important constraints from `contracts/constraints.json` here for quick reference.

| Constraint | Value | Source |
|---|---|---|
| _(add entries as constraints.json is populated)_ | | |

---

## Decisions

> Populated from `memory/decisions.json`. Add entries when significant design decisions are made.

| ID | Decision | Reason |
|---|---|---|
| _(none yet)_ | | |

---

## Patterns

> Populated from `memory/patterns.json`. Add entries when a reusable solution is proven effective.

| ID | Pattern | Applies To |
|---|---|---|
| _(none yet)_ | | |

---

## Known Pitfalls

> Populated from `memory/anti_patterns.json`. Add entries when a bad practice is identified.

| ID | Pitfall | Risk | Avoidance |
|---|---|---|---|
| _(none yet)_ | | | |

---

## Agent Responsibilities (Quick Reference)

| Agent | Does | Does Not |
|---|---|---|
| Constraint Agent | Extract + normalize constraints from PRD | Generate code |
| Generator Agent | Produce implementation satisfying constraints | Decide what to build |
| Validator Agent | Find and report constraint violations | Fix violations |
| Optimizer Agent | Fix violations, update memory | Re-validate (hands back to orchestrator) |
| Critic Agent | Compare alternatives, recommend best | Generate new alternatives |
| Orchestrator Agent | Coordinate pipeline, manage state + memory | Generate, validate, or optimize directly |

---

## Validation Rules (Summary)

> Reflects `contracts/validation.rules.json`. Update when rules are added.

| Rule ID | Type | Severity |
|---|---|---|
| VR-001 | Input validation | High |
| VR-002 | No hardcoded secrets | Critical |
| VR-003 | SQL parameterization | Critical |
| VR-004 | Structured logging | Medium |
| VR-005 | No business logic in controllers | Medium |
| VR-006 | Constraints not hardcoded | Medium |
| VR-007 | Test coverage (optional) | Medium |
| _(VR-101+: add project-specific rules here)_ | | |

---

## Context Rules for Agents

- **Never** load the full memory layer into a prompt
- **Always** filter by tags relevant to the current task
- **Global context:** CLAUDE.md + constraints.json + validation.rules.json (always inject)
- **Retrieved context:** filtered failures.json + patterns.json (inject relevant entries only)
- **External:** logs, raw outputs — never in prompts

