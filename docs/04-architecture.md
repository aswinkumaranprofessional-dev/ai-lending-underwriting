# 04. Architecture

## Components

```mermaid
flowchart TB
    subgraph Intake
        A[Application API]
        D[Document store]
    end
    subgraph Evidence["Evidence layer"]
        EX[Extraction service<br/>LLM-assisted]
        VAL[Validation<br/>formats, cross-field checks]
    end
    subgraph Decisioning["Decisioning layer (deterministic)"]
        R[Policy rules engine<br/>versioned]
        SC[Scorecard<br/>versioned]
    end
    subgraph Assist["Reviewer assistance"]
        SUM[Evidence summariser<br/>LLM, cites validated inputs]
    end
    subgraph Human
        UW[Underwriter workspace]
    end
    AUD[(Audit log<br/>append-only)]

    A --> EX
    D --> EX
    EX --> VAL --> R --> SC --> SUM --> UW
    UW --> AUD
    EX --> AUD
    SC --> AUD
```

## Where AI is and isn't used

| Step | AI used? | Reason |
|---|---|---|
| Document field extraction | Yes, with validation and confidence | Reading unstructured documents is a strong fit |
| Cross-field consistency checks | No, rules | Must be exact and explainable |
| Policy rules | No | Policy is owned by credit and compliance |
| Scoring | No, transparent scorecard | Needs to be reproducible and defensible |
| Evidence summary | Yes, with citations | Saves reading time, cannot alter inputs |
| Decision | No, human | Accountability sits with a person |

## Explainability approach

1. **Named factors.** Every factor has a plain-language name, a defined input and defined bands.
2. **Contribution reporting.** The score response lists each factor's band and points, so the reason for the total is visible.
3. **Reason codes.** Decisions carry codes drawn from a fixed list tied to factors and rules.
4. **Version pinning.** The decision record stores the exact scorecard and rule versions.
5. **Cited summaries.** The LLM summary may only reference fields present in the validated input set. A post-check rejects summaries that mention values not in that set.

## Decision record (data model sketch)

```
Decision
├── application_id
├── scorecard_version, rules_version, extraction_version
├── inputs[]            field, value, source_document, confirmed_by
├── rule_results[]      rule_id, outcome
├── factor_results[]    factor, band, points
├── total_score
├── underwriter_id, decision, reason_codes[], override_flag, override_reason
└── timestamp
```
