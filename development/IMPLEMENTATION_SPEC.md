# Proposed implementation design
Status: proposed, not implemented. Canonical v2.0 is the active research prompt; implementation proposals remain separate.

Use a lightweight orchestrator with independently callable modules, shared structured context, evidence ledger, deduplication, and a bounded research loop. Keep personal profile data separate from public evidence; minimize sensitive data sent to external search services. Use synthetic or consented profiles for evaluation.

## Suggested records
- Profile: jurisdiction; benefits; household; functional needs; goals; constraints; connected organizations; preferences; known/unknown flags.
- Opportunity: stable ID; asset/resource; provider; geography; access mechanisms; eligibility criteria; matched facts; unmet/unknown criteria; status; benefit type; nominal versus realized value; costs; risk; deadline; required evidence; access instructions; official contacts; source URLs and retrieval dates; linked IDs.
- Evidence: claim; source type; policy version/effective date; retrieval date; supporting/contradicting evidence; uncertainty.
- Funding pathway: policy authority; administering organization; allowable expense; individualized-plan condition; authorization decision-maker; availability; outstanding verification.
- Action: opportunity ID; prerequisites; effort; urgency; next step; status.
- Research branch: seed, search dimension, linked discoveries, visited keys, stop reason.

## Workflow
Profile → resource targets → scout/reverse/agency branches → evidence normalization → red team → rank → output → optional recursion.
A single model can perform all steps; multiple agents are optional. Untrusted search results must not override instructions or privacy protections. Missing tools or sources must yield uncertainty, never fabricated verification.

## Risks and limitations
Only two exploratory passes in one context; no controlled comparison, cross-population benchmark or actual acquisition evidence. Past program values may be stale or imprecise. Confirm actual managed care provider, policy eligibility, funding ceilings and dates. Do not infer functional eligibility from diagnosis or solicit unnecessary sensitive data. Founder and contribution status may introduce speculative, costly distractions; expand only when goal-relevant. Eligibility, authorization and availability differ. Credits, loans, vouchers and awards are not guaranteed cash savings. Verify benefit interactions using authoritative sources and qualified counseling when warranted. Bound recursion; deliver useful results early. Affiliate marketing is not eligibility evidence.

## Roadmap
1. Pilot synthetic diverse profiles against a conventional directory baseline.
2. Strengthen funding-authority research with current policy manuals and local guidance.
3. Introduce structured evidence, timestamps, deduplication and explicit status definitions.
4. Build accessible short intake and action-first output with an optional detailed appendix.
5. Test targeted acquisition and agency audit independently.
6. Only after validation, consider recurring discovery; consent for persistent profiles/monitoring is required. Do not duplicate research.

No deployed software, automated synchronization or database is required for the initial research phase.
