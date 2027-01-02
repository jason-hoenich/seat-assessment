# SOC 2

Mapping of SEAT outcomes to SOC 2 Trust Services Criteria (TSC) and Common Criteria (CC).

**Version:** 2017 TSC (2022 points of focus)  
**Adapter last updated:** 2027-01-01  
**Official reference:** https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022  
**Adapter id:** `soc2`

## Basis of these results

**A SEAT judgment of how your awareness program supports SOC 2, not an audit result. SOC 2 does not prescribe these practices. Required, Expected and Recommended are SEAT's own levels, so a gap marks where to strengthen your evidence. Your auditor decides whether a criterion is met.** State this before showing any score.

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
| Strategic Alignment | `strategic-alignment` | CC3.1, CC3.2 | Required | Assessment Report, Policy Document | Annual | 5 | Yes |
| Governance Documentation | `governance-documentation` | CC5.3 | Required | Policy Document, Other | Annual | 4 | Yes |
| Executive Support | `executive-support` | CC1.1, CC1.2 | Required | Board Minutes | Annual | 5 | Yes |
| Continuous Improvement | `continuous-improvement` | CC4.1, CC4.2 | Required | Assessment Report, Metric Report | Continuous | 4 | Yes |
| Targeted Communication | `targeted-communication` | CC2.2 | Required | Communication Artifact, Training Record, Curriculum Document | As Needed | 4 | Yes |
| Cultural Relevance | `cultural-relevance` | CC1.1 | Recommended | Feedback Survey, Communication Artifact | Continuous | 2 | Yes |
| Active Participation | `active-participation` | CC2.2, CC7.3 | Expected | Incident Report, Feedback Survey | Continuous | 3 | Yes |
| Feedback Responsiveness | `feedback-responsiveness` | CC2.2, CC4.2 | Expected | Feedback Survey | Quarterly | 3 | Yes |
| Performance Measurement | `performance-measurement` | CC4.1 | Required | Metric Report, Assessment Report | Quarterly | 4 | Yes |
| Risk Driven Assessment | `risk-driven-assessment` | CC3.2, CC3.4 | Required | Assessment Report, Policy Document, Curriculum Document | Annual | 5 | Yes |
| Behavioral Impact | `behavioral-impact` | CC2.2, CC4.1 | Expected | Simulation Results, Incident Report | Quarterly | 3 | **Not assessed** |
| Relevant Tailored Training | `relevant-tailored-training` | CC1.4, CC2.2 | Required | Curriculum Document, Training Record | Annual | 4 | Yes |
| Effective Learning Methods | `effective-learning-methods` | CC1.4, CC2.2 | Expected | Training Record, Simulation Results, Feedback Survey | As Needed | 3 | Yes |
| Accessible Inclusive Training | `accessible-inclusive-training` | CC2.2 | Required | Communication Artifact | Continuous | 3 | Yes |
| Flexible Effective Delivery | `flexible-effective-delivery` | CC2.2 | Expected | Training Record | Annual | 4 | Yes |
| Integrated Training Lifecycle | `integrated-training-lifecycle` | CC1.4, CC2.2 | Expected | Training Record | Onboarding | 4 | Yes |

## Mapping notes

**Strategic Alignment (CC3.1, CC3.2).** Clear objectives (CC3.1) and entity-wide risk identification (CC3.2) are what the awareness program should align to.

**Governance Documentation (CC5.3).** Policies set what is expected and procedures put them into action, with periodic review. The awareness policy and program documents are that evidence for people-focused controls.

**Executive Support (CC1.1, CC1.2).** Management sets the tone at the top (CC1.1) and the board oversees internal control (CC1.2). Visible sponsorship of the awareness program is evidence of both.

**Continuous Improvement (CC4.1, CC4.2).** Ongoing and separate evaluations check whether controls are working (CC4.1), and deficiencies are reported and tracked to correction (CC4.2).

**Targeted Communication (CC2.2).** Internal communication should suit its timing, audience and nature, and includes information that improves security knowledge and awareness.

**Cultural Relevance (CC1.1).** Fostering a security-aware culture that aligns with organizational values and commitment to integrity.

**Active Participation (CC2.2, CC7.3).** Personnel are told how to report failures, incidents and concerns (CC2.2), and reported events are evaluated to decide whether they are incidents (CC7.3).

**Feedback Responsiveness (CC2.2, CC4.2).** Staff need channels to raise concerns (CC2.2), and deficiencies need to reach the people who can correct them (CC4.2).

**Performance Measurement (CC4.1).** Ongoing and separate evaluations show whether controls, including awareness training, are present and functioning.

**Risk Driven Assessment (CC3.2, CC3.4).** Risks are identified and analyzed (CC3.2) and reassessed when the environment, technology or vendors change (CC3.4). Both should set awareness priorities.

**Behavioral Impact (CC2.2, CC4.1).** The awareness program is meant to model appropriate security behaviors (CC2.2). Evaluating whether behavior changed shows the control is functioning (CC4.1).

**Relevant Tailored Training (CC1.4, CC2.2).** Training develops and maintains the competence each role needs (CC1.4), and the awareness program improves security knowledge for all personnel (CC2.2).

**Effective Learning Methods (CC1.4, CC2.2).** Competence is evaluated and shortcomings are addressed (CC1.4), so training methods need to produce knowledge people retain and use (CC2.2).

**Accessible Inclusive Training (CC2.2).** Required information must enable all personnel to understand and carry out their responsibilities, so training has to reach everyone in a form they can use.

**Flexible Effective Delivery (CC2.2).** The method of communication should consider timing, audience and the nature of the information, which supports varied delivery formats.

**Integrated Training Lifecycle (CC1.4, CC2.2).** Continuing training maintains competence (CC1.4), and people are told about their responsibilities and any changes to them (CC2.2), from onboarding through role changes.

---

Part of the [SEAT Assessment](https://github.com/jason-hoenich/seat-assessment) framework adapters. CC BY 4.0.