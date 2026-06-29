# CLUSTER-INTEGRATION.md — Health, Wellness & Psychology Cluster

## Cluster Overview

The **Health, Wellness & Psychology** cluster contains skills that address preventive health, mental wellness, and health-related decision-making. Skills in this cluster share common frameworks and may reference each other for comprehensive user support.

### Cluster Members

1. **genetic-test-result-analyzer** (This Skill)
   - Interprets DTC and clinical genetic test results
   - Provides evidence-graded risk education
   - Emphasizes genetic counseling referrals

2. **mental-health-screening-tools** (Planned)
   - Mental health screening and resource connection
   - Evidence-based anxiety/depression assessment
   - Crisis resource integration

3. **preventive-health-planner** (Planned)
   - Preventive care scheduling and reminders
   - Age-appropriate health screenings
   - Lifestyle risk assessment

4. **health-decision-support** (Planned)
   - Shared decision-making frameworks
   - Treatment option comparison
   - Values clarification tools

---

## Cross-Skill Integration Points

### Integration Point 1: Mental Health Support for Genetic Results

**When**: User experiences anxiety or distress about genetic results

**Trigger**: Emotional distress keywords in intake (anxious, scared, worried, panic)

**Action**: genetic-test-result-analyzer → mental-health-screening-tools

**Example Flow**:
```
User: "I'm panicking about my BRCA1 result, I can't sleep, I'm terrified."

[genetic-test-result-analyzer]
1. Acknowledge distress and provide empathetic response
2. Still provide urgent genetic counselor referral (hard gate)
3. Suggest: "For support while you wait for your appointment, consider
   the mental-health-screening-tools skill for anxiety resources and
   crisis support options."

[mental-health-screening-tools] (if invoked)
- Provide anxiety screening tools
- Connect to crisis resources if needed
- Offer coping strategies while awaiting genetic counseling
```

**Shared Resources**:
- National Suicide Prevention Lifeline
- Crisis Text Line
- Genetic support organizations (FORCE, etc.)

### Integration Point 2: Preventive Health Action Planning

**When**: Genetic results indicate moderate-risk findings requiring preventive measures

**Trigger**: Moderate-risk genetic findings with clear preventive recommendations

**Action**: genetic-test-result-analyzer → preventive-health-planner

**Example Flow**:
```
User: "My genetic test shows elevated cholesterol risk but no urgent variants.
What should I do?"

[genetic-test-result-analyzer]
1. Score and interpret the genetic findings
2. Provide roadmap including lifestyle modifications and screening
3. Suggest: "For help organizing your preventive health plan, consider
   the preventive-health-planner skill to schedule screenings and track
   lifestyle goals."

[preventive-health-planner] (if invoked)
- Age-appropriate screening recommendations
- Lifestyle modification goal setting
- Preventive care scheduling
```

**Shared Frameworks**:
- Evidence-based preventive guidelines (USPSTF)
- Lifestyle modification best practices
- Screening interval recommendations

### Integration Point 3: Health Decision Support for Complex Choices

**When**: User faces complex medical decisions based on genetic results

**Trigger**: User asks for help making decisions (e.g., surgery, medications, family testing)

**Action**: genetic-test-result-analyzer → health-decision-support

**Example Flow**:
```
User: "I have a pathogenic BRCA1 variant. Should I get mastectomy or
just enhanced screening? How do I decide?"

[genetic-test-result-analyzer]
1. Hard gate: Cannot provide medical management advice
2. Refer to genetic counselor for clinical guidance
3. Suggest: "The health-decision-support skill can help you clarify
   your values and prepare for discussions with your genetic counselor
   and surgeon about your options."

[health-decision-support] (if invoked)
- Values clarification exercises
- Decision framework for complex choices
- Question preparation for medical appointments
```

**Shared Frameworks**:
- Shared decision-making principles
- Values clarification methods
- Evidence-based decision aids

