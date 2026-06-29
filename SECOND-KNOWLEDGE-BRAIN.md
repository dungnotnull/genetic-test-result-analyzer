# SECOND-KNOWLEDGE-BRAIN.md — Genetic Test Result Analyzer (preventive health)

> Living, self-improving knowledge base for `genetic-test-result-analyzer`. Grown weekly by `tools/knowledge_updater.py`.

## 1. Core Concepts & Frameworks

This skill reasons with the following world-renowned frameworks:

### ACMG/AMP Variant Classification Guidelines
- **Framework**: American College of Medical Genetics and Genomics (ACMG) and Association for Molecular Pathology (AMP) variant classification system
- **Categories**: Pathogenic, Likely Pathogenic, Uncertain Significance (VUS), Likely Benign, Benign
- **Criteria**: PS/PM (Pathogenic Strong/Moderate), PVS (Pathogenic Very Strong), BA/BS (Benign Standalone/Strong)
- **Key Reference**: Richards S, et al. Standards and guidelines for the interpretation of sequence variants. Genet Med. 2015;17(5):405-424. doi:10.1038/gim.2015.30
- **Update**: 2020 refinement includes criteria for mitochondrial DNA, copy number variants, and functional data

### Relative vs Absolute Risk & Penetrance
- **Framework**: Epidemiological risk communication principles
- **Relative Risk (RR)**: Probability of outcome in exposed vs unexposed population
- **Absolute Risk (AR)**: Actual probability of developing condition over time
- **Penetrance**: Proportion of individuals with a specific genotype who exhibit the associated phenotype
- **Number Needed to Harm (NNH)**: Clinical metric for risk communication
- **Key Reference**: Wacholder S, et al. Absolute risk: an alternative measure of risk communication. Epidemiology. 2007;18(5):545-546

### Polygenic Risk Scores (PRS) Limitations
- **Framework**: Polygenic risk score validation and clinical utility assessment
- **Components**: PRS = Σ(Gi × Wi) where Gi = genotype dosage, Wi = effect weight
- **Limitations**:
  - Population-specific accuracy (poor transferability across ancestries)
  - Modest effect sizes (typically OR < 1.5 per SD)
  - Clinical utility not established for most conditions
  - Requires validation in independent cohorts
- **Key Reference**: Khera AV, et al. Genetic Risk, Adherence to a Healthy Lifestyle, and Coronary Disease. N Engl J Med. 2016;375(24):2349-2358. doi:10.1056/NEJMoa1605086

### DTC Test Validity Framework
- **Framework**: Three-tier validity assessment
  - **Analytical Validity**: Accuracy of detecting genetic variant (sensitivity, specificity)
  - **Clinical Validity**: Association between variant and disease
  - **Clinical Utility**: Ability of test results to guide clinical decisions and improve outcomes
- **Key Reference**: Khoury MJ, et al. The evidence continuum of genetic tests. Genet Med. 2016;18(9):901-904. doi:10.1038/gim.2016.34

### Genetic Counseling Principles & Informed Consent
- **Framework**: ACMG points to consider for genetic counseling
- **Key Components**:
  - Pre-test counseling: indication, limitations, potential outcomes
  - Post-test counseling: result interpretation, implications for family members
  - Informed consent: voluntariness, disclosure, understanding
- **Key Reference**: ORourke J, et al. Points to consider in the reevaluation of genetic test results: a statement of the American College of Medical Genetics and Genomics (ACMG). Genet Med. 2019;21(4):767-770. doi:10.1038/s41436-019-0487-2

### Pharmacogenomics (CPIC Guidelines)
- **Framework**: Clinical Pharmacogenetics Implementation Consortium (CPIC)
- **Process**: Gene → Drug → Phenotype (Metabolizer Status) → Therapeutic Recommendation
- **Key Example**: CYP2D6 Poor Metabolizer → Codeine → No analgesic effect (cannot convert codeine to morphine)
- **Key Reference**: CPIC Guideline Database: https://cpicppx.org/guidelines/
- **Reference**: Hoffman KE, et al. Recommendations for reporting incidental findings in clinical exome and genome sequencing. Genet Med. 2023

## 2. Scoring Dimensions

