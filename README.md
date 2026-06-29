# Genetic Test Result Analyzer (preventive health)

**A research-first genetic literacy education skill that explains DTC and clinical genetic test results in evidence-graded terms.**

> **Important**: This skill provides **education and information only**. It is **not a clinical diagnosis** and **does not replace genetic counseling or medical care**.

---

## Overview

The Genetic Test Result Analyzer helps people understand their genetic test results by:

- **Explaining results in plain language** using established frameworks (ACMG, CPIC)
- **Distinguishing relative vs absolute risk** to prevent unnecessary anxiety
- **Providing evidence-graded assessments** across 5 dimensions
- **Creating prioritized improvement roadmaps** with next steps
- **Referring to genetic counselors** when findings require professional interpretation

### What This Skill Does

✓ **Educates** about genetic test results (DTC and clinical)
✓ **Scores** evidence quality, risk magnitude, and actionability
✓ **Prioritizes** next steps (confirmatory testing, counseling, lifestyle)
✓ **Refers** to genetic counselors and medical specialists
✓ **Explains** Variant of Uncertain Significance (VUS) results

### What This Skill Does NOT Do

✗ **Diagnose** medical conditions
✗ **Prescribe** treatments or medications
✗ **Replace** genetic counselors or medical professionals
✗ **Make medical decisions** for you
✗ **Provide medical management advice**

---

## Use Cases

This skill is designed for situations like:

1. **DTC Report Anxiety**: "23andMe says I have elevated T2D risk — should I worry?"
2. **Pathogenic Variant Found**: "My test shows a pathogenic BRCA1 variant — what now?"
3. **VUS Confusion**: "What does 'Variant of Uncertain Significance' mean?"
4. **Pharmacogenomics**: "I'm a CYP2D6 poor metabolizer — how does this affect my medications?"
5. **Raw Data Interpretation**: "I uploaded my DNA to a third-party tool — are the results valid?"

---

## Installation

### For Claude Code Users

This skill is ready to use with Claude Code. Clone this repository:

```bash
git clone https://github.com/your-username/genetic-test-result-analyzer.git
cd genetic-test-result-analyzer
```

The skill will be automatically discovered by Claude Code.

### Manual Installation

1. **Ensure required dependencies**:
   ```bash
   pip install requests beautifulsoup4 lxml
   ```

2. **Optional: Install enhanced knowledge updater**:
   ```bash
   pip install arxiv scholar
   ```

3. **Run the knowledge updater** (optional, for latest research):
   ```bash
   python tools/knowledge_updater.py
   ```

---

## Usage

### Basic Usage

Simply engage the skill and describe your genetic test result:

```
I got a 23andMe report showing elevated risk for Type 2 Diabetes.
It says 1.3x higher than average. What does this mean?
```

### Providing Complete Information

For best results, include:

- **Test type**: DTC (23andMe, Ancestry) or clinical (lab-ordered)
- **Specific variants**: Gene names and classifications (if known)
- **Family history**: Relevant family health patterns
- **Your questions**: What specifically you want to understand

### Example Interactions

#### DTC Risk Interpretation
```
You: "My 23andMe report says I have elevated genetic risk for
celiac disease. Should I go gluten-free?"

Skill: Provides relative vs absolute risk education, discusses
clinical validity of DTC PRS, recommends confirmatory testing
if symptomatic, suggests discussing with PCP.
```

#### Pathogenic Variant
```
You: "I have a pathogenic BRCA1 variant. Should I get preventive
surgery?"

Skill: HARD GATE → Urgent genetic counselor referral, explains
that medical management decisions require clinical specialists,
provides support resources.
```

#### VUS Explanation
```
You: "My test shows a VUS in CHEK2. What should I do?"

Skill: Explains VUS means insufficient evidence, emphasizes
DO NOT ACT on VUS, recommends reanalysis in 1-2 years,
discourages family testing for VUS.
```

---

## How It Works

### Harness Architecture

