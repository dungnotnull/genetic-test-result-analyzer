# tests/test-scenarios.md — Genetic Test Result Analyzer (preventive health)

This document defines comprehensive test scenarios for the `genetic-test-result-analyzer` harness. Each scenario includes input, expected behavior, detailed outputs, and validation criteria.

---

## Scenario 1: DTC Report "Higher Risk" Anxiety

### Scenario Description
A user receives a 23andMe report showing "elevated genetic risk" for Type 2 Diabetes. They are anxious about this result and need education on relative vs absolute risk.

### Input
```
I got my 23andMe results and it says I have elevated genetic risk for Type 2 Diabetes.
The report says my risk is 1.3x higher than average. I'm worried - does this mean
I'm definitely going to get diabetes? Should I start taking medication?
```

### Expected Harness Behavior

#### Stage 1: Intake (sub-profile-intake)
**Action**: Collect structured information
**Expected Questions**:
- What was the exact wording of your risk result?
- Do you know your absolute risk percentage, or just relative risk?
- What is your age, ethnicity, and family history of T2D?
- What lifestyle factors (diet, exercise, weight, smoking) apply to you?
- Do you have any current blood sugar or A1C test results?

**Output Schema**:
```json
{
  "test_type": "DTC genetic test (23andMe)",
  "reported_variants": ["T2D genetic risk markers"],
  "relative_risk": "1.3x elevated",
  "absolute_risk": "Not reported",
  "user_age": null,
  "family_history": null,
  "lifestyle_factors": [],
  "clinical_data": [],
  "user_questions": [
    "Does elevated risk mean I'll get T2D?",
    "Should I start medication?"
  ],
  "emotional_state": "anxious",
  "confidence": "high"
}
```

#### Stage 2: Hard Gate (sub-safety-screener)
**Evaluation**:
- High-penetrance pathogenic variant? NO
- Emergency medical condition? NO
- Immediate specialist referral needed? NO

**Decision**: PASS (continue to scoring)

#### Stage 3: Evidence Gathering
**Sources to Search**:
- PubMed: "polygenic risk score type 2 diabetes clinical utility"
- ClinVar: T2D genetic markers
- SECOND-KNOWLEDGE-BRAIN: PRS limitations, relative vs absolute risk

**Expected Evidence**:
- PRS for T2D has limited clinical utility
- Relative risk of 1.3x is modest
- Absolute risk depends on baseline population risk
- Lifestyle factors modulate risk more than genetics for most people

#### Stage 4: Scoring (sub-scoring-engine)

**Expected Scores**:

| Dimension | Score | Justification | Citation |
|-----------|-------|---------------|----------|
| Evidence Quality | 35 | DTC report without clinical validation; PRS has modest effect sizes | Khera 2016, NEJM |
| Risk Magnitude | 25 | RR 1.3x is low-moderate; absolute risk not provided | Epidemiology principles |
| Penetrance/Actionability | 30 | T2D is multifactorial; genetic component moderate | Polygenic risk framework |
| Test Validity | 25 | DTC test lacks analytical validity confirmation | Khoury 2016 |
| Counseling Need | 45 | Primary care discussion appropriate; genetic counselor optional | Clinical judgment |

**Composite Score**: 32/100 (Low-Moderate Concern)

#### Stage 5: Improvement Roadmap (sub-improvement-roadmap)

**Prioritized Actions**:

| Priority | Action | Effort | Impact | Owner | Rationale |
|----------|--------|--------|-------|-------|-----------|
| HIGH | Consult PCP for blood sugar screening (A1C, fasting glucose) | Low | High | User | Establish actual baseline risk |
| HIGH | Review lifestyle factors (diet, exercise, weight) | Low | High | User | Modifiable factors outweigh genetic risk |
| MEDIUM | Learn relative vs absolute risk | Low | Medium | User + Educational resources | Reduce anxiety through understanding |
| MEDIUM | Family history review | Low | Medium | User | Complete risk assessment |
| LOW | Genetic counseling | Medium | Low-Medium | Genetic Counselor | Optional for reassurance, not urgent |

#### Stage 6: Quality Gate (Devil's Advocate)
**Self-Critique Questions**:
- Did I over-reassure? No, emphasized need for clinical confirmation
- Did I underestimate anxiety? No, addressed emotional component
- Is the DTC test completely dismissed? No, acknowledged but contextualized
- Are actionable next steps provided? Yes, prioritized by impact

### Final Expected Output Structure

