# CLAUDE.md — Genetic Test Result Analyzer (preventive health) (idea 127)

## Skill Identity
- **Name / slug:** `genetic-test-result-analyzer`
- **Tagline:** Genetic Test Result Analyzer (preventive health)
- **Source idea:** #127 (`ideas.md`)
- **Cluster:** Health, Wellness & Psychology (`health-wellness`)
- **Current phase:** Phase 4 — Testing & Validation (initial build complete)

## Problem This Skill Solves
People receive DTC genetic reports (23andMe-style) and clinical panels but misinterpret risk, confuse relative vs absolute risk, and either panic or falsely reassure themselves without counseling.

This skill becomes **a genetic-literacy educator who explains DTC/clinical genetic results in evidence-graded terms (educational, never a clinical diagnosis or replacement for a genetic counselor)**. It is research-first, grounds every score in named world-renowned frameworks, challenges its own assumptions before concluding, and produces a professional artifact: a multi-dimensional score plus a prioritized improvement roadmap.

## Harness Flow Summary
1. **Intake** → `sub-profile-intake` gathers structured inputs.
2. **Gate / framework** → safety/risk/compliance gate runs, then the correct evaluation framework is selected.
3. **Research** → WebSearch/WebFetch enrich evidence from authoritative sources (graceful degradation to SECOND-KNOWLEDGE-BRAIN.md if unavailable).
4. **Scoring** → `sub-scoring-engine` produces a 0–100 multi-dimensional score.
5. **Roadmap** → prioritized improvement plan (effort × impact).
6. **Quality gate** → devil's-advocate review before final output.

**SAFETY GATE:** `sub-safety-screener` MUST pass before any guidance is emitted.

## Sub-skills
- `skills/sub-profile-intake.md` — Capture test type, reported variants/risks, family history, and the user's questions.
- `skills/sub-safety-screener.md` — Detect actionable high-penetrance findings (e.g., BRCA, Lynch) and distress; gate to genetic counselor/physician before interpretation.
- `skills/sub-scoring-engine.md` — Score the evidence quality, risk magnitude (relative vs absolute), and actionability of each finding.
- `skills/sub-improvement-roadmap.md` — Provide an evidence-graded education + next-steps roadmap (confirmatory testing, counseling, lifestyle) with referral emphasis.

## Tools Required
- `WebSearch`, `WebFetch` — live evidence gathering
- `Read`, `Write` — artifact production
- `Bash`/`python` — run `tools/knowledge_updater.py`

## Knowledge Sources (crawl targets)
- ClinVar / ACMG guidelines
- PubMed (genetics, genomic medicine)
- CPIC pharmacogenomics guidelines
- Genetics in Medicine (ACMG journal)

## Supporting Tools
- `tools/knowledge_updater.py` — crawl4ai pipeline that grows `SECOND-KNOWLEDGE-BRAIN.md` (weekly cron recommended).

## Active Development Tasks
- [x] Scaffold all required deliverables
- [x] Author main harness + 4 sub-skills
- [x] Define scoring dimensions: Evidence quality, Risk magnitude, Penetrance/Actionability, Test validity, Counseling need
- [ ] Expand SECOND-KNOWLEDGE-BRAIN with first live crawl
- [ ] Add 5+ more regression scenarios

## Related Root Docs
- `PROJECT-detail.md` — full technical spec
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` — phase roadmap
- `SECOND-KNOWLEDGE-BRAIN.md` — living knowledge base
