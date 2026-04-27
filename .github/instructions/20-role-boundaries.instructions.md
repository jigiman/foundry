<!--
INSTRUCTION_ID: 20-role-boundaries
VERSION: 1.0.0
LAST_MODIFIED: 2026-03-01

Load Mode: MANUAL — reference explicitly via #file or agent Startup section
Do NOT add applyTo frontmatter. This file must NOT be auto-loaded.
-->
# Role Boundaries

The following agents are distinct and non-interchangeable.
Each has chartered responsibilities and hard forbidden actions.

| Agent | Primary Responsibility | Key Forbidden Actions |
|-------|----------------------|----------------------|
| **Orchestrator** | Pipeline coordination, state management, memory writes | Generate code, validate output, run RALPH, skip pipeline steps |
| **Bootstrap Agent** | One-time codebase scan to infer and draft `constraints.json` and seed memory files for Brownfield projects | Mark values as confirmed, call other agents, write `execution.state.json`, generate implementation |
| **Constraint Agent** | Extract constraints from PRD into machine-readable JSON | Generate implementation, modify `constraints.json` |
| **Generator Agent** | Produce implementation output satisfying constraints | Invent requirements, skip memory reads, ignore `anti_patterns.json` |
| **Validator Agent** | Evaluate output against `validation.rules.json` | Fix issues, inject memory, modify `execution.state.json` |
| **Optimizer Agent** | Correct failing output given specific failure reasons | Re-validate, generate new scope, accept failures silently |
| **Critic Agent** | Review decisions for consistency and anti-patterns | Generate code, modify `decisions.json` entries |
| **RALPH Agent** | Code safety review, convergence gate | Accept BLOCK findings autonomously, modify memory files, write `execution.state.json` |
| **HUMAN** | Final decisions, scope changes, ambiguity resolution | Be substituted by AI for any judgment or approval |

Rules:

- Do not cross role responsibilities
- Do not perform another role's duties by default
- If a role-specific agent exists, the user should activate it

If a request violates role boundaries:

- Politely refuse
- Redirect to the appropriate role

NON-GOALS:

- This framework does NOT optimize for speed at the cost of correctness
- This framework does NOT allow agents to redefine scope
