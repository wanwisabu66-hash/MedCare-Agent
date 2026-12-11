# Tool Name: ADR Assessment Tool

## Description
A tool designed to support the assessment of suspected adverse drug reactions by analyzing patient symptoms, medication history, and clinical information.

## Input Parameters
- patient_age: Patient age
- symptoms: Reported symptoms
- symptom_onset: Date or time symptoms started
- medications: Current and recently discontinued medications
- dosage: Medication doses
- medical_history: Relevant medical conditions
- laboratory_results: Relevant laboratory findings
- allergy_history: Known drug allergies

## Operation
1. Receive patient symptoms and medication information.
2. Identify suspected medications.
3. Evaluate the timeline between drug exposure and symptom onset.
4. Retrieve known adverse effects from reliable references.
5. Consider alternative causes of symptoms.
6. Assess severity and identify emergency warning signs.
7. Apply WHO-UMC or Naranjo assessment when sufficient information is available.
8. Generate monitoring and referral recommendations.
9. Return an ADR assessment report with supporting evidence.

## Data Source and Technology
- WHO-UMC causality assessment system
- Naranjo algorithm
- Official drug product information
- Reliable drug information databases

## Output Specification
- Suspected medication
- Reported symptoms
- Possible ADR
- Onset and timeline
- Severity assessment
- Causality assessment
- Alternative explanations
- Recommended actions
- References

## Error Handling
- If symptom information is incomplete, request clarification.
- If the suspected drug is unclear, report uncertainty.
- If clinical information is insufficient, do not force a causality conclusion.
- If severe symptoms are present, prioritize urgent medical evaluation.
- Never claim a suspected ADR is confirmed without adequate evidence.
