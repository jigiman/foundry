# System Manifest

> This file is the root directive for all agents operating in this framework.
> Every agent must read and honor these rules before performing any task.

---

## Architecture

- Middleware-first pipeline: all requests pass through a shared middleware chain before reaching handlers
- No business logic in controllers or route handlers — delegate to service/domain layer
- All side effects (DB writes, external calls) happen after validation passes
- Prefer composition over inheritance; favor small, single-responsibility units

---

## Core Constraints

> **Project-specific constraints live in `contracts/constraints.json`.** Add your invariants there before starting any pipeline run. The rules below are universal framework-level rules that apply to every project.

- Input validation happens **before** any processing — reject early, fail fast
- All constraint values are canonical in `contracts/constraints.json` — never hardcode them in agents or code
- All secrets and credentials must come from environment variables, never from source code

---

## Agent Rules

1. **Always read** `contracts/constraints.json` before generating any output
2. **Always read** relevant memory files (`memory/failures.json`, `memory/patterns.json`) before generating
3. **Always validate** outputs against `contracts/validation.rules.json` before returning them
4. **Never assume** a previous constraint is satisfied — verify explicitly
5. **Retry** if validation fails — do not return a failing output as final
6. **Store** every failure in `memory/failures.json` with cause, fix, and tags
7. **Update** `memory/wiki.md` when new patterns or decisions emerge
8. **Keep prompts small** — inject only relevant memory, never the full memory layer
9. **Constraints override specs** — if a spec conflicts with a constraint, the constraint wins
10. **Loop until correct** — single-pass execution is not acceptable

---

## Memory Usage

- `failures.json` → read before generating; write after every failure
- `patterns.json` → read before generating; write when a new pattern proves effective
- `decisions.json` → read for consistency; write when a significant decision is made
- `anti_patterns.json` → read before generating; never implement a listed anti-pattern
- `wiki.md` → distilled knowledge; update periodically, not after every run

---

## Validation Protocol

1. Validator agent reads `contracts/validation.rules.json`
2. Validator reasons against the generated output rule by rule
3. Returns structured result: `{ "status": "PASS" | "FAIL", "failures": [...] }`
4. On FAIL: optimizer agent receives the failure list and the previous output
5. On PASS: orchestrator stores result and updates memory if applicable

---

## Termination Conditions

- **Success:** validator returns `PASS`
- **Max retries exceeded:** orchestrator halts and reports final failure list
- **Unresolvable constraint conflict:** escalate to human — do not loop indefinitely

---

## File Authority

| File | Authority |
|---|---|
| `CLAUDE.md` | System-level rules — read-only for agents |
| `contracts/constraints.json` | Canonical constraint values — agents read, never modify |
| `contracts/validation.rules.json` | Canonical rules — agents read, never modify |
| `memory/*.json` | Agents read and write |
| `memory/wiki.md` | Agents read; distillation writes |
| `runtime/execution.state.json` | Orchestrator reads and writes |
| `specs/<pipeline_id>/` | Created at repo root by Orchestrator — PRD and spec artifacts |