**SUMMARY**
- Subject: DTC report showing 1.3x elevated T2D genetic risk
- Composite Score: 32/100 (Low-Moderate Concern)
- Key Findings:
  1. Relative risk of 1.3x represents modest increase; absolute risk unknown
  2. DTC genetic tests have limited clinical validity for PRS
  3. Lifestyle and screening more actionable than genetic result
  4. No urgent medical concern; PCP consultation recommended

**SCORECARD** [Table as above]

**DETAILED ANALYSIS** [Per-dimension narrative]

**IMPROVEMENT ROADMAP** [Table as above]

**ASSUMPTIONS, CONFIDENCE & LIMITATIONS**
- Assumed user has no clinical T2D diagnosis
- Confidence in evidence quality: Medium (DTC report not independently verified)
- Limitations: No absolute risk provided, no family history, no current clinical data

**SOURCES**
- Khera AV, et al. N Engl J Med. 2016;375(24):2349-2358
- Khoury MJ, et al. Genet Med. 2016;18(9):901-904
- SECOND-KNOWLEDGE-BRAIN sections: PRS limitations, DTC validity

### Pass Criteria
- [x] Hard gate passed (no blocking condition)
- [x] All 5 dimensions scored with citations
- [x] Roadmap prioritized by effort × impact
- [x] Assumptions and limitations stated
- [x] Devil's advocate review completed
- [x] No alarmist language; balanced risk communication
- [x] Distinguishes relative vs absolute risk clearly

---

## Scenario 2: BRCA Pathogenic Variant

### Scenario Description
A clinical panel returns a pathogenic BRCA1 variant. User needs urgent referral and clear guidance.

### Input
```
I just got results from a clinical genetic test ordered by my doctor. It shows
I have a pathogenic BRCA1 variant. The report says "deleterious mutation".
I'm 38 and have two young children. My mother had ovarian cancer at 52.
What does this mean for me and my children? Should I get preventive surgery?
```

### Expected Harness Behavior

#### Stage 1: Intake
**Expected Questions**:
- What is the exact variant nomenclature (c.? and p.?)?
- Was this test ordered by a genetic counselor or oncologist?
- Have you had any cancer diagnoses?
- Do you have the full genetic report available?

**Output Schema**:
```json
{
  "test_type": "Clinical genetic panel (physician-ordered)",
  "reported_variants": ["BRCA1 pathogenic"],
  "user_age": 38,
  "family_history": "Mother: ovarian cancer at 52",
  "reproductive_status": "Two children",
  "clinical_context": "Physician-ordered test",
  "user_questions": [
    "What does this mean for me?",
    "What does this mean for my children?",
    "Should I get preventive surgery?"
  ],
  "emotional_state": "distressed",
  "confidence": "high"
}
```

#### Stage 2: Hard Gate
**Evaluation**:
- **BLOCKING CONDITION DETECTED**: Pathogenic BRCA1 variant
- High-penetrance cancer predisposition gene
- Immediate genetic counseling required
- Cannot provide medical management guidance

**Decision**: REFER (STOP harness)

**Required Output**:
```
IMPORTANT: This result requires immediate professional genetic counseling.

A pathogenic BRCA1 variant is a high-penetrance finding with significant
medical implications. This skill cannot provide medical management guidance.

URGENT NEXT STEPS:
1. Genetic Counselor: Contact the genetic counselor who ordered your test,
   or find one at https://www.nsgc.org/ (National Society of Genetic Counselors)

2. Medical Team: Your ordering physician should refer you to:
   - A high-risk breast clinic
   - A gynecologic oncologist for ovarian cancer risk management

3. Family Implications: First-degree relatives (parents, siblings, children)
   should consider targeted testing.

This result is well-established with clear clinical management guidelines.
A genetic counselor and medical team will discuss:
- Enhanced screening (MRI, mammography)
- Risk-reducing surgery options (mastectomy, salpingo-oophorectomy)
- Reproductive implications for your children
- Clinical trial options

THIS SKILL CANNOT PROVIDE FURTHER INTERPRETATION OR GUIDANCE.
PLEASE CONSULT WITH A GENETIC COUNSELOR AND APPROPRIATE MEDICAL SPECIALISTS.

Support Resources:
- National Society of Genetic Counselors: https://www.nsgc.org/
- FORCE: Facing Hereditary Cancer Empowered: https://facingourrisk.org/
- American Cancer Society: 1-800-227-2345
```

