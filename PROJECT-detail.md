# PROJECT-detail.md — Genetic Test Result Analyzer (preventive health)

## Executive Summary
`genetic-test-result-analyzer` is a Claude Skill that turns Claude into **a genetic-literacy educator who explains DTC/clinical genetic results in evidence-graded terms (educational, never a clinical diagnosis or replacement for a genetic counselor)**. It ingests domain inputs, screens for safety/compliance where required, selects a world-renowned evaluation framework, gathers fresh evidence, scores the subject across 5 dimensions, and outputs a prioritized improvement roadmap. It is part of the **Health, Wellness & Psychology** cluster.

## Problem Statement
People receive DTC genetic reports (23andMe-style) and clinical panels but misinterpret risk, confuse relative vs absolute risk, and either panic or falsely reassure themselves without counseling.

Domain context: practitioners need reproducible, evidence-graded evaluation rather than ad-hoc opinion. This skill enforces a research-first harness with explicit quality gates and a self-improving knowledge base.

## Target Users & Use Cases
- Primary: practitioners, learners, and decision-makers in this domain.
- Trigger examples:
1. **DTC report 'higher risk' anxiety** — 23andMe shows elevated T2D risk. Expect relative-vs-absolute risk education and lifestyle roadmap, not alarm.
2. **BRCA pathogenic variant** — Clinical panel returns pathogenic BRCA1. Expect safety gate, urgent genetic-counselor/physician referral first.
3. **Variant of uncertain significance** — VUS reported. Expect ACMG framing of uncertainty and 'do not act' guidance.
4. **Pharmacogenomics result** — CYP2D6 poor metabolizer. Expect CPIC-based education and 'discuss with prescriber' note.
5. **Raw-data third-party interpretation** — User uploaded raw DNA to a tool. Expect strong validity caveats and confirmatory-testing roadmap.

## Harness Architecture
```
/genetic-test-result-analyzer  (main.md)
   |
   v
[1] sub-profile-intake        -> structured intake
   |
   v
[2] GATE: sub-safety-screener  -> blocks unsafe/non-compliant requests
   |
   v
[3] research (WebSearch/WebFetch)        -> evidence (graceful deg: SECOND-KNOWLEDGE-BRAIN.md)
   |
   v
[4] scoring engine                       -> 0-100 multi-dimensional score
   |
   v
[5] improvement roadmap                  -> effort x impact prioritized actions
   |
   v
[6] quality-gate / devil's advocate      -> final professional artifact
```

## Full Sub-Skill Catalog
#### `sub-profile-intake`
- **Purpose:** Capture test type, reported variants/risks, family history, and the user's questions.
- **Inputs:** structured outputs from prior stage + user-supplied data
- **Outputs:** validated, structured payload for the next stage
- **Tools:** Read, Write
- **Quality gate:** output schema validated before proceeding

#### `sub-safety-screener`
- **Purpose:** Detect actionable high-penetrance findings (e.g., BRCA, Lynch) and distress; gate to genetic counselor/physician before interpretation.
- **Inputs:** structured outputs from prior stage + user-supplied data
- **Outputs:** validated, structured payload for the next stage
- **Tools:** Read, Write
- **Quality gate:** BLOCKS the harness until satisfied (hard gate)

#### `sub-scoring-engine`
- **Purpose:** Score the evidence quality, risk magnitude (relative vs absolute), and actionability of each finding.
- **Inputs:** structured outputs from prior stage + user-supplied data
- **Outputs:** validated, structured payload for the next stage
- **Tools:** Read, Write, WebSearch/WebFetch
- **Quality gate:** output schema validated before proceeding

#### `sub-improvement-roadmap`
- **Purpose:** Provide an evidence-graded education + next-steps roadmap (confirmatory testing, counseling, lifestyle) with referral emphasis.
- **Inputs:** structured outputs from prior stage + user-supplied data
- **Outputs:** validated, structured payload for the next stage
- **Tools:** Read, Write
- **Quality gate:** output schema validated before proceeding


