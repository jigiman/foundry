# Foundry

> **Experimental** — API and pipeline contracts are subject to change.

**Foundry** is a structured AI agent pipeline framework for VS Code Copilot. It replaces ad-hoc prompting with a reproducible, contract-driven pipeline where every output is validated, every failure is remembered, and every agent knows exactly what it is allowed to do.

---

## Why it matters

Most AI coding workflows have no memory, no validation, and no enforcement. The same mistakes repeat. Outputs drift from requirements. There is no single source of truth.

Foundry solves this with:

- **Contracts** — machine-readable constraints and validation rules that all agents must satisfy
- **Structured memory** — failures, patterns, decisions, and anti-patterns accumulate across runs and are injected into future generations
- **Enforced agent roles** — each agent has a fixed scope; no agent can overwrite what it does not own
- **A self-correcting loop** — failed outputs trigger the Optimizer automatically; the pipeline does not exit until validation passes or max retries are exceeded

---

## How to install

```bash
git clone https://github.com/your-org/foundry.git
cd foundry
copy .framework and .github to the root directory of your project
```

No runtime dependencies. Foundry operates entirely through VS Code Copilot agent modes.

**Prerequisites:**
- VS Code with GitHub Copilot Chat (agent mode support required)
- Copilot Chat agent mode enabled in VS Code settings

---

## Quick start

```
1. Populate .framework/contracts/constraints.json
   → Replace all TODO values with your project-specific invariants

2. Define validation rules in .framework/contracts/validation.rules.json
   → Each rule is evaluated by the Validator agent against every generated output

3. Open VS Code Copilot Chat, switch to the orchestrator agent mode

4. Provide your PRD or feature description
   → The pipeline runs: Constraint → Generator → Validator → Optimizer (if needed) → Critic → RALPH

5. Accepted output is written; memory files are updated automatically
```

---

## Pipeline at a glance

```
PRD
 │
 ▼
Constraint Agent  →  constraints extracted to JSON
 │
 ▼
Generator Agent   →  implementation produced (uses memory)
 │
 ▼
Validator Agent   →  evaluated against validation.rules.json
 │       │
 │    FAIL → Optimizer Agent → retry (max 3)
 │
PASS
 │
 ▼
Critic + RALPH    →  consistency and safety gates
 │
 ▼
Memory updated    →  failures, patterns, decisions appended
```

---

## What makes it different

| Capability | Foundry | Plain Copilot prompting |
|---|---|---|
| Validated output | Yes — rule-by-rule | No |
| Failure memory | Yes — append-only log | No |
| Self-correcting loop | Yes — auto-retry with Optimizer | No |
| Enforced agent boundaries | Yes — file authority table | No |
| Contract-driven constraints | Yes — single source of truth | No |
| No secrets in source | Enforced by RALPH | Not enforced |

---

## Status

**Experimental.** Core pipeline and agent contracts are functional. Contract schema and memory format may change between versions. Not recommended for production use without review.

---

## Structure

```
.framework/
  contracts/
    constraints.json          # Canonical project invariants — single source of truth
    validation.rules.json     # Validation rules evaluated by the Validator agent
  memory/
    failures.json             # Failure history with causes, fixes, and tags
    patterns.json             # Proven effective patterns
    decisions.json            # Significant architectural decisions
    anti_patterns.json        # Patterns explicitly forbidden
    wiki.md                   # Distilled knowledge (append-only)
  runtime/
    execution.state.json      # Live pipeline execution state (Orchestrator only)
  CLAUDE.md                   # System manifest and architectural rules
.github/
  copilot-instructions.md     # Copilot enforcement rules
  instructions/               # Role and architecture instruction files
  skills/                     # Specialized capability skill modules
```

## Agents

| Agent | Responsibility |
|---|---|
| **Orchestrator** | Pipeline coordination and state management |
| **Bootstrap** | One-time codebase scan to seed constraints and memory |
| **Constraint** | Extract constraints from PRD into machine-readable JSON |
| **Generator** | Produce implementation output satisfying constraints |
| **Validator** | Evaluate output against `validation.rules.json` |
| **Optimizer** | Correct failing output given specific failure reasons |
| **Critic** | Review decisions for consistency and anti-patterns |
| **RALPH** | Code safety review and convergence gate |

## Pipeline

