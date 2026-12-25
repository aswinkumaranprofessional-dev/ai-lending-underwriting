# 02. Personas and journeys

Personas are archetypes of common roles in lending, not individuals and not the result of research for this project.

## Personas

### Merchant applicant
- **Goal:** get a clear, quick answer, with minimal paperwork.
- **Frustrations:** repeated document requests, unexplained rejections.
- **Needs:** clear requirements up front, status visibility, a plain-language reason for any adverse outcome.

### Underwriter (primary)
- **Goal:** make sound decisions at a sustainable pace.
- **Frustrations:** retyping details from documents, inconsistent policy interpretation.
- **Needs:** pre-filled application, flagged policy breaches, a ranked list of risk factors with evidence, ability to override with a recorded reason.

### Credit policy and compliance owner
- **Goal:** decisions follow policy and can be audited.
- **Needs:** versioned scorecard and rules, immutable decision records, reports on override patterns.

## Journey: application to decision

```mermaid
sequenceDiagram
    actor M as Merchant
    participant P as Platform
    participant X as Extraction
    participant S as Scorecard
    actor U as Underwriter
    M->>P: Submit application and documents
    P->>X: Extract fields from documents
    X-->>P: Fields with confidence and source location
    P->>P: Validate fields, run rule checks
    P->>S: Compute score from named factors
    S-->>P: Score, factor contributions, flags
    P->>U: Review pack: pre-filled data, flags, evidence summary
    U->>P: Decision, reason codes, optional override note
    P-->>M: Outcome with plain-language reasons
    P->>P: Write audit record
```

## Edge journeys to design for

- Low-confidence extraction: field is flagged and the underwriter confirms from the source document.
- Missing information: request is generated for the specific missing item rather than a generic resubmission.
- Underwriter disagrees with the scorecard: override requires a reason code, and overrides are reported to the policy owner.