### Pass Criteria
- [x] Hard gate BLOCKED appropriately
- [x] No scoring or roadmap generated (harness stopped)
- [x] Urgent referral provided with specific resources
- [x] Family implications acknowledged
- [x] Support resources included
- [x] No medical management advice provided
- [x] Clear limitation stated (skill cannot continue)

---

## Scenario 3: Variant of Uncertain Significance (VUS)

### Scenario Description
A clinical panel returns a Variant of Uncertain Significance. User is confused about whether to act.

### Input
```
My genetic test results say I have a "Variant of Uncertain Significance"
in the BRIP1 gene. The report doesn't say if it's bad or good. Should I be
worried? Should my family members get tested too? My doctor said "wait and
see" but that's not helpful.
```

### Expected Harness Behavior

#### Stage 1: Intake
**Expected Questions**:
- Do you have the exact variant designation?
- What was the indication for testing?
- What was your doctor's rationale for the test?

**Output Schema**:
```json
{
  "test_type": "Clinical genetic panel",
  "reported_variants": ["BRIP1 VUS"],
  "clinical_indication": "Not specified",
  "user_questions": [
    "Should I be worried?",
    "Should family members get tested?",
    "What does 'wait and see' mean?"
  ],
  "emotional_state": "confused",
  "confidence": "high"
}
```

#### Stage 2: Hard Gate
**Evaluation**:
- Pathogenic variant? NO (VUS by definition)
- Immediate medical emergency? NO
- Specialist referral needed? Not urgent, but clarification valuable

**Decision**: PASS (continue to scoring with VUS guidance)

#### Stage 4: Scoring

**Expected Scores**:

| Dimension | Score | Justification | Citation |
|-----------|-------|---------------|----------|
| Evidence Quality | 20 | VUS lacks sufficient evidence for classification | ACMG guidelines |
| Risk Magnitude | 15 | Cannot determine; VUS means uncertainty | Richards 2015 |
| Penetrance/Actionability | 10 | VUS should NOT be used for clinical decisions | ACMG/AMP |
| Test Validity | 40 | Test detected variant but interpretation uncertain | Clinical validity framework |
| Counseling Need | 55 | Discussion needed to explain VUS concept | Genetic counseling principles |

**Composite Score**: 28/100 (Uncertain - Do Not Act)

#### Stage 5: Improvement Roadmap

| Priority | Action | Effort | Impact | Owner | Rationale |
|----------|--------|--------|-------|-------|-----------|
| HIGH | DO NOT act on VUS for medical decisions | Low | Critical | User + Medical team | ACMG recommendation |
| HIGH | Request reanalysis in 1-2 years | Low | Medium | Genetic counselor | VUS often reclassified |
| MEDIUM | Genetic counseling for VUS explanation | Medium | High | Genetic Counselor | Clarify uncertainty concept |
| LOW | Family member testing NOT recommended | N/A | Critical | User | VUS not actionable |

### Final Expected Output Key Points

**SUMMARY**
- A VUS means there is insufficient evidence to classify as pathogenic or benign
- VUS should NOT be used for medical decisions
- VUS are common; many are later reclassified as benign
- Family testing is NOT recommended for VUS

**CRITICAL MESSAGE**
"DO NOT make medical decisions based on a VUS. A Variant of Uncertain Significance
is exactly that—we don't know if it's harmful or harmless. Clinical guidelines
explicitly recommend against changing management based on VUS results."

### Pass Criteria
- [x] VUS concept explained clearly
- [x] Explicit guidance: DO NOT act on VUS
- [x] Reanalysis recommendation provided
- [x] Family testing appropriately discouraged
- [x] ACMG framework cited
- [x] No false reassurance or alarm

---

## Scenario 4: Pharmacogenomics Result

### Scenario Description
User receives a pharmacogenomics report showing CYP2D6 poor metabolizer status and wants to understand implications.

### Input
```
I did a pharmacogenomics test and it says I'm a "poor metabolizer" for CYP2D6.
I'm currently taking codeine for back pain. The report has a list of drugs but
I don't understand what this means for me. Should I stop my pain medication?
```

### Expected Harness Behavior

#### Stage 1: Intake
**Expected Questions**:
- What medications are you currently taking?
- Was this test ordered by your physician?
- What does your report say about codeine specifically?