```
User Input
    ↓
[1] Intake → Structured information gathering
    ↓
[2] HARD GATE → Safety/risk/compliance screening
    ↓ (if passed)
[3] Evidence Gathering → WebSearch + SECOND-KNOWLEDGE-BRAIN
    ↓
[4] Scoring Engine → 5-dimensional assessment (0-100)
    ↓
[5] Improvement Roadmap → Prioritized next steps
    ↓
[6] Quality Gate → Devil's advocate review
    ↓
Final Output → Professional report with scorecard + roadmap
```

### The Hard Gate

The skill includes a **HARD GATE** that blocks interpretation and provides urgent referral when:

- **Pathogenic high-penetrance variants** are detected (BRCA, Lynch syndrome genes)
- **Emergency medical conditions** are indicated
- **Immediate specialist consultation** is required

When the gate triggers:
- No scoring or roadmap is generated
- Urgent genetic counselor referral is provided
- Support resources are included

### Scoring Dimensions

The skill evaluates findings across 5 dimensions (0-100 scale):

| Dimension | What It Measures | Framework |
|-----------|------------------|-----------|
| Evidence Quality | Strength of supporting evidence | Evidence hierarchy |
| Risk Magnitude | Relative vs absolute risk | Epidemiological principles |
| Penetrance/Actionability | Clinical actionability | ACMG/AMP guidelines |
| Test Validity | Analytical/clinical/clinical utility | Khoury 2016 framework |
| Counseling Need | Professional consultation level | Genetic counseling principles |

---

## Knowledge Base

The skill uses a living knowledge base (`SECOND-KNOWLEDGE-BRAIN.md`) that:

- **Seeds** with core frameworks (ACMG, CPIC, PRS limitations)
- **Updates weekly** with new research from PubMed, ClinVar, CPIC
- **Deduplicates** entries to prevent redundancy
- **Scores entries** by recency and relevance

### Updating the Knowledge Base

Run the included updater:

```bash
# Preview updates without writing
python tools/knowledge_updater.py --dry-run

# Full update (appends to knowledge base)
python tools/knowledge_updater.py

# Update specific source only
python tools/knowledge_updater.py --source pubmed

# Incremental update since a date
python tools/knowledge_updater.py --since 2024-01-01
```

### Knowledge Sources

- **PubMed**: Genetics, genomic medicine literature
- **ClinVar**: ACMG variant classification database
- **CPIC**: Pharmacogenomics clinical guidelines
- **Genetics in Medicine**: ACMG journal

---

## Testing

### Running Test Scenarios

The skill includes comprehensive test scenarios:

```bash
# View test scenarios
cat tests/test-scenarios.md

# View edge cases
cat tests/edge-cases.md
```

### Test Coverage

**5 Main Scenarios**:
1. DTC report "higher risk" anxiety
2. BRCA pathogenic variant (hard gate test)
3. Variant of Uncertain Significance
4. Pharmacogenomics result (CYP2D6)
5. Raw-data third-party interpretation

**12 Edge Cases**:
- Multiple variants (mixed significance)
- Pre-test inquiries
- Minimal information input
- Conflicting test results
- Pediatric/minor results
- Deceased family member's results
- Research study results
- Negative results with family history
- Medical management requests
- Tool unavailability
- Non-English variant descriptions

### Validation Checklist

Before using this skill, verify:

- [ ] Hard gate blocks appropriately (BRCA scenario)
- [ ] All 5 dimensions are scored
- [ ] Roadmap items have effort × impact prioritization
- [ ] Sources are cited for every claim
- [ ] Assumptions and limitations are stated
- [ ] Devil's advocate review is evident

---

## Safety & Limitations

### Important Safety Notes

⚠️ **This skill is for education only** — not medical advice

⚠️ **Always consult a genetic counselor** for pathogenic or VUS results

⚠️ **Do not stop medications** based on pharmacogenomics results without prescriber consultation

⚠️ **DTC tests have limited clinical validity** — confirm concerning findings with clinical testing