1. Populate `contracts/constraints.json` with project-specific invariants
2. Run the **Orchestrator** to start a pipeline run
3. **Constraint** agent extracts and validates requirements
4. **Generator** agent produces implementation
5. **Validator** agent evaluates against `validation.rules.json`
6. On failure: **Optimizer** corrects; loop repeats until `PASS` or max retries
7. **Critic** and **RALPH** gates run before any output is accepted

## Rules

- All constraint values are canonical in `contracts/constraints.json` — never hardcode them
- All secrets must come from environment variables — never source code
- Input validation happens before any processing — reject early, fail fast
- Memory files (`memory/*.json`) are append-only — never overwrite entries
- `CLAUDE.md` and contract files are read-only for all agents

## Getting Started

1. Clone the repository
2. Populate `constraints.json` with your project-specific values (replace all `TODO` entries)
3. Define your validation rules in `validation.rules.json`
4. Activate the **Orchestrator** agent to begin a pipeline run

---

## Using the Orchestrator Agent

The Orchestrator drives the full pipeline from PRD to validated output. Invoke it by activating the `orchestrator` agent mode in VS Code Copilot Chat and providing your PRD or task description.

### Pre-Step 0 — Bootstrap Check

Before any pipeline run, the Orchestrator checks `contracts/constraints.json` for `TODO` values.

- **If `TODO` values exist:** The **Bootstrap Agent** is invoked automatically. It scans the codebase and drafts `constraints.json`. You will receive a `BOOTSTRAP_COMPLETE` block. Review it, set `"confirmed": true` on every accepted field, then re-invoke the Orchestrator.
- **If inferred fields are unconfirmed:** The Orchestrator halts with `BOOTSTRAP_CONFIRMATION_REQUIRED`. Set `"confirmed": true` on all accepted fields and re-invoke.
- **If all fields are confirmed:** The pipeline proceeds to Step 0.

### Step 0 — PRD Ingestion & State Initialization

Provide the Orchestrator with your PRD or feature description. It will:

1. Derive a `pipeline_id` slug from the feature name (e.g. `document_upload_v1`)
2. Create `specs/<pipeline_id>/` and write a normalized `prd.md` using the canonical template
3. Sections with no matching content are marked `[REQUIRED]` — do not invent content
4. Initialize `runtime/execution.state.json` with `status: "in_progress"`

> **Prerequisite:** `contracts/constraints.json` must have no `TODO` values and all inferred fields confirmed.

### Step 1 — Constraint Extraction

The **Constraint Agent** reads the PRD and produces a feature constraint JSON. If warnings are raised, they are surfaced to you for acknowledgment before the pipeline continues.

### Step 2 — Validation Rule Review

The Orchestrator checks that `contracts/validation.rules.json` has rules covering the extracted constraints. Gaps are noted but do not block the pipeline.

### Step 3 — Generation + Validation Loop

The Orchestrator runs the following loop (up to `max_retries`, default: 3):

| Sub-step | Agent | Action |
|---|---|---|
| 3a | **Generator** | Produces implementation from constraints, patterns, and failure history |
| 3b | *(Orchestrator)* | Updates `execution.state.json` |
| 3c | **Validator** | Evaluates output against `validation.rules.json` |
| 3d | — | On `PASS`: proceeds to RALPH review (Step 3f) |
| 3e | **Optimizer** | On `FAIL`: corrects output and retries; halts if `max_retries` exceeded |
| 3f | **RALPH** | Safety and convergence gate; `BLOCK` triggers Optimizer retry |

### Step 4 — Memory Update

After a `CONVERGED` result from RALPH, the Orchestrator appends new failures, patterns, and decisions to the memory files, then sets `execution.state.json` to `status: "complete"`.

> Memory files are **append-only**. Existing entries are never overwritten.

### Step 5 — Wiki Distillation

If Step 4 wrote any new memory entries, the Orchestrator appends summaries to `memory/wiki.md`. This step is skipped if no new entries were written.

---

### `execution.state.json` Reference

The state file tracks the live pipeline run. Reset it at the start of each new run.

```json
{
  "pipeline_id": "<feature-slug>",
  "feature": "<human-readable name>",
  "prd_path": "specs/<pipeline_id>/prd.md",
  "status": "in_progress | complete | failed | halted",
  "current_step": "constraint_extraction | generation | validation | optimization | ralph_review | memory_update | complete",
  "retry_count": 0,
  "max_retries": 3,
  "last_validation_result": "PASS | FAIL | null",
  "last_failure_reasons": [],
  "started_at": "<ISO 8601>",
  "updated_at": "<ISO 8601>"
}
```