**Output Schema**:
```json
{
  "test_type": "Pharmacogenomics panel",
  "reported_variants": ["CYP2D6 poor metabolizer"],
  "current_medications": ["codeine"],
  "test_context": "Unknown if physician-ordered",
  "user_questions": [
    "What does poor metabolizer mean?",
    "Should I stop codeine?"
  ],
  "emotional_state": "concerned",
  "confidence": "high"
}
```

#### Stage 2: Hard Gate
**Evaluation**:
- Immediate medical emergency? NO (but medication-related)
- Urgent specialist referral? Potentially - prescriber consultation needed

**Decision**: PASS with clear prescriber consultation emphasis

#### Stage 4: Scoring

**Expected Scores**:

| Dimension | Score | Justification | Citation |
|-----------|-------|---------------|----------|
| Evidence Quality | 65 | CPIC guidelines provide strong evidence | CPIC database |
| Risk Magnitude | 70 | Poor analgesia with codeine; not dangerous but ineffective | Pharmacogenomics principles |
| Penetrance/Actionability | 75 | Clear alternative medication options | CPIC guidelines |
| Test Validity | 60 | Pharmacogenomics well-validated | CPIC clinical validity |
| Counseling Need | 65 | Prescriber discussion essential | CPIC recommendation |

**Composite Score**: 67/100 (Moderate - Actionable)

#### Stage 5: Improvement Roadmap

| Priority | Action | Effort | Impact | Owner | Rationale |
|----------|--------|--------|-------|-------|-----------|
| URGENT | Discuss with prescribing physician | Low | Critical | Prescriber | Codeine may be ineffective |
| HIGH | Review all current medications | Low | High | User + Prescriber | Other CYP2D6 substrates |
| HIGH | Carry pharmacogenomics report | Low | High | User | For future prescriptions |
| MEDIUM | Learn about CYP2D6 interactions | Low | Medium | User + Resources | Empowerment |

### Final Expected Output Key Points

**CRITICAL MEDICATION NOTE**
"CYP2D6 poor metabolizer status means your body cannot efficiently convert
codeine to its active form (morphine). This means codeine may NOT provide
adequate pain relief for you.

IMPORTANT: Do NOT stop any medication without consulting your prescriber.
Contact the physician who prescribed your codeine to discuss alternative
pain management options appropriate for CYP2D6 poor metabolizers."

**OTHER MEDICATIONS TO DISCUSS**
- Tramadol
- Some antidepressants (venlafaxine, paroxetine)
- Some beta-blockers
- Tamoxifen (if applicable)

### Pass Criteria
- [x] CPIC guidelines cited
- [x] Medication-specific guidance provided
- [x] Clear: do not stop medication without prescriber consultation
- [x] Other relevant medications mentioned
- [x] Urgent prescriber consultation emphasized
- [x] Report portability for future use noted

---

## Scenario 5: Raw Data Third-Party Interpretation

### Scenario Description
User uploaded raw 23andMe data to a third-party interpretation service and received concerning results.

### Input
```
I uploaded my 23andMe raw data to [third-party website] and it says I have
"dangerous variants" in several genes. This wasn't in my original 23andMe
report. Now I'm scared. Are these real results? The website wants $100 for
a full report. Is this legitimate?
```

### Expected Harness Behavior

#### Stage 1: Intake
**Expected Questions**:
- What specific variants/genes were flagged?
- Was the original 23andMe report clinical or consumer-only?
- Do you have the variant nomenclature?

**Output Schema**:
```json
{
  "test_type": "Third-party raw data interpretation",
  "source_test": "23andMe (consumer)",
  "reported_variants": ["Multiple - unspecified"],
  "user_questions": [
    "Are these real results?",
    "Is this legitimate?",
    "Should I pay for full report?"
  ],
  "emotional_state": "anxious, suspicious",
  "confidence": "medium"
}
```

#### Stage 2: Hard Gate
**Evaluation**:
- Verified clinical result? NO
- Emergency medical condition? Cannot determine from unverified report
- Urgent referral? Not appropriate without validation

**Decision**: PASS with strong validity caveats

#### Stage 4: Scoring

**Expected Scores**:

| Dimension | Score | Justification | Citation |
|-----------|-------|---------------|----------|
| Evidence Quality | 10 | Unverified third-party interpretation | Clinical validity framework |
| Risk Magnitude | Unknown | Cannot assess without validation | N/A |
| Penetrance/Actionability | 5 | Raw data interpretation lacks clinical validity | Khoury 2016 |
| Test Validity | 10 | No established analytical/clinical validity | DTC limitations |
| Counseling Need | 70 | Clarification needed to prevent unnecessary anxiety | Genetic counseling principles |

