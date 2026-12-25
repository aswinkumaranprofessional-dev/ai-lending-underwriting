# ai-lending-underwriting

A product design for an **explainable, human-in-the-loop** merchant underwriting workflow, where AI helps assemble and summarise evidence but a transparent scorecard and a human reviewer make the decision.

> **Status: design stage.** This repository contains product documentation and a scorecard specification. No model has been trained, no real applicant data has been used, and nothing here makes real credit decisions. It is not CAMSPay work.

## Problem

Underwriting merchants for credit means collecting documents and signals, checking them, scoring risk and recording why a decision was made. It is slow when manual, and hard to defend when it relies on opaque scores. See [docs/01-problem-and-opportunity.md](docs/01-problem-and-opportunity.md).

## Design principle

**AI assists with evidence. It does not decide.**

```mermaid
flowchart LR
    APP[Merchant application] --> EX[Document and data extraction<br/>LLM-assisted, validated]
    EX --> CHK[Rule checks<br/>identity, registration, policy]
    CHK --> SC[Transparent scorecard<br/>each factor named and weighted]
    SC --> SUM[Evidence summary for reviewer<br/>LLM, cites inputs]
    SUM --> HR[Human underwriter decides]
    HR --> DEC[Decision + reason codes]
    DEC --> LOG[(Audit log)]
```

## Contents

| Document | Purpose |
|---|---|
| [01 Problem and opportunity](docs/01-problem-and-opportunity.md) | Why this matters, hypotheses, scope |
| [02 Personas and journeys](docs/02-personas-and-journeys.md) | Who uses it and how |
| [03 PRD](docs/03-prd.md) | Functional and non-functional requirements, API draft |
| [04 Architecture](docs/04-architecture.md) | System design and explainability approach |
| [05 Scorecard specification](docs/05-scorecard-spec.md) | Illustrative, transparent scoring design |
| [06 Metrics, risks and roadmap](docs/06-metrics-risks-roadmap.md) | How success is measured, what could go wrong |

## Project structure

```
ai-lending-underwriting/
├── README.md
└── docs/
    ├── 01-problem-and-opportunity.md
    ├── 02-personas-and-journeys.md
    ├── 03-prd.md
    ├── 04-architecture.md
    ├── 05-scorecard-spec.md
    └── 06-metrics-risks-roadmap.md
```

## Limitations

- Scorecard factors and weights are **illustrative**. They are not calibrated on real repayment data and must not be used for real decisions.
- Lending is regulated. A real deployment needs review against applicable digital lending rules, data protection law and the lender's own credit policy.

## Author

Aswin Kumaran Rajalingam, Product Manager. [LinkedIn](https://www.linkedin.com/in/aswin-kumaran-rajalingam/)
