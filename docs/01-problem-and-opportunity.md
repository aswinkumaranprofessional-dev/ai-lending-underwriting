# 01. Problem and opportunity

## Problem statement

Lenders who serve small merchants need to assess risk using limited information: registration documents, identity checks, bank and payment history, and business context. Manual review is slow and varies between underwriters. Fully automated scoring can be fast but is hard to explain to applicants, compliance teams and auditors, and a poorly calibrated model can embed bias or error at scale.

## Opportunity

Use AI where it is strong and low-risk (reading documents, extracting fields, summarising evidence) and keep the **decision logic transparent and human-owned**. The aim is faster, more consistent, better-documented underwriting, not automated approval.

## Why explainability is a product requirement, not a feature

- Applicants are entitled to understand adverse decisions in clear terms.
- Compliance and audit need to reconstruct why any decision was made.
- Underwriters will only use a tool they can interrogate.
- Debugging a wrong decision requires seeing which factor drove it.

## Market context (qualitative)

Digital lending to small businesses depends on getting onboarding and risk assessment right at low cost per application. Lenders, payment companies that extend credit to their merchants, and embedded-finance platforms all face the same constraint: thin files and high volume. Sizing figures are intentionally not included until sourced.

## Hypotheses

| # | Hypothesis | How to test |
|---|---|---|
| H1 | Most underwriter time goes to collecting and checking documents, not judging risk | Workflow study with underwriters |
| H2 | LLM extraction with field-level validation is accurate enough to pre-fill review screens | Extraction accuracy on synthetic documents |
| H3 | A named-factor scorecard gives underwriters enough signal to decide with confidence | Walkthrough sessions using synthetic applicants |
| H4 | Reason codes generated from scorecard factors are understandable to non-experts | Plain-language review with a few readers |

## Out of scope

- Credit bureau integration
- Automated approval or rejection
- Pricing and limit-setting
- Collections