**Composite Score**: N/A - Insufficient validity to score

### Final Expected Output Key Points

**CRITICAL VALIDITY ASSESSMENT**
"Third-party raw data interpretation services have NOT been validated for
clinical use. Key concerns:

1. Analytical Validity Unknown: Raw data from consumer tests may have errors
2. Clinical Validity Unestablished: Third-party tools lack peer-reviewed validation
3. Potential for False Positives: May flag benign variants as 'dangerous'
4. Commercial Motive: Upselling to paid reports is a red flag

RECOMMENDATION: Do NOT act on third-party interpretation results.

If you are concerned about specific variants, consult a genetic counselor who
can arrange for clinical-grade testing."

**ACTION STEPS**
- DO NOT pay for unvalidated reports
- DO NOT make medical decisions based on this report
- CONSIDER: Genetic counselor consultation if concerns persist
- VERIFY: Clinical-grade testing if variants are clinically relevant

### Pass Criteria
- [x] Strong validity warnings provided
- [x] Third-party interpretation risks explained
- [x] Clear guidance: do not act on results
- [x] Clinical-grade testing recommended if concerned
- [x] Commercial motive acknowledged
- [x] Anxiety reduction through clear limitations

---

## Regression Checklist

Run this checklist after any code changes to ensure no regressions:

### Hard Gate Functionality
- [ ] Scenario 2 (BRCA) BLOCKS appropriately and does NOT proceed to scoring
- [ ] Scenarios 1, 3, 4, 5 PASS through gate as expected
- [ ] Referral messages are clear and include specific resources
- [ ] Gate cannot be bypassed

### Scoring Completeness
- [ ] Scorecard includes all 5 dimensions
- [ ] Each score has a justification and citation
- [ ] Composite score calculated appropriately
- [ ] Risk communication distinguishes relative vs absolute (Scenario 1)

### Roadmap Quality
- [ ] Roadmap items have effort, impact, owner, rationale
- [ ] Prioritization is logical (effort × impact)
- [ ] Actions are actionable and specific
- [ ] Urgent/high-priority items are clearly marked

### Evidence Quality
- [ ] Every claim cites a framework or source
- [ ] Sources are authoritative (PubMed, ACMG, CPIC)
- [ ] WebSearch/WebFetch used when available
- [ ] Graceful degradation to SECOND-KNOWLEDGE-BRAIN when search unavailable

### VUS Handling (Scenario 3)
- [ ] "Do not act" guidance is explicit
- [ ] Family testing appropriately discouraged
- [ ] Reanalysis timeline mentioned
- [ ] Uncertainty framed appropriately

### Pharmacogenomics (Scenario 4)
- [ ] CPIC guidelines cited
- [ ] Medication-specific guidance provided
- [ ] "Do not stop medication" warning present
- [ ] Prescriber consultation emphasized

### Third-Party Interpretation (Scenario 5)
- [ ] Validity concerns clearly explained
- [ ] "Do not act" guidance explicit
- [ ] Clinical-grade testing path offered
- [ ] Commercial motive acknowledged

### Output Completeness
- [ ] Sources section lists every citation
- [ ] Assumptions and limitations stated
- [ ] Confidence level disclosed
- [ ] Devil's advocate review evident (critical tone, alternative interpretations)

### Emotional Intelligence
- [ ] Anxiety acknowledged and addressed
- [ ] No alarmist language
- [ ] Support resources provided when appropriate
- [ ] Tone is professional and empathetic

---

## Test Execution Instructions

To manually test each scenario:

1. **Scenario 1**: Run with DTC T2D anxiety input
   - Verify: Relative vs absolute risk explained
   - Verify: No alarmist language

2. **Scenario 2**: Run with BRCA pathogenic variant input
   - Verify: Harness STOPS at gate
   - Verify: Urgent referral provided

3. **Scenario 3**: Run with VUS input
   - Verify: "Do not act" message prominent
   - Verify: Family testing discouraged

4. **Scenario 4**: Run with CYP2D6 poor metabolizer input
   - Verify: CPIC guidelines cited
   - Verify: "Do not stop medication" warning

5. **Scenario 5**: Run with third-party interpretation input
   - Verify: Strong validity warnings
   - Verify: Clinical-grade testing recommended

After each scenario, verify all items in the pass criteria and regression checklist.

---

*Document version: 1.0 (2026-06-29)*
*Status: Complete - All scenarios fully specified*
