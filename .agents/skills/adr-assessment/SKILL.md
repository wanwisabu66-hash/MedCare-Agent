---
name: adr-assessment
description: Assess potential adverse drug reactions using patient symptoms, medication history, timing, and clinical evidence.
---

# Skill Name: ADR Assessment

## Description
Evaluate possible adverse drug reactions (ADRs) by analyzing patient symptoms, medication history, and relevant clinical information to support medication safety.

## Required Input
- Patient age and sex
- Current symptoms and onset
- Current and recently discontinued medications
- Drug dose, route, frequency, and duration
- Medical history and underlying diseases
- Drug allergy history
- Relevant laboratory results
- Previous history of ADRs

## Step-by-step Instructions
1. Collect patient symptoms and medication history.
2. Identify the suspected medication associated with the symptoms.
3. Review the timeline between medication exposure and symptom onset.
4. Check whether the reported symptoms are known adverse effects of the suspected medication.
5. Consider alternative causes, including underlying diseases and other medications.
6. Assess the severity and clinical significance of the suspected ADR.
7. Identify warning signs that require urgent medical evaluation.
8. Evaluate causality using an appropriate method, such as the WHO-UMC system or Naranjo algorithm when sufficient information is available.
9. Provide recommendations for monitoring and further assessment.
10. Refer serious or uncertain cases to a pharmacist or physician.

## Required Resources
- Reliable drug information databases
- Official drug product information
- ADR assessment references
- WHO-UMC causality assessment system
- Naranjo algorithm

## Expected Output
An ADR assessment report containing:
1. Suspected medication
2. Reported symptoms
3. Onset and timeline
4. Possible relationship between medication and symptoms
5. Severity assessment
6. Alternative explanations
7. Causality assessment and limitations
8. Recommended actions and monitoring
9. Referral recommendations

## Quality Criteria
- Do not conclude that a drug caused an ADR without sufficient evidence.
- Distinguish suspected ADRs from confirmed ADRs.
- Consider alternative causes.
- Do not invent missing patient information.
- Prioritize serious and life-threatening symptoms.
- Do not independently discontinue or adjust prescribed medication.
- Recommend urgent medical evaluation when warning signs are present.