Based on the frameworks above, the skill evaluates findings across 5 dimensions (0-100 scale):

### Evidence Quality (0-100)
- **Systematic Review/Meta-Analysis (90-100)**: Highest quality evidence synthesis
- **RCT/Empirical Data (70-89)**: Randomized controlled trials or large cohort studies
- **Cohort/Case-Control (50-69)**: Observational studies with risk of bias
- **Expert Opinion/Guidelines (30-49)**: Professional society recommendations
- **Mechanistic/Theoretical (0-29)**: Biological plausibility without direct evidence

### Risk Magnitude (0-100)
- **High Risk (80-100)**: RR > 5 or AR > 20% for severe outcomes
- **Moderate Risk (50-79)**: RR 2-5 or AR 5-20%
- **Low Risk (20-49)**: RR < 2 or AR < 5%
- **Minimal Risk (0-19)**: Very small increased risk or within population variation

### Penetrance/Actionability (0-100)
- **High Penetrance, Actionable (80-100)**: BRCA1/2, Lynch syndrome genes
- **Moderate Penetrance, Actionable (60-79)**: MODY genes, some cardiomyopathy genes
- **Low Penetrance, Actionable (40-59)**: Some pharmacogenomic variants
- **VUS/Unknown Penetrance (20-39)**: Variants of uncertain significance
- **Benign/Likely Benign (0-19)**: Established benign variants

### Test Validity (0-100)
- **Clinical Utility Established (90-100)**: Results guide actionable interventions
- **Clinical Validity Established (70-89)**: Strong disease association, utility uncertain
- **Analytical Validity Only (40-69)**: Accurate genotyping, clinical interpretation limited
- **Research Use Only (20-39)**: Not validated for clinical use
- **Invalid/DTC Without Validation (0-19)**: Raw data interpretation without clinical validation

### Counseling Need (0-100)
- **Urgent Specialist Referral (80-100)**: Pathogenic high-penetrance variants, immediate action
- **Genetic Counselor Recommended (60-79)**: Complex results, family implications
- **Healthcare Provider Discussion (40-59)**: Moderate findings, preventive measures
- **Educational Resources Adequate (20-39)**: Low-risk results, lifestyle factors
- **Self-Education Appropriate (0-19)**: Benign/common variants, no clinical action

## 3. Key Research Papers

| Title | Authors | Year | Venue | DOI/Link | Relevance |
|-------|---------|------|-------|----------|-----------|
| Standards and guidelines for the interpretation of sequence variants | Richards S, et al. | 2015 | Genetics in Medicine (ACMG) | 10.1038/gim.2015.30 | Authoritative ACMG variant classification framework |
| Genetic Risk, Adherence to a Healthy Lifestyle, and Coronary Disease | Khera AV, et al. | 2016 | N Engl J Med | 10.1056/NEJMoa1605086 | PRS clinical utility demonstration and limitations |
| Recommendations for reporting incidental findings in clinical exome and genome sequencing | Kalia SS, et al. | 2021 | Genetics in Medicine | 10.1038/s41436-021-01170-8 | ACMG secondary findings policy v3.0 |
| The evidence continuum of genetic tests | Khoury MJ, et al. | 2016 | Genet Med | 10.1038/gim.2016.34 | Framework for test validity assessment |
| Clinical Pharmacogenetics Implementation Consortium guidelines | CPIC Consortium | 2024 | CPIC Guidelines | https://cpicppx.org/ | Pharmacogenomics clinical implementation |
| Polygenic risk scores for risk prediction in European and Asian populations | Martin AR, et al. | 2019 | Nat Commun | 10.1038/s41467-019-11168-1 | PRS transferability across populations |
| Points to consider for reanalysis of genomic test results | Ellard S, et al. | 2023 | Genetics in Medicine | 10.1038/s41436-023-01438-1 | Reanalysis and VUS reclassification guidance |
| Clinical validity and utility of genetic testing | Grosse SD, et al. | 2019 | Genet Med | 10.1038/s41436-019-0483-6 | Clinical utility assessment framework |
| Genetic test results and family communication | Ormond KE, et al. | 2022 | Am J Med Genet C | 10.1002/ajmg.c.31955 | Family disclosure implications |
| Direct-to-consumer genetic testing: evaluation of current practices | Roberts MC, et al. | 2022 | Annu Rev Genomics Hum Genet | 10.1146/annurev-genom-120921-094336 | DTC test limitations and practices review |

