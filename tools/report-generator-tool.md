# Tool Name: Report Generator Tool

## Description
A tool designed to compile medication analysis, ADR assessment, drug interaction results, and patient counseling into a structured report.

## Input Parameters
- patient_information: Patient details
- medication_analysis: Medication analysis results
- adr_assessment: ADR assessment results
- interaction_results: Drug interaction results
- counseling_recommendations: Patient counseling information
- references: Supporting evidence and sources

## Operation
1. Receive analysis results from the Agent.
2. Organize information into appropriate sections.
3. Summarize medication-related problems.
4. Highlight serious risks and urgent warnings.
5. Compile recommendations and monitoring plans.
6. Include supporting references.
7. Check completeness and consistency.
8. Generate the final report in a readable format.

## Data Source and Technology
- AI language model
- Markdown report template
- Document generation tools, if available

## Output Specification
A structured report containing:
1. Patient information
2. Medication list
3. Medication appropriateness assessment
4. ADR assessment
5. Drug interaction results
6. Patient counseling recommendations
7. Monitoring and referral recommendations
8. References

## Error Handling
- If required assessment results are missing, indicate the missing sections.
- If information is inconsistent, flag it for review.
- Do not invent missing clinical information.
- Clearly identify unverified findings.
- If report generation fails, provide a structured text summary instead.
