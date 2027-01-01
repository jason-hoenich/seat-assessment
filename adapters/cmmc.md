# Cybersecurity Maturity Model Certification (CMMC)

Mapping of SEAT outcomes to CMMC 2.0 practices for defense contractors handling CUI.

**Version:** 2.0  
**Adapter last updated:** 2027-01-01  
**Official reference:** https://www.acq.osd.mil/cmmc/  
**Adapter id:** `cmmc`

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
| Strategic Alignment | `strategic-alignment` | RA.L2-3.11.1, CA.L2-3.12.4 | Required | Assessment Report, Policy Document, Other | Annual | 5 | Yes |
| Governance Documentation | `governance-documentation` | CA.L2-3.12.4 | Required | Policy Document, Other | Annual | 4 | Yes |
| Executive Support | `executive-support` | 32 CFR 170.22 | Required | Other, Policy Document | Annual | 5 | Yes |
| Continuous Improvement | `continuous-improvement` | CA.L2-3.12.1, CA.L2-3.12.3 | Required | Assessment Report, Metric Report, Other | Continuous | 4 | Yes |
| Targeted Communication | `targeted-communication` | AT.L2-3.2.1 | Required | Training Record, Curriculum Document, Communication Artifact | Annual | 4 | Yes |
| Cultural Relevance | `cultural-relevance` | AT.L2-3.2.1 | Recommended | Feedback Survey, Communication Artifact | Continuous | 2 | Yes |
| Active Participation | `active-participation` | IR.L2-3.6.1, AT.L2-3.2.3 | Required | Incident Report, Training Record | Continuous | 4 | Yes |
| Feedback Responsiveness | `feedback-responsiveness` | CA.L2-3.12.2 | Expected | Feedback Survey, Training Record | As Needed | 3 | Yes |
| Performance Measurement | `performance-measurement` | CA.L2-3.12.1, CA.L2-3.12.3 | Required | Metric Report, Assessment Report, Training Record | Annual | 4 | Yes |
| Risk Driven Assessment | `risk-driven-assessment` | RA.L2-3.11.1, AT.L2-3.2.1 | Required | Assessment Report, Curriculum Document, Policy Document | Annual | 5 | Yes |
| Behavioral Impact | `behavioral-impact` | AT.L2-3.2.1, IR.L2-3.6.1 | Expected | Simulation Results, Incident Report | Quarterly | 3 | **Not assessed** |
| Relevant Tailored Training | `relevant-tailored-training` | AT.L2-3.2.2, AT.L3-3.2.2e | Required | Curriculum Document, Training Record | Annual | 5 | Yes |
| Effective Learning Methods | `effective-learning-methods` | AT.L2-3.2.1 | Expected | Training Record, Feedback Survey | As Needed | 3 | Yes |
| Accessible Inclusive Training | `accessible-inclusive-training` | AT.L2-3.2.1 | Required | Training Record, Communication Artifact | Continuous | 3 | Yes |
| Flexible Effective Delivery | `flexible-effective-delivery` | AT.L2-3.2.1, AT.L3-3.2.1e | Required | Training Record | Annual | 4 | Yes |
| Integrated Training Lifecycle | `integrated-training-lifecycle` | AT.L2-3.2.1, AT.L2-3.2.2 | Required | Training Record | Onboarding | 4 | Yes |

## Mapping notes

**Strategic Alignment (RA.L2-3.11.1, CA.L2-3.12.4).** CMMC requires periodic risk assessment and a system security plan. Aligning the awareness program to both ties it to organizational objectives.

**Governance Documentation (CA.L2-3.12.4).** CMMC requires a documented, periodically updated system security plan that describes how each security requirement is implemented, including awareness and training.

**Executive Support (32 CFR 170.22).** A named Affirming Official must attest to continuing compliance, annually after assessment. CMMC has no separate practice for executive support, so this affirmation is the closest requirement.

**Continuous Improvement (CA.L2-3.12.1, CA.L2-3.12.3).** CMMC requires security controls, including awareness and training, to be assessed periodically and monitored on an ongoing basis.

**Targeted Communication (AT.L2-3.2.1).** CMMC requires security awareness training that addresses risks associated with specific activities and organizational policies.

**Cultural Relevance (AT.L2-3.2.1).** Effective awareness programs consider organizational context and culture to improve engagement and understanding.

**Active Participation (IR.L2-3.6.1, AT.L2-3.2.3).** CMMC requires an incident handling capability and training on recognizing and reporting potential insider threat indicators.

**Feedback Responsiveness (CA.L2-3.12.2).** CMMC requires plans of action to correct deficiencies. Feedback on the awareness program should feed those plans.

**Performance Measurement (CA.L2-3.12.1, CA.L2-3.12.3).** CMMC requires controls to be assessed and monitored for continued effectiveness, which includes awareness and training.

**Risk Driven Assessment (RA.L2-3.11.1, AT.L2-3.2.1).** CMMC requires periodic risk assessment and training that addresses identified organizational risks.

**Behavioral Impact (AT.L2-3.2.1, IR.L2-3.6.1).** Assessing behavioral changes through simulations and incident data supports CMMC compliance verification.

**Relevant Tailored Training (AT.L2-3.2.2, AT.L3-3.2.2e).** CMMC requires people to be trained for their assigned security duties. Level 3 adds practical exercises tailored by role.

**Effective Learning Methods (AT.L2-3.2.1).** CMMC implies that training methods should effectively inform personnel about risks and procedures.

**Accessible Inclusive Training (AT.L2-3.2.1).** CMMC requires managers, system administrators and users to be made aware of the risks tied to their work, so training has to reach all of them.

**Flexible Effective Delivery (AT.L2-3.2.1, AT.L3-3.2.1e).** Level 2 sets no training frequency. Level 3 requires awareness training at hire, after a significant cyber event and at least annually. Delivery method is open at both levels.

**Integrated Training Lifecycle (AT.L2-3.2.1, AT.L2-3.2.2).** CMMC requires awareness for all users and training for assigned duties. Building both into onboarding and role changes is the practical way to show it.

---

Part of the [SEAT Assessment](https://github.com/jason-hoenich/seat-assessment) framework adapters. CC BY 4.0.