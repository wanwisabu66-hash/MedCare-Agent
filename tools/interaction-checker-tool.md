# Tool Name: Interaction Checker Tool

## Description
A tool designed to identify potential drug-drug interactions and provide clinical information about their severity and management.

## Input Parameters
- medications: List of medication names
- doses: Medication doses, if available
- routes: Routes of administration, if available
- frequency: Medication administration frequency
- patient_factors: Relevant patient-specific information

## Operation
1. Receive the patient's medication list.
2. Check medication names and available details.
3. Compare medication pairs using a reliable interaction database.
4. Identify potential interactions.
5. Retrieve severity classifications and clinical consequences.
6. Provide evidence-based management and monitoring recommendations.
7. Return results with references.

## Data Source and Technology
- Reliable drug interaction databases
- Official drug product information
- Clinical guidelines
- Drug interaction API, if available

## Output Specification
- Interacting medication pairs
- Interaction severity
- Possible mechanism
- Clinical consequences
- Monitoring recommendations
- Suggested management
- Evidence sources

## Error Handling
- If medication information is incomplete, request clarification.
- If a medication cannot be identified, report the issue.
- If no interaction is found, state that no interaction was identified in the selected database.
- If the database is unavailable, report that verification could not be completed.
- Never fabricate interaction results.
