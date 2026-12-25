# 05. Scorecard specification (illustrative)

> **Illustrative only.** The factors, bands and points below show the *structure* of a transparent scorecard. They are not calibrated on repayment data and must not be used to make real credit decisions. A real scorecard would be built and validated by a lender's credit risk team.

## Structure

Each factor has: a name, a definition of its input, bands, points per band, and a plain-language reason template used when the factor weighs against an applicant.

## Example factor set

| Factor | Input | Example bands | Why it is included |
|---|---|---|---|
| Business vintage | Months since registration | <6, 6-24, >24 | Longer operating history gives more evidence |
| Identity and registration consistency | Name, PAN, GSTIN cross-check | Consistent, minor mismatch, major mismatch | Inconsistency is both a fraud and a data-quality signal |
| Payment volume stability | Variation in monthly processed volume | Stable, moderate, volatile | Predictability of cash flow |
| Chargeback and refund behaviour | Share of transactions disputed or refunded | Low, medium, high | Operational and fraud risk signal |
| Data completeness | Share of required fields confirmed | High, medium, low | Thin files carry more uncertainty |

Weights and points are deliberately left unspecified here.

## Rules (hard stops and referrals)

| Rule | Outcome |
|---|---|
| Identity cannot be verified | Refer to underwriter, do not score |
| Registration number invalid or missing | Hard stop pending correction |
| Applicant appears on an internal block list | Hard stop |

## Fairness and proxy review checklist

Before any factor is adopted:

- [ ] Is it directly related to repayment or operating risk?
- [ ] Could it act as a proxy for a protected characteristic (for example, through location or name)?
- [ ] Can it be explained to an applicant in a sentence?
- [ ] Is the data reliably available and accurate for all applicant segments?
- [ ] Has an approver outside the product team reviewed it?