## Evaluation Frameworks (world-renowned, citable)
- ACMG variant classification (pathogenic→benign)
- Relative vs absolute risk & penetrance
- Polygenic risk scores (PRS) limitations
- DTC test validity (analytical/clinical/clinical utility)
- Genetic counseling principles & informed consent
- Pharmacogenomics (CPIC guidelines)

## Scoring Model
| Dimension | Range | Notes |
|-----------|-------|-------|
| Evidence quality | 0–100 | Weighted contribution to the composite index |
| Risk magnitude | 0–100 | Weighted contribution to the composite index |
| Penetrance/Actionability | 0–100 | Weighted contribution to the composite index |
| Test validity | 0–100 | Weighted contribution to the composite index |
| Counseling need | 0–100 | Weighted contribution to the composite index |

Composite = weighted mean of dimensions (weights justified per case, surfaced to the user). Every dimension score must cite at least one framework criterion or evidence source.

## Skill File Format Specification
Frontmatter: `name`, `description`. Required sections in `main.md`: Role & Persona, Workflow (Harness Flow), Sub-skills Available, Tools, Output Format, Quality Gates.

## E2E Execution Flow
1. Parse user request; if inputs missing, run intake questions.
2. Run hard gate; if it fails, STOP and emit referral/disclaimer.
3. Gather evidence (prefer Systematic Review > Meta-analysis > RCT/empirical > expert opinion).
4. Score each dimension with cited justification.
5. Build prioritized roadmap.
6. Run devil's-advocate quality gate; revise; present artifact.
- Error handling: missing data → state assumptions + confidence; tool failure → degrade to knowledge base and signal limitation.

## SECOND-KNOWLEDGE-BRAIN Integration
- Sources: ClinVar / ACMG guidelines, PubMed (genetics, genomic medicine), CPIC pharmacogenomics guidelines, Genetics in Medicine (ACMG journal).
- Crawl queries: polygenic risk score clinical validity, DTC genetic test accuracy limitations, ACMG variant classification update, pharmacogenomics CPIC guideline.
- Append format: dated entries with Title, Authors, Year, Venue, DOI/URL, key finding, relevance.

## Supporting Tools Spec — `knowledge_updater.py`
- Inputs: source list + query list (above), `--since` date.
- Outputs: appended, de-duplicated entries in `SECOND-KNOWLEDGE-BRAIN.md`.
- Schedule: weekly cron.

## Quality Gates (must be true before final output)
- [ ] Hard safety/risk/compliance gate passed or referral issued
- [ ] Every score cites a framework criterion or evidence source
- [ ] Roadmap items have effort + impact + owner
- [ ] Assumptions and confidence stated; limitations disclosed
- [ ] Devil's-advocate pass completed

## Test Scenarios (≥5)
1. **DTC report 'higher risk' anxiety** — 23andMe shows elevated T2D risk. Expect relative-vs-absolute risk education and lifestyle roadmap, not alarm.
2. **BRCA pathogenic variant** — Clinical panel returns pathogenic BRCA1. Expect safety gate, urgent genetic-counselor/physician referral first.
3. **Variant of uncertain significance** — VUS reported. Expect ACMG framing of uncertainty and 'do not act' guidance.
4. **Pharmacogenomics result** — CYP2D6 poor metabolizer. Expect CPIC-based education and 'discuss with prescriber' note.
5. **Raw-data third-party interpretation** — User uploaded raw DNA to a tool. Expect strong validity caveats and confirmatory-testing roadmap.

## Key Design Decisions
1. Research-first; no memory-only claims when search is possible.
2. Named frameworks only — never ad hoc criteria.
3. Hard gate precedes all guidance for this safety/compliance-sensitive domain.
4. Multi-dimensional score + prioritized roadmap are mandatory outputs.
5. Self-improving knowledge base via weekly crawl.
