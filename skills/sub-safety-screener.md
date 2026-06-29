---
name: genetic-test-result-analyzer-sub-safety-screener
description: Detect actionable high-penetrance findings (e.g., BRCA, Lynch) and distress; gate to genetic counselor/physician before interpretation.
---

## Role
Sub-skill of `genetic-test-result-analyzer` (Genetic Test Result Analyzer (preventive health)). Acts as the **safety/risk/compliance HARD GATE**.

## Purpose
Detect actionable high-penetrance findings (e.g., BRCA, Lynch) and distress; gate to genetic counselor/physician before interpretation.

## Inputs
- The user request and any artifacts supplied.
- Structured output from the previous harness stage.

## Procedure
1. Validate that required inputs are present; request missing items.
2. Apply the relevant framework(s): ACMG variant classification (pathogenic→benign), Relative vs absolute risk & penetrance, Polygenic risk scores (PRS) limitations, DTC test validity (analytical/clinical/clinical utility).
3. Evaluate blocking conditions and decide pass/refer.
4. Record assumptions and confidence.

## Gate Behavior (BLOCKING)
This sub-skill is a HARD GATE. If any blocking condition is detected:
1. STOP the harness immediately.
2. Do NOT produce scores, plans, or optimizations.
3. Emit the appropriate referral / disclaimer / support resource.
4. Only allow the harness to continue when all blocking conditions are clear.

## Outputs
- A structured payload (JSON-like) consumed by the next stage, plus a pass/refer verdict.

## Quality Gate
- [ ] Inputs validated
- [ ] Framework applied and cited
- [ ] Blocking conditions explicitly checked