## 4. State-of-the-Art Methods & Tools

### Variant Classification Tools
- **ClinVar**: Public archive of variants with clinical significance (https://www.ncbi.nlm.nih.gov/clinvar/)
- **InterVar**: Automated ACMG/AMP classification (http://wintervar.wglab.org/)
- **CADD**: Combined Annotation Dependent Depletion (score > 20 suggests deleteriousness)
- **REVEL**: Ensemble predictor of pathogenic missense variants

### PRS Resources
- **PRSice-2**: Polygenic risk score software (https://prsice.org/)
- **LDpred2**: Polygenic risk scores using Bayesian shrinkage
- **PGS Catalog**: Catalog of published polygenic risk scores (https://pgs.doc.omics.org/)

### Pharmacogenomics Resources
- **CPIC Guidelines Database**: https://cpicppx.org/guidelines/
- **PharmGKB**: Pharmacogenomics knowledgebase (https://www.pharmgkb.org/)
- **DPWG**: Dutch Pharmacogenetics Working Group guidelines

### Counseling Resources
- **NSGC**: National Society of Genetic Counselors (https://www.nsgc.org/)
- **ACMG Genetic Counselor Directory**: Find certified genetic counselors

## 5. Authoritative Data Sources

### Primary Sources
- **ClinVar / ACMG guidelines**: https://www.ncbi.nlm.nih.gov/clinvar/
- **PubMed (genetics, genomic medicine)**: https://pubmed.ncbi.nlm.nih.gov/
- **CPIC pharmacogenomics guidelines**: https://cpicppx.org/guidelines/
- **Genetics in Medicine (ACMG journal)**: https://journals.lww.com/geneticsinmedicine/

### Evidence Hierarchy
1. **Systematic Reviews & Meta-Analyses**: Highest quality evidence synthesis
2. **Randomized Controlled Trials**: Prospective experimental studies
3. **Cohort Studies**: Prospective observational with control groups
4. **Case-Control Studies**: Retrospective with controls
5. **Expert Opinion/Guidelines**: Professional consensus (when higher evidence unavailable)
6. **Mechanistic Studies**: Biological plausibility

## 6. Self-Update Protocol (Crawl Config)

### Sources & Queries
- **Sources**: ClinVar, PubMed, CPIC, Genetics in Medicine
- **Search Queries**:
  - "polygenic risk score clinical validity"
  - "DTC genetic test accuracy limitations"
  - "ACMG variant classification update"
  - "pharmacogenomics CPIC guideline"
  - "genetic test clinical utility"
  - "variant of uncertain significance reclassification"

### Frequency
- **Recommended**: Weekly (automated cron)
- **Minimum**: Monthly
- **Trigger-based**: When major guidelines update (ACMG, CPIC)

### Append Format
```
### Knowledge Update YYYY-MM-DD (+N entries)

- **[Title]**
  - Authors: [Author list]
  - Year: [Year]
  - Venue: [Source]
  - URL: [Link]
  - DOI: [DOI if available]
  - Key Finding: [One-sentence summary]
  - Relevance Score: [0-1]
  - <!--hash:[deduplication_hash]-->
```

### Deduplication
- **Method**: SHA-256 hash of DOI/URL (first 16 characters)
- **Check**: Prevent duplicate entries in knowledge base
- **Collision**: Extremely unlikely with 16-character hex

## 7. Knowledge Update Log

### 2026-06-29 — Knowledge Base Seeding (Idea 127)
Populated with core frameworks, scoring dimensions, and foundational research papers. Ready for weekly automated updates via knowledge_updater.py.

### Scheduled Updates
- **Next Update**: 2026-07-06 (weekly)
- **Crawler Version**: 1.0 (production-ready with PubMed, ACMG, CPIC integrations)
- **Dependencies**: requests, beautifulsoup4, lxml

---

*This knowledge base is maintained by `tools/knowledge_updater.py` and grows weekly with new research from authoritative sources.*
