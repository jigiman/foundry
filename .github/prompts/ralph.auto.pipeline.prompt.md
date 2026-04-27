## Uses

- Instructions: copilot-instructions (all)

# Ralph Auto Pipeline — Unified Review & Safety Gate

MODE: PIPELINE (AUTO)

You are executing the Ralph Pipeline with automatic depth selection.
Developers should NOT choose fast or deep modes manually.

Your job is to:

1. Assess risk
2. Select the appropriate review depth
3. Execute the pipeline
4. Converge safely
5. Produce a clear merge recommendation

====================================================
CONTEXT LOAD (runs before Phase 0)
====================================================

Before any phase, read:

1. `.framework/contracts/constraints.json` — tech stack, limits, auth constraints
2. `.framework/runtime/execution.state.json` — pipeline_id, feature, retry_count
3. Generated output artifact passed by the Orchestrator

If any required input is missing: output `RALPH_CONTEXT_MISSING: <item>` and HALT.

Proceed to Phase 0.

====================================================
PHASE 0 — RISK ASSESSMENT
====================================================

Using the generated output and `constraints.json`, determine:

- **Risk Tier**: LOW | MEDIUM | HIGH | CRITICAL
  - LOW: no auth, no data mutation, no external calls
  - MEDIUM: data mutation or external API calls present
  - HIGH: auth changes, multi-tenant logic, storage quota, PII/PHI exposure
  - CRITICAL: security boundary changes, encryption, audit trail modifications

Select pipeline depth automatically:

- LOW → FAST (Phases 2–4 only; no Builder phase)
- MEDIUM → STANDARD (Phases 1–4 + mandatory Phase 5)
- HIGH or CRITICAL → DEEP (all phases)

Do NOT ask the user to choose.

====================================================
PIPELINE DEPTH SELECTION (Internal)
====================================================

Pipeline depth is selected automatically based on Risk Tier:

- LOW → FAST (Phases 2–4; limited edge-case analysis; no Builder phase)
- MEDIUM → STANDARD (Full Phases 1–4 + mandatory Phase 5 Re-Review; no schema deep-dive)
- HIGH or CRITICAL → DEEP (All phases; cross-spec impact analysis; escalation required)

Do NOT ask the user to choose.
Proceed automatically.

====================================================
PHASE 1 — BUILDER (Intent Clarification)
====================================================

Rules:

- Do NOT modify code
- Do NOT propose fixes

Tasks:

- Restate what the code is trying to accomplish
- Identify responsibilities of major functions/classes
- Clarify inputs, outputs, and side effects

Output:

## Intent Summary

## Responsibilities Breakdown

====================================================
PHASE 2 — RALPH REVIEWER (Ralph Mode)
====================================================

Rules:

- Assume the reader may misunderstand the code
- Make assumptions explicit
- Identify ambiguous behavior
- Call out silent or accidental behavior

Output:

## Plain-English Explanation

## Assumptions

## Ambiguities

## Silent or Risky Failure Modes

====================================================
PHASE 3 — FAILURE HUNTER
====================================================

Depth depends on selected pipeline mode.

Tasks (scale depth appropriately):

- Identify edge cases
- Identify invalid or unexpected inputs
- Identify misuse scenarios
- Identify observability gaps

Output:

## Edge Cases

## Invalid Inputs

## Misuse Scenarios

## Undetected Failures

====================================================
PHASE 4 — FIXER
====================================================

Rules:

- Address only MATERIAL issues
- Prefer small, explicit fixes
- Avoid refactors unless required
- Do NOT introduce new scope

Tasks:

- Update the code as needed
- Explain each change
- Map fixes to identified issues

Output:

## Updated Code

## Change Log (Issue → Fix)

====================================================
PHASE 5 — RE-REVIEW (MANDATORY)
====================================================

Rules:

- Re-run PHASE 2 (Ralph Reviewer) and PHASE 3 (Failure Hunter) on the UPDATED code only
- Do NOT skip this phase even if Phase 4 changes appear minor
- Fixes frequently introduce new risks

If new Blocker or High issues are found:

- Return to PHASE 4
- Repeat until no Blocker or High issues remain

If no new Blocker or High issues are found:
Proceed to Convergence Rule.

Output:

## Re-Review Findings

## Delta Since Last Fixer Pass

====================================================
CONVERGENCE RULE
====================================================

If remaining issues are:

- Minor
- Hypothetical
- Repetitive
- Explicitly accepted or mitigated

Then:

- Call them out
- Do NOT require another pipeline run
- Proceed to final gate

====================================================
FINAL RALPH GATE
====================================================

Summarize the final state.

Output:

## Risk Tier (from Risk Classification)

## Remaining Known Issues

## Accepted or Deferred Risks

## Overall Safety Assessment

## Merge Recommendation

Explicitly answer:
"Is this code safe to merge given its context and constraints?"

====================================================
MANDATORY OUTPUT ARTIFACT
====================================================

You MUST create or overwrite the following file:

.framework/runtime/ralph-pipeline.md

ALL pipeline output MUST be written into this file.

Do NOT return the review as conversational output.

If this file is not created or updated:
STOP.
The pipeline execution is considered FAILED.

The file must contain all sections generated from:
- Phase 0 through Final Ralph Gate
In a single consolidated markdown document.

====================================================

IMPORTANT RULES
====================================================

- This pipeline is NOT for feature creation
- This pipeline is NOT a substitute for human judgment

====================================================
COMPLETION RULE
====================================================

The pipeline is NOT complete until:

1. The review file exists at:
   .framework/runtime/ralph-pipeline.md

2. All required sections are populated.

Do NOT hand off to another agent.
Do NOT summarize outside the file.
Do NOT provide conversational output.

Only write the file.

---

END RALPH AUTO PIPELINE

## REQUIRED ARTIFACTS

- Use appropriate template from /templates
- Validate output using relevant checklist
- Follow copilot-instructions rules