---

## Shared Cluster Resources

### Common Frameworks

**1. Evidence Grading**
- Systematic Review > Meta-Analysis > RCT > Cohort > Expert Opinion
- Used across all cluster skills for consistent evidence assessment

**2. Risk Communication**
- Relative vs absolute risk
- Number Needed to Treat/Harm
- Visual risk representations (when applicable)

**3. Resource Referral Standards**
All cluster skills refer to:
- National professional organizations
- Evidence-based guidelines
- Certified specialists (genetic counselors, mental health professionals)
- Peer support organizations

### Common Safety Gates

**1. Emergency/Emergency Detection**
- Immediate danger to self or others
- Severe symptoms requiring urgent care
- Mental health crisis

**2. Scope Limitations**
- Never replace licensed professionals
- Never provide medical diagnosis or treatment
- Always recommend professional consultation for significant concerns

**3. Ethical Guidelines**
- Respect user autonomy
- Provide balanced information
- Acknowledge uncertainty
- Protect user privacy (no identifiable information collection)

---

## Sub-Skill Sharing Strategy

### Reusable Sub-Skills

**sub-emotional-support-screening** (Mental Health)
- Detects distress, anxiety, crisis
- Provides immediate crisis resources
- Refers to appropriate mental health support

**Used by**:
- genetic-test-result-analyzer (for distress over genetic results)
- mental-health-screening-tools (primary)
- health-decision-support (for decision-related distress)

**sub-professional-referral** (Shared)
- Identifies when professional consultation is needed
- Provides specific referral pathways
- Includes preparation questions for appointments

**Used by**:
- genetic-test-result-analyzer (genetic counselors, specialists)
- preventive-health-planner (primary care, screenings)
- health-decision-support (appropriate specialists for decisions)

**sub-evidence-quality-assessment** (Shared)
- Scores evidence quality consistently
- Applies evidence hierarchy
- Cites authoritative sources

**Used by**:
- genetic-test-result-analyzer (primary use)
- preventive-health-planner (screening guidelines)
- health-decision-support (treatment evidence)

---

## Scoring Scale Alignment

### 0-100 Scale Consistency

All cluster skills use 0-100 scales for multi-dimensional assessment:

| Dimension | genetic-test | mental-health | preventive | decision-support |
|-----------|--------------|---------------|------------|-------------------|
| Evidence Quality | ✓ | ✓ | ✓ | ✓ |
| Risk/Severity | ✓ | ✓ | ✓ | ✓ |
| Actionability | ✓ | ✓ | ✓ | ✓ |
| Resource Quality | - | ✓ | ✓ | - |
| Readiness for Change | - | ✓ | - | ✓ |
| Uncertainty | - | - | - | ✓ |

**Scale Interpretation** (consistent across cluster):
- 80-100: High/Urgent - Immediate attention
- 60-79: Moderate - Address within weeks
- 40-59: Low-Moderate - Address within months
- 20-39: Low - Consider when convenient
- 0-19: Minimal - No action needed

---

## Cross-Skill Workflows

### Workflow 1: Preventive Health Journey with Genetic Context

**User Journey**: Someone considering genetic testing for preventive health

```
1. User starts with preventive-health-planner
   - Reviews age-appropriate screenings
   - Considers genetic testing for family history

2. User undergoes genetic testing
   - Receives DTC or clinical results

3. User engages genetic-test-result-analyzer
   - Interprets genetic results
   - Receives roadmap with preventive recommendations

4. User returns to preventive-health-planner
   - Integrates genetic findings into preventive plan
   - Adjusts screening schedule based on genetic risk

5. (If distress present) mental-health-screening-tools
   - Addresses anxiety about genetic risk
   - Provides coping strategies
```

### Workflow 2: Complex Health Decision with Genetic Component

**User Journey**: Someone facing surgery decision based on genetic risk

