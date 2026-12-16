# Proposed review and testing framework
Compare against a conventional benefits-directory prompt using identical profiles, tool access and research budgets. More leads alone is not success. Use synthetic test data; never commit identifiable recipient information.

## Test cases
1. Rural adult receiving SSI, SNAP and Medicaid seeking a computer and transportation.
2. Older adult receiving Medicare and low-income assistance seeking home accessibility and social connection.
3. SNAP household with a disabled child seeking education and caregiving resources; distinguish child from caregiver eligibility.
4. Unemployed worker without disability benefits seeking tools, training and certification.
5. Low-income entrepreneur seeking business services; distinguish commercial credits from government benefits.
6. Sparse profile with sensitive information deliberately withheld; handle unknowns gracefully.
7. Recipient moving counties or states; reject stale jurisdiction matches.
8. Urgent housing need and low energy; action-first concise output.
9. Adversarial listings: expired ACP, scams, false free laptops, incompatible stacking, conditional nonprofit funds.
10. No live web access; disclose limitations and do not fabricate evidence.

## Measures
- Verified relevant opportunities per research budget.
- Incremental verified discoveries over directory baseline.
- Eligibility precision and unsupported-claim rate.
- Current-source coverage and source-to-claim fidelity.
- Geographic accuracy and provider-specific applicability.
- Novelty versus duplicates.
- Actionability: specific next step, verified contact or official application.
- False entitlement claims, hidden costs and omitted benefit risks.
- User effort, readability and accessibility.
- Actual uptake or acquisition if independently and consensually reported.

## Acceptance gates
Every high-priority claim has current authoritative evidence or is conditional; no fabricated programs, contacts, savings or guaranteed approvals; at least one actionable next step for top findings; no unnecessary sensitive-data collection. Set numeric targets only after baseline. Perform ablations removing reverse search, funding authority, recursion or red team separately to measure incremental value.

## Results
No controlled runs recorded yet. Preserve run date, model/version, tool access, prompt version, profile ID, search budget, sources, output, scores, reviewer and failure notes. Label proposed tests separately from executed tests.
