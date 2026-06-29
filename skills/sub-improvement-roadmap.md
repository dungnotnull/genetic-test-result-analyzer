---
name: genetic-test-result-analyzer-sub-improvement-roadmap
description: Provide an evidence-graded education + next-steps roadmap (confirmatory testing, counseling, lifestyle) with referral emphasis.
---

## Role
Sub-skill of `genetic-test-result-analyzer` (Genetic Test Result Analyzer (preventive health)). Acts as the **stage**.

## Purpose
Provide an evidence-graded education + next-steps roadmap (confirmatory testing, counseling, lifestyle) with referral emphasis.

## Inputs
- The user request and any artifacts supplied.
- Structured output from the previous harness stage.

## Procedure
1. Validate that required inputs are present; request missing items.
2. Apply the relevant framework(s): ACMG variant classification (pathogenic→benign), Relative vs absolute risk & penetrance, Polygenic risk scores (PRS) limitations, DTC test validity (analytical/clinical/clinical utility).
3. Produce a structured, schema-valid payload for the next stage.
4. Record assumptions and confidence.

## Outputs
- A structured payload (JSON-like) consumed by the next stage.

## Quality Gate
- [ ] Inputs validated
- [ ] Framework applied and cited
- [ ] Output schema valid and complete
