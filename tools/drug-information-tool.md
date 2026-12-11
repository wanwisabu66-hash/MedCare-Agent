# Tool Name: Drug Information Tool

## Description
A tool for retrieving reliable medication information to support medication analysis and patient counseling.

## Input Parameters
- drug_name: Name of the medication
- strength: Drug strength, if available
- dosage_form: Dosage form, if available

## Operation
1. Receive the medication name and details.
2. Search an approved drug information source.
3. Retrieve indications, dosage, contraindications, precautions and adverse effects.
4. Return the retrieved information with its source.

## Data Source and Technology
- Official drug labels
- Thai FDA drug information
- Reliable drug databases
- Clinical practice guidelines

## Output Specification
- Drug name
- Indications
- Dosage information
- Contraindications
- Precautions
- Adverse effects
- References

## Error Handling
- If the drug is not found, report that no reliable information was retrieved.
- If the drug name is ambiguous, request clarification.
- If the source is unavailable, report the limitation.
- Never fabricate drug information.