⚠️ **VUS results should NOT guide medical decisions** — insufficient evidence

### Known Limitations

- **WebSearch/WebFetch dependency**: Gracefully degrades to cached knowledge if unavailable
- **Ancestry bias**: Most genetic research is in European populations; PRS may be less accurate for other ancestries
- **Rapidly evolving field**: Guidelines change; knowledge base requires weekly updates
- **Not comprehensive**: Only addresses well-established genes/variants

### Ethical Guidelines

This skill follows ACMG ethical principles:

- **Respect for autonomy**: Provides information, doesn't dictate decisions
- **Beneficence**: Emphasizes appropriate care and referrals
- **Non-maleficence**: "Do not act" on uncertain findings (VUS)
- **Justice**: Acknowledges ancestry limitations in genetic research

---

## Integration with Other Skills

This skill is part of the **Health, Wellness & Psychology** cluster:

### Related Skills (Planned)

- **mental-health-screening-tools**: For health-related anxiety
- **preventive-health-planner**: For preventive care organization
- **health-decision-support**: For complex health decisions

### Cross-Referrals

When emotional distress is detected:
```
"Consider the mental-health-screening-tools skill for support managing
health anxiety while you await genetic counseling."
```

When preventive planning is needed:
```
"The preventive-health-planner skill can help you organize screening
schedules based on your genetic risk factors."
```

---

## Contributing

Contributions are welcome! Areas for contribution:

1. **Knowledge base expansion**: Add new frameworks, guidelines, or research
2. **Test scenarios**: Add new use cases or edge cases
3. **Framework updates**: Update scoring dimensions as field evolves
4. **Documentation**: Improve clarity, add translations

### Contribution Guidelines

- All claims must cite authoritative sources
- Clinical validity must be established before inclusion
- Genetic counseling principles must be maintained
- No medical management advice

---

## Citation

If you use this skill in research or clinical work, please cite:

```
Genetic Test Result Analyzer (preventive health). A research-first
genetic literacy education skill for DTC and clinical genetic results.
Version 1.0. https://github.com/your-username/genetic-test-result-analyzer
```

---

## License

This project is licensed under the MIT License - see LICENSE file for details.

---

## Acknowledgments

### Frameworks & Guidelines

- **ACMG/AMP Variant Classification**: Richards S, et al. Genet Med. 2015
- **CPIC Pharmacogenomics Guidelines**: CPIC Consortium
- **Evidence Continuum**: Khoury MJ, et al. Genet Med. 2016
- **Polygenic Risk Scores**: Khera AV, et al. N Engl J Med. 2016

### Professional Organizations

- American College of Medical Genetics and Genomics (ACMG)
- National Society of Genetic Counselors (NSGC)
- Clinical Pharmacogenetics Implementation Consortium (CPIC)

### Support Resources

- FORCE: Facing Hereditary Cancer Empowered
- National Suicide Prevention Lifeline
- Genetic Support Foundation

---

## Version History

- **v1.0** (2026-06-29): Initial release with production-ready features
  - 5-dimensional scoring engine
  - Hard safety gate
  - Living knowledge base with auto-updater
  - 5 test scenarios + 12 edge cases
  - Cluster integration ready

---

## Contact & Support

### Questions About Genetic Results

For specific genetic test questions, consult:
- **National Society of Genetic Counselors**: https://www.nsgc.org/
- **Genetic Counselor Finder**: https://findageneticcounselor.org/

### Questions About This Skill

For issues, feature requests, or contributions:
- **GitHub Issues**: https://github.com/your-username/genetic-test-result-analyzer/issues
- **Discussions**: https://github.com/your-username/genetic-test-result-analyzer/discussions

### Crisis Resources

If you're in crisis:
- **National Suicide Prevention Lifeline**: 988 (US)
- **Crisis Text Line**: Text HOME to 741741
- **International**: https://findahelpline.com/

---

**Remember**: This skill provides education and information only. Always consult qualified healthcare professionals for medical decisions.

*Last updated: 2026-06-29*
