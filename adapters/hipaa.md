# HIPAA Security and Privacy Rules

Mapping of SEAT outcomes to the HIPAA workforce training requirements in 45 CFR 164.308, 164.316 and 164.530, for covered entities and business associates.

**Version:** 45 CFR Part 164  
**Adapter last updated:** 2026-12-30  
**Official reference:** https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164  
**Adapter id:** `hipaa`

## How an assistant applies this adapter

You need the respondent's per-question scores (1-5) from `assessment/questions.md`, produced by the flow in `AGENTS.md`. Then:

1. **Compute each outcome score.** Every outcome is scored from the questions listed for it in `adapters/outcomes.md`. Average those question scores, skipping any answered N/A, and round to one decimal.
2. **Decide met or gap, per assurance level.** The threshold depends on the row's assurance level, not a single global number:
   - Required: outcome score >= 4.5
   - Expected: outcome score >= 2.5
   - Recommended: outcome score >= 1.5
   At or above the row's threshold is **met**. Below it is a **gap**. There is no partial state; the platform scores this as met or not met, and this export matches it.
3. **Rows marked "Not assessed".** Some requirements map to a SEAT outcome that no core question feeds. Report these as **not assessed**, never as a gap, and leave them out of the overall score entirely. A gap means the program was measured and fell short. Not assessed means the 21-question core instrument does not cover it. Say so plainly, and list the evidence the framework expects so the respondent knows what it would take. Evidence for these outcomes comes from the respondent's own behavior data, such as report rates, repeat-clicker trends and incident trends.
4. **List missing evidence.** For any row that is a gap at Required or Expected assurance, report that row's evidence types as missing evidence together with its framework reference.
5. **Compute the overall alignment score.** Using only the scored rows: the effective score is the outcome score when met, and `(outcome score / 5) * threshold * 0.5` when it is a gap, which is the penalty the platform applies. Multiply each effective score by the row weight, sum, and divide by the total weight of the scored rows. Round to one decimal. The result is on a 0 to 5 scale, not a percentage.

Report the overall score, met/gap per requirement, any not-assessed requirements, and missing evidence for each gap. Do not invent requirements that are not in the table below, and never answer the assessment questions on the respondent's behalf.

## Mapping table

| SEAT outcome | Outcome id | Framework reference | Assurance | Evidence expected | Cadence | Weight | Scored |
|---|---|---|---|---|---|---|---|
| Governance Documentation | `governance-documentation` | 164.316(a), 164.316(b)(1), 164.530(j) | Required | Policy Document | Annual | 4 | Yes |
| Executive Support | `executive-support` | 164.308(a)(2) | Expected | Policy Document, Other | Annual | 3 | Yes |
| Risk Driven Assessment | `risk-driven-assessment` | 164.308(a)(1)(ii)(A) | Required | Assessment Report | Annual | 5 | Yes |
| Continuous Improvement | `continuous-improvement` | 164.308(a)(8) | Required | Assessment Report, Metric Report | Annual | 4 | Yes |
| Targeted Communication | `targeted-communication` | 164.308(a)(5)(ii)(A) | Expected | Communication Artifact | Continuous | 3 | Yes |
| Active Participation | `active-participation` | 164.308(a)(5)(ii)(B), 164.308(a)(6)(ii) | Expected | Incident Report, Training Record | Continuous | 4 | Yes |
| Relevant Tailored Training | `relevant-tailored-training` | 164.530(b)(1) | Required | Curriculum Document, Training Record | Annual | 5 | Yes |
| Integrated Training Lifecycle | `integrated-training-lifecycle` | 164.530(b)(2), 164.308(a)(5)(i) | Required | Training Record | Onboarding | 5 | Yes |
| Behavioral Impact | `behavioral-impact` | 164.308(a)(5)(ii)(B)-(D) | Expected | Incident Report, Simulation Results | Quarterly | 3 | **Not assessed** |

## Mapping notes

**Governance Documentation (164.316(a), 164.316(b)(1), 164.530(j)).** Security and privacy policies, and records of required actions, are kept in writing.

**Executive Support (164.308(a)(2)).** A named security official is responsible for the policies the program delivers.

**Risk Driven Assessment (164.308(a)(1)(ii)(A)).** Accurate and thorough risk analysis. Training priorities should follow from it.

**Continuous Improvement (164.308(a)(8)).** Periodic technical and nontechnical evaluation, including after operational changes.

**Targeted Communication (164.308(a)(5)(ii)(A)).** Periodic security reminders (addressable).

**Active Participation (164.308(a)(5)(ii)(B), 164.308(a)(6)(ii)).** Workforce detects and reports malicious software and suspected incidents.

**Relevant Tailored Training (164.530(b)(1)).** Train all workforce members on privacy policies as necessary and appropriate to their function.

**Integrated Training Lifecycle (164.530(b)(2), 164.308(a)(5)(i)).** New workforce members are trained within a reasonable time, affected staff are retrained after material changes, and training is documented. The security program covers all staff including management.

**Behavioral Impact (164.308(a)(5)(ii)(B)-(D)).** Malicious software, log-in monitoring and password procedures show up in behavior data.

This mapping is SEAT's reading of the requirements. It is not legal advice or a certification.

---

Part of the [SEAT Assessment](https://github.com/jason-hoenich/seat-assessment) framework adapters. CC BY-ND 4.0.
