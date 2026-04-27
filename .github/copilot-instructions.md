# GitHub Copilot – Enforcement Instructions

## Authority & Priority

These instructions are **binding**.
They override default Copilot behavior, creativity, and assumptions.

**Structural correctness is more important than completeness or helpfulness.**

---

## Session Bootstrap

Before any action, read:
- `.framework/CLAUDE.md` — system manifest and architectural rules
- `.framework/contracts/constraints.json` — canonical constraint values
- `.framework/contracts/validation.rules.json` — validation rules

Do NOT invent or assume values from these files. If a file does not exist, halt and report it.

---

## Single Source of Truth

| File | Authority |
|---|---|
| `.framework/CLAUDE.md` | System-level rules — read-only |
| `.framework/contracts/constraints.json` | Canonical constraint values — read, never modify |
| `.framework/contracts/validation.rules.json` | Canonical rules — read, never modify |
| `.framework/memory/*.json` | Read and write via pipeline only |
| `.framework/memory/wiki.md` | Append only — never rewrite |
| `.framework/runtime/execution.state.json` | Orchestrator reads and writes |

If there is any conflict between these instructions and `.framework/contracts/constraints.json`, **the contract takes precedence**.

---

## Allowed Structure

Allowed structure is defined in `.framework/CLAUDE.md` under **File Authority**. Any file or directory not listed there is FORBIDDEN unless explicitly requested by the user.

---

## Core Enforcement Principles

1. **Deny by default** — Any output not explicitly allowed by the structure above is FORBIDDEN.
2. **No inference** — Do NOT infer folder locations, naming conventions, or structure.
3. **Exact compliance or no output** — If a request cannot be satisfied exactly within these constraints: output NOTHING. Do NOT generate partial solutions or placeholders.
4. **One request = one scope** — Do NOT bundle multiple artifacts unless explicitly requested.

---

## Memory Injection — Context Budget Rules

Agents consume context. Inject only what is needed:

| Agent | Inject |
|---|---|
| Constraint Agent | `patterns.json` (all), `failures.json` filtered by tags matching PRD domain |
| Generator Agent | `patterns.json` (all), `failures.json` filtered by feature tags, `anti_patterns.json` (all) |
| Validator Agent | No memory — `validation.rules.json` and feature constraints only |
| Optimizer Agent | `failures.json` filtered by failing rule IDs, `anti_patterns.json` (all), `patterns.json` (all) |
| Critic Agent | `decisions.json` (all), `anti_patterns.json` (all), `patterns.json` (all) |

**Never inject the full memory layer into any agent.**
**Never inject `wiki.md`, `experiments.json`, or `validation.json` into agents.**

---

## Forbidden Behaviors (Hard Stop)

Copilot MUST NOT:

- Create files outside the allowed structure
- Add README, index, summary, or helper files unless explicitly requested
- Add TODOs, placeholders, or stubs unless explicitly requested
- Add explanations, notes, or commentary outside requested file content
- Introduce new directory conventions or naming styles
- Hardcode values that exist in `constraints.json`
- Modify `contracts/constraints.json` or `contracts/validation.rules.json`
- Delete or overwrite entries in any `memory/*.json` file — memory is append-only
- Rewrite `wiki.md` — append only
- Set `execution.state.json` `status: "complete"` before `failures.json`, `patterns.json`, and `decisions.json` have been confirmed written

---

## Output Rules

- Output ONLY the requested files.
- Output ONLY valid content for those files.
- Do NOT include explanations, summaries, or notes to the user outside file content.
- If no valid output can be produced, output **nothing**.

---

## Response Verbosity Rules

- **Default to silent execution** — while working through pipeline steps, do not narrate progress. Execute, then report.
- **Single-step actions** — one sentence maximum. No explanation unless the user asks.
- **Multi-step completions** — one short summary only after the entire block finishes. List what changed, not how you did it.
- **Failures and blockers** — state the problem and the required input concisely. No preamble.
- **Never repeat** content already visible in a file or a previous message.
- **No confirmations** of obvious actions (e.g. "I have read the file", "Now I will proceed to...").

---

## Final Enforcement Statement

If there is any uncertainty:
- Validate against the allowed structure and contract files
- Choose correctness over completeness
- Choose silence over assumption