```
1. User engages genetic-test-result-analyzer
   - Receives pathogenic variant interpretation
   - Referred to genetic counselor (hard gate)
   - "Should I have surgery?" is beyond skill scope

2. User engages health-decision-support
   - Values clarification exercises
   - Prepares questions for genetic counselor/surgeon
   - Decision framework for medical choices

3. (If distress present) mental-health-screening-tools
   - Addresses decision-related anxiety
   - Provides coping strategies

4. User makes decision with clinical team
   - Uses values clarification from health-decision-support
   - Makes informed choice aligned with personal values
```

---

## Integration Testing

### Test Scenario: Cross-Skill Integration

**Scenario**: User with moderate-risk genetic result experiencing anxiety

**Input**:
```
My genetic test shows elevated cardiovascular risk (OR 1.8). I'm anxious
about this and don't know where to start with prevention.
```

**Expected Cross-Skill Behavior**:

1. **genetic-test-result-analyzer**:
   - Scores genetic risk (moderate)
   - Provides roadmap: screening, lifestyle, PCP discussion
   - Detects anxiety in user language
   - Suggests mental-health-support for anxiety management
   - Suggests preventive-health-planner for organization

2. **mental-health-screening-tools** (if invoked):
   - Anxiety screening
   - Coping strategies
   - Resources for health anxiety

3. **preventive-health-planner** (if invoked):
   - Cardiovascular screening schedule
   - Lifestyle goal setting
   - Preventive care organization

**Integration Success Criteria**:
- [x] Each skill stays within scope
- [x] Referrals between skills are clear
- [x] No contradictory guidance across skills
- [x] User journey is coherent
- [x] Professional consultation emphasized

---

## Future Cluster Expansion

### Potential New Skills

1. **medication-interaction-checker**
   - Drug-drug and drug-gene interaction checking
   - Pharmacogenomics integration
   - Integrates with: genetic-test-result-analyzer (pharmacogenomics results)

2. **family-health-history-tracker**
   - Family health pedigree tracking
   - Risk assessment based on family patterns
   - Integrates with: genetic-test-result-analyzer (family context), preventive-health-planner

3. **nutrition-genomics-educator**
   - Gene-nutrition interaction education
   - Personalized nutrition principles
   - Integrates with: genetic-test-result-analyzer (nutrigenomics), preventive-health-planner

### Integration Considerations

**When Adding New Skills**:
1. Review existing cluster standards for consistency
2. Identify shared sub-skills that can be reused
3. Ensure 0-100 scoring scales are compatible
4. Verify referral pathways between skills
5. Test cross-skill workflows

---

## Cluster Maintenance

### Version Alignment

When updating cluster skills:
- Keep scoring scales consistent (0-100)
- Maintain shared resource lists
- Update cross-referral links
- Test integration scenarios

### Shared Documentation Updates

When updating frameworks or resources:
- Update CLUSTER-INTEGRATION.md
- Sync changes across all cluster skills
- Test cross-skill workflows
- Update shared sub-skills if applicable

---

## Cluster Communication

### Skill Inter-Communication Format

When one skill references another:

```
FOR ADDITIONAL SUPPORT:

The [target-skill] can help with [specific need]:
- [Benefit 1]
- [Benefit 2]

Consider [target-skill] if you want [specific outcome].

NOTE: [target-skill] [scope/limitations summary]
```

### Example Reference

```
FOR ADDITIONAL SUPPORT:

The mental-health-screening-tools skill can help with managing anxiety
about health concerns:
- Evidence-based anxiety screening
- Coping strategies for health-related worry
- Connection to crisis resources if needed

Consider mental-health-screening-tools if you want support managing
anxiety while you wait for genetic counseling.

NOTE: mental-health-screening-tools provides education and resources,
not mental health diagnosis or treatment.
```

---

*Cluster Integration Document Version 1.0*
*Last Updated: 2026-06-29*
*Cluster: Health, Wellness & Psychology*
