# 03. Product requirements document

| | |
|---|---|
| **Product** | Explainable merchant underwriting workflow |
| **Author** | Aswin Kumaran Rajalingam |
| **Status** | Draft v0.1, design stage |

## 1. Objective

Shorten and standardise merchant underwriting while making every decision explainable and auditable, with AI limited to evidence handling.

## 2. Non-goals

- Automated credit decisions
- A trained predictive model in this phase
- Use of real applicant data

## 3. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-1 | Accept merchant application data and supporting documents | Must |
| FR-2 | Extract key fields from documents, each with a confidence value and a pointer to its source in the document | Must |
| FR-3 | Validate extracted identifiers against format rules and cross-field consistency (for example, the name on one document matches another) | Must |
| FR-4 | Run policy rule checks and produce pass, fail or refer outcomes with the rule named | Must |
| FR-5 | Compute a score from a versioned scorecard, returning each factor's input, band and contribution | Must |
| FR-6 | Generate an evidence summary for the underwriter that cites only validated fields and scorecard output | Must |
| FR-7 | Require a human decision with reason codes. No path approves or declines without one | Must |
| FR-8 | Record overrides of the scorecard with a mandatory reason | Must |
| FR-9 | Generate a plain-language explanation for the applicant from the reason codes | Should |
| FR-10 | Request specific missing documents or information | Should |
| FR-11 | Reporting on turnaround time, override rate and decision mix | Could |

## 4. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | **Explainability.** Every score is reproducible from named inputs and a versioned scorecard |
| NFR-2 | **Versioning.** Each decision stores the scorecard, rule set and extraction versions used |
| NFR-3 | **Fairness review.** Factor selection is reviewed for proxies of protected characteristics before use |
| NFR-4 | **Privacy and security.** Personal and business data is minimised, encrypted, access-controlled and masked before any model call |
| NFR-5 | **Human control.** The LLM has no authority over scoring or decisions |
| NFR-6 | **Auditability.** Immutable record of inputs, outputs, reviewer and timestamp for every case |
| NFR-7 | **Graceful degradation.** If extraction is unavailable, the case can be completed manually |

## 5. Draft API design

```
POST /applications                       Create application
POST /applications/{id}/documents        Upload document
GET  /applications/{id}/extraction       Extracted fields with confidence and source
POST /applications/{id}/validate         Run validations and policy rules
GET  /applications/{id}/score            Score with per-factor contributions
GET  /applications/{id}/review-pack      Evidence summary for the underwriter
POST /applications/{id}/decision         Underwriter decision with reason codes
GET  /applications/{id}/explanation      Plain-language explanation of the outcome
GET  /applications/{id}/audit            Full audit trail
```

## 6. Acceptance criteria

- Given the same inputs and scorecard version, the score and factor contributions are identical on every run.
- Every reason code on a decision maps to a scorecard factor or a policy rule.
- Attempting to record an automated decision returns an error.
- Any extracted field below the confidence threshold is shown as unconfirmed until a human confirms it.

## 7. Open questions

- Which data sources are realistically available at onboarding for the target merchant segment?
- Which policy rules are hard stops and which are referrals?
- What adverse-action explanation format is required in the target jurisdiction?
